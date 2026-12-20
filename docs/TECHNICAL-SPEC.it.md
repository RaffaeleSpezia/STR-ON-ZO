# Colibrì — Profilo dinamico degli esperti orientato al compito

**Proposta sperimentale v0.1 · 20 dicembre 2026**  
Ideazione Raffaele Spezia; elaborazione tecnica ChatGPT; implementazione e verifica previste con Astra sul laboratorio MI50. Status: **progetto da implementare e misurare**, non risultato acquisito. Nessuna modifica al router, ai pesi o alla quantizzazione.

🇬🇧 [Traduzione inglese integrale](TECHNICAL-SPEC.en.md). Questa proposta storica ha dato origine al progetto autonomo [S.T.R.O.N.Z.O.](../LEGGIMI.md); per la pianificazione attuale, prevalgono le [direttive STR](DIRETTIVE-ASTRA.md) con avvio dopo la conclusione delle ottimizzazioni Colibrì e conferma del proprietario.

## 1. Obiettivo: un modello ad hoc per ciascun compito, senza cambiare il modello

Un modello MoE mantiene tutti i suoi esperti, ma il motore deve decidere quali pesi far risiedere nella HBM della GPU. L'idea è costruire, prima e durante ogni richiesta, una **configurazione di residenza specifica per il compito**. È una specializzazione della cache e della preparazione dell'inferenza, non addestramento o potatura del modello. Tutti gli esperti restano accessibili dalla RAM host e il router esatto mantiene l'ultima parola.

Separare due funzioni:
- **Pianificazione di compito:** quali esperti avranno maggiore utilità lungo una fase del lavoro?
- **Prefetch tattico:** quali esperti non residenti conviene realmente trasferire, prima del loro uso?

Il pianificatore non produce risposte per conto del modello, non altera le scelte del router e non decodifica l'intera risposta in anticipo. Il fine è aumentare il throughput end-to-end diminuendo traffico, attese e rimpiazzi inutili.

## 2. Evidenza sperimentale e limite della versione precedente

Dai rapporti di laboratorio del 20/12 (misure riportate dall'agente, non replicate indipendentemente):

| Configurazione, suite di cinque prompt | Mediana token/s visibili | Minimo |
|---|---:|---:|
| M40 inattiva | 10,13 | 9,68 |
| M40 predizioni senza copie | 9,87 | 9,60 |
| M40 predizioni con prefetch | 9,83 | 9,32 |

Su sette prompt, 430 copie completate, 243 esperti usati almeno una volta, 187 senza uso osservato (582 MB trasferiti). In 406/430 espulsioni l'esperto rimosso è stato richiesto nuovamente dalla RAM; 92 esperti precedentemente prefetched erano stati rimossi e poi richiesti entro otto cicli di verifica MTP. L'anticipo mediano dei prefetched usati era 346 ms. Non sappiamo ancora quante penalità sarebbero state evitate senza le singole copie: serve replay controfattuale. La configurazione M40 non è stata adottata.

La versione riferita dal laboratorio:
- `Counts.add`: statistiche per chiave (layer, expert), 48 × 512 esperti, conteggi cumulativi e medie a decadimento (emivite 8/32/64/512 righe).
- `Counts.plan`: usa statistiche, due vettori nascosti da 2.560 elementi e posizione, media due uscite della rete; maschera i residenti, ordina 192 candidati. Invio ogni 16 token confermati; piani scartati dopo 32 token.
- `pm_poll`: fino a 32 copie per piano, due per posizione, subordinatamente alla coda. Temporaneamente innalza la frequenza del candidato a max(frequenza osservata, round(score × 1280)).
- `pick_victim`: usa la politica ordinaria della cache senza una stima futura della vittima sulla stessa scala; protegge gli esperti in uso/trasferimento e recenti.
- La M40 calcola e sincronizza il ranking lato CUDA; comunicazione non bloccante lato motore. I pesi transitano RAM→MI50, non M40→MI50.
- Orizzonte di addestramento esatto delle uscite da verificare nel codice; questi dettagli sono riportati da una copia in sola lettura della sessione e vanno verificati sul commit reale.

Il difetto ipotizzato è l'asimmetria tra l'ammissione del candidato e la valutazione della vittima, non l'assenza di medie mobili. Un buon candidato può sostituire un residente ancora migliore; un prefetch corretto può dunque peggiorare le prestazioni.

## 3. Architettura proposta: previsione gerarchica e contesto

| Orizzonte candidato | Obiettivo | Segnali possibili |
|---|---|---|
| 1–8 token confermati | Urgenza di un singolo esperto | Stato nascosto recente, ultimo routing, sequenze di layer |
| 8–32 | Gruppi probabili a breve | Medie recenti e cambiamento di fase |
| 32–128 | Ranking adattivo | Frequenze recenti, distribuzioni per layer, contesto e fase |
| 128–512 (o più) | Profilo di residenza della fase | Rappresentazione del compito, storia, trend di routing |
| Intera richiesta/conversazione | Prior iniziale e adattamento di lungo periodo | Profilo generale, testo/input o rappresentazioni compresse, routing osservato nel prefill |

Gli orizzonti sono parametri sperimentali, non capacità dimostrate. Contare token confermati e righe/cicli MTP separatamente. Un contesto configurato di 262.144 posizioni non implica che si possa anticipare con precisione altrettanti token.

A lungo termine si stima la distribuzione supportata dai dati, non l'identità di ogni futuro esperto. Per compiti misti (ad es. descrizione tecnica, ragionamento matematico, generazione di codice e verifica), prevedere possibili transizioni di fase senza assumere che gli esperti abbiano etichette semantiche univoche.

### Flusso

1. **Prior globale:** profilo COLI_USAGE e statistiche storiche, con fallback sicuro.
2. **All'arrivo del prompt:** classificatore leggero del compito, su rappresentazione compressa della richiesta e/o contesto già disponibile. Evitare una seconda elaborazione completa del contesto se il costo annulla il beneficio.
3. **Durante il prefill:** aggiornare il profilo con i routing reali appena osservati. Lavorare per blocchi e senza ritardare il primo token; confrontare profilo prefill e successiva distribuzione decode (non assumere che coincidano).
4. **Decode:** aggiornare stime a più scale con i soli eventi confermati; ricalcolare a cadenza adattiva o al cambio significativo del compito.
5. **Fine del compito:** aggiornare le statistiche aggregate solo secondo la politica di persistenza scelta; separare dati di calibrazione e test. Non registrare prompt sensibili nel repository.

Il predittore può usare uno stato incrementale del contesto (summary/embedding o vettori già disponibili) senza ricevere l'intera KV o i pesi. L'accesso a tutti i token è un'opzione da confrontare, non un requisito. Se si addestra una rete per la previsione di profili, gli obiettivi sono conteggi o probabilità di uso dei prossimi H token, separati per layer/esperto e orizzonte; le etichette future servono soltanto durante l'addestramento/replay offline. In esercizio nessuna informazione futura deve filtrare al predittore.


### Macchina a stati: specialista temporaneo e tuttologo reversibile

La formulazione di Raffaele: «un esperto ad hoc che torna all'occorrenza ad essere un tuttologo che pensa piano e può ridiventare esperto veloce».

- **Generalista:** profilo di residenza globale e adattamento ordinario. È lo stato iniziale o di fallback in caso di incertezza, carico eterogeneo, cambio inatteso di argomento o predizione non disponibile. Il modello non perde capacità; costi di accesso host possono essere maggiori ma vanno misurati.
- **Preparazione:** il pianificatore propone un nuovo profilo specifico per il compito/fase, con confidence e costo stimato di transizione. Aggiornare solo gli esperti per i quali il guadagno previsto lungo la nuova fase giustifica il costo; trasferimenti opportunistici e non bloccanti.
- **Specialista:** profilo stabile a elevata pertinenza al compito, sempre con routing esatto e fallback RAM. Non è un modello distinto né un sottoinsieme irrevocabile di esperti; la specializzazione riguarda solo la residenza.
- **Transizione:** se il routing osservato diverge persistentemente dal profilo, ridurre l'aggressività, conservare le competenze ancora utili, passare al generalista logico o direttamente al profilo successivo. Non svuotare né riempire da zero tutta la cache. Isteresi, cooldown, budget dei byte e scadenza del piano impediscono oscillazioni.

Esperimento dedicato: sequenza di richieste omogenee A→A e miste A→B→A (ad esempio meccanica, codice, analisi testuale), più un prompt con cambi di fase interni e casi imprevisti. Confrontare cache generalista fissa, pianificazione adattiva e ritorno al generalista; misurare hit rate e throughput in regime stabile, byte e tempo per transizione, tempo di recupero all'obiettivo di hit rate, TTFT e throughput dell'intero compito. Nessuna promessa di specializzazioni semantiche degli esperti o di accelerazione prima delle prove.

## 4. Dal pronostico alla decisione: costo netto

Tenere **separate** le frequenze realmente misurate e le stime della rete, senza boost arbitrario della frequenza storica. Calibrare candidati mancanti e residenti sulla stessa metrica e orizzonte.

Per un candidato c e un residente v fattibile da espellere, calcolare:

```
vantaggio(c, v, H) =
    costo_atteso_miss_evitati(c, H)
  - costo_atteso_miss_indotti(v, H)
  - costo_incrementale_non_sovrapposto_del_prefetch(c)
  - costo_incrementale_della_decisione

ammetti solo se vantaggio > margine_robusto
```

Per ogni esperto stimare non solo accessi attesi ma miss marginali sotto la politica di cache, byte e tempo sul percorso critico; non contare due volte costi già inclusi, distinguere copia asincrona sovrapposta e attesa effettiva. Dimensioni degli esperti, compatibilità dei buffer, residenza per layer e memoria liberabile sono vincoli reali. Con più vittime sommare il costo effettivo delle espulsioni; usare una soglia di isteresi per evitare oscillazioni. La classifica è una guida alla residenza, non un ordine inderogabile di copie.

- Proteggere gli esperti in uso/in volo e quelli con riuso imminente; valutare una quota elastica per prefetch temporaneo con scadenza, non una sottrazione fissa arbitraria di HBM.
- Non promuovere esperti improbabili o duplicati; limitare byte/coperture per finestra, coda e banda disponibile, ridurre aggressività in presenza di congestione.
- La previsione non deve bloccare il motore; se arriva in ritardo, è incerta o non conveniente, nessuna copia.
- Nessun accesso futuro privilegiato, nessun bypass del routing esatto. Evizione soltanto quando il backend conferma che buffer/eventi sono sicuri.

## 5. Piano di implementazione e test

Ogni variante ha commit/diff isolato, feature flag disattivata per default, rollback immediato. Prima verificare il codice effettivo, conservare il riferimento funzionante. Nessuna modifica globale ai driver o ai pesi. Non interrompere prove in corso.

### P0 — Replay causale e limite di miglioramento
Registrare tracce dei routing confermati e delle richieste effettive del motore (incluse righe MTP e scarti, distinguendole). Timestamp/posizione, IDs, score, residenza, miss, copie, byte, durata, vittime e riuso. Riprodurre stato cache, capacità effettiva, code e protezioni. Un oracolo offline con visibilità dei futuri accessi serve solamente come limite ideale dei miss: non è una strategia implementabile né una stima diretta di tok/s.

### P1 — Classifica multiscala senza rete
Baseline M40 off vs frequenze cumulative / EMA / combinazione adattiva su CPU. Comparare la stessa politica di ammissione; prefill come warm start; misurare overhead reale. Una regola economica può battere oppure meno la rete: è un confronto, non una conclusione.

### P2 — Ammissione simmetrica
Aggiungere al predittore esistente valutazione futura anche delle vittime, confronto di vantaggio e isteresi. Separare protezione temporanea già sviluppata, gate di ammissione e budget copie, con ablation. Misurare il comportamento con gli stessi piani e la stessa capacità.

### P3 — Predittore del compito a orizzonte lungo
Prima testare semplici prior per compito e profilo dal prefill; poi confronto rete multiorizzonte, contesto incrementale e feature nascoste. Addestrare/calibrare su trace separate dal test, con prompt inediti e conversazioni lunghe con cambio di obiettivo. Testare orizzonti 8/32/128/512 token confermati e un profilo globale; valutare errore di ranking, calibrazione, hit/miss netti e velocità. Il periodo di pianificazione deve essere un parametro; non predire oltre la finestra nella quale le previsioni sono informative.

### P4 — Verifica end-to-end sul laboratorio
Confronto A/B/C e ablation alla stessa revisione, stesso GGUF/MTP/contesto 262.144, KV FP16 in RAM, stessa configurazione NUMA, capienza HBM e politica iniziale, sampler e warm-up documentati; ripetere su prompt noti, inediti, multi-fase e contesto lungo. Baseline recente riportata dalla sessione: 26 GiB, 12,20 tok/s mediana con MTP standard; 12,58 con diversa regolazione MTP (minimo 11,41; 5 prompt). Non sommare effetti e non usare la baseline 10,13 se si cambia contemporaneamente MTP o capienza. Ricalibrare il controllo contestuale a ogni serie.

Confronti:
A. M40 off, configurazione migliore attuale.  
B. Classifica CPU economica, senza rete.  
C. M40 solo predizione, nessuna copia.  
D. M40 + prefetch attuale.  
E. M40 + ammissione simmetrica.  
F. E + profilo del compito/prefill + orizzonte lungo (con e senza singole componenti).  

Metriche:
- token/s visibili mediana/minimo/aggregati, p50/p95 latenza, TTFT/prefill e tempo totale alla risposta corretta;
- distribuzione HBM, miss netti evitati rispetto al controllo causale, ri-miss vittime a più orizzonti, copie scartate, byte host→GPU per token, coda, tempo GPU/CPU/M40, sincronizzazioni e contesa;
- qualità/routing invariato a parità di token, verifiche numeriche, prompt di controllo fedeltà/codice/logica; eventuali cambiamenti di testo o allucinazioni riportati;
- memoria/VRAM, swap/file I/O e stabilità. Nessuna regressione silenziosa della qualità, nessuna modifica al contesto.

Criterio di adozione: un guadagno end-to-end ripetibile, non soltanto un maggior numero di predizioni corrette. Se CPU e rete danno lo stesso beneficio, favorire la soluzione meno costosa e lasciare libera la M40. Pubblicazione upstream separata e subordinata alla decisione del proprietario.

## 6. Stato e riferimenti

- [Registro complessivo del laboratorio](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/colibri/README.md).
- Rapporti sperimentali del 20/12/2026 e dettagli del predittore: fonte interna del laboratorio (non raw logs pubblici).
- Questa strategia è un'ipotesi tecnica. I risultati numerici della nuova ammissione e del predittore contestuale lungo **non sono ancora disponibili**. Documentare esito negativo, positivo o inconcludente di ogni fase con riproduzione, patch e dati.

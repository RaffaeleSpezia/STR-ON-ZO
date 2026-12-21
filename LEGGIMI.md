# S.T.R.O.N.Z.O.

![Grande Casco dal film Balle spaziali: fan art originale al computer del laboratorio](assets/grande-casco.png)

*Copertina: omaggio ironico generato per il progetto, ispirato a Grande Casco (Dark Helmet) di Balle spaziali (Spaceballs); immagine non ufficiale, nessuna affiliazione con il film. I diritti sul personaggio appartengono ai rispettivi titolari; non si rivendicano diritti sul personaggio.*

**Specialista Temporaneo Reversibile, Orientato alle Necessità, Zero Oblio**

**English expansion:** Self-Tuning Reversible On-demand Neural Zone Optimizer.

🇬🇧 [Complete English documentation](README.md) · [English technical specification](docs/TECHNICAL-SPEC.en.md) · [English development directives](docs/DIRETTIVE-ASTRA.en.md)

**Progetto sperimentale di Raffaele Spezia · 20 dicembre 2026 · stato: progettazione e replay offline indipendenti autorizzati; integrazione GPU in attesa.**

Nella documentazione tecnica e nei percorsi del repository usiamo anche la sigla breve **STR**.

## Idea fondante

Un unico modello MoE completo può comportarsi come uno specialista temporaneo per il compito che sta svolgendo, ritornare generalista all'occorrenza e specializzarsi nuovamente senza ricaricamento integrale, fine-tuning, potatura o perdita di accesso ai pesi. Lo specialista consiste in una **configurazione di residenza temporanea degli esperti nella HBM**; non in una seconda rete né in un router che limita le competenze.

La selezione degli esperti del modello rimane esatta e autoritativa. Un esperto non residente è comunque disponibile nel pool host. La specializzazione riguarda la velocità di accesso, non la disponibilità delle conoscenze. L'espressione «zero oblio» è un obiettivo architetturale (nessuna rimozione di pesi o esclusione degli esperti) e non una garanzia di qualità o memoria infallibile.

> «Un esperto ad hoc che torna all'occorrenza ad essere un tuttologo che pensa piano e può ridiventare esperto veloce.»

## Ordine di lavoro vincolante

L'integrazione STR è una **fase successiva** e distinta dalle ottimizzazioni Colibrì. Il 21 dicembre il proprietario ha autorizzato in parallelo progettazione, prototipo separato e replay causale su CPU di pch24; i divieti sotto restano validi per l'integrazione GPU e ogni attività che interferisca con Astra. Non avviare installazioni, addestramenti né benchmark STR e non modificare l'ordine dei lavori Colibrì. Prima completare/consolidare gli esperimenti esistenti, archiviare patch e risultati anche negativi e fissare una baseline riproducibile con pesi, driver, contesto, qualità, cache, MTP e backend espliciti. La fase STR si apre dopo il checkpoint conclusivo di Colibrì e conferma del proprietario. La documentazione è pronta; non sono dichiarati risultati STR.

## Architettura

```mermaid
flowchart TD
    G[Generalista: tutti gli esperti accessibili] --> C[Analisi del compito e contesto]
    C --> P[Profilo di utilita a piu orizzonti]
    P --> D{Beneficio netto positivo?}
    D -->|No o incertezza| G
    D -->|Si| S[Specialista temporaneo: residenza HBM adattata]
    S --> M[Monitoraggio del routing reale e delle fasi]
    M -->|Compito stabile| S
    M -->|Cambio significativo| T[Transizione selettiva: riuso e sostituzione minima]
    T --> C
    T -->|Incertezza elevata| G
```

- **MI50:** esegue il modello principale e il router reale; mantiene in HBM la parte dei pesi di maggiore utilità prevista.
- **RAM host:** conserva il modello completo e, nella configurazione di riferimento, la KV FP16; fallback corretto sempre disponibile.
- **Pianificatore:** statistiche globali e recenti, classificazione del compito, routing osservato nel prefill, stato incrementale del contesto, previsione dei prossimi gruppi di esperti. Può essere su CPU o M40: la scelta è sperimentale, non obbligatoria.
- **Gestore cache:** confronta il valore futuro di candidati e residenti a pari scala e orizzonte; decide soltanto trasferimenti con un vantaggio netto robusto, rispettando capienza, eventi, code e banda.
- **Monitor e feedback:** rileva divergenza tra profilo previsto e routing reale, aggiorna le stime, registra riuso e sprechi, torna a una strategia generalista quando il vantaggio è incerto.

## Previsione a più orizzonti

| Orizzonte candidato | Cosa prevedere |
|---|---|
| 1–8 token confermati | Uso imminente di esperti specifici |
| 8–32 | Gruppi probabili e urgenza delle copie |
| 32–128 | Ranking adattivo degli esperti |
| 128–512 o oltre | Distribuzione di utilizzo nella fase futura |
| Contesto/compito intero | Prior iniziale, profilo di residenza e possibili transizioni |

Sono finestre da misurare, non capacità dimostrate. Sul lungo periodo prevedere una distribuzione d'uso e la stabilità del profilo, non la sequenza esatta di ogni futuro token. Il contesto intero può essere rappresentato in forma incrementale/compressa; il routing del prefill è un segnale utile ma va verificata la sua correlazione con il decode. Non assumere che gli esperti abbiano etichette semantiche univoche.

Esempio: meccanica → passaggio a Python → verifica matematica. Il pianificatore può preparare gradualmente un nuovo profilo mentre il modello continua la risposta. Quando il compito è breve, misto o imprevedibile il costo della specializzazione può non convenire.

## Principio economico

`beneficio netto = costo atteso dei miss evitati dal candidato − miss indotti dalla vittima − costo non sovrapposto della copia − overhead della decisione`

Separare conteggi osservati e probabilità previste; calibrare residenti e candidati sull'orizzonte comune. Usare isteresi, protezioni, quota elastica volatile e budget di byte. Conservare la base stabile e non azzerare la cache al cambio di profilo. Se manca un vantaggio robusto, non muovere pesi.

## Perché nasce STR

Nel precedente esperimento di Colibrì la mediana sui cinque prompt era 10,13 token/s con M40 inattiva, 9,87 con sola previsione e 9,83 con previsione + copie. Su sette prompt, 430 trasferimenti completati, 243 con uso osservato; 187 senza uso osservato (582 MB). In 406 espulsioni l'esperto rimosso è stato richiesto nuovamente dalla RAM. Il problema ipotizzato è la valutazione asimmetrica di candidato/vittima e il movimento eccessivo, non l'assenza di statistiche. Non dimostra ancora che STR avrà vantaggi.

## Documenti

- [Pipeline operativa: specializzazione per fase e metodo generale di sviluppo AI](docs/PIPELINE-OPERATIVA.md) — specifica del 21 dicembre, roadmap, milestone parallelizzabili e confronti controllati. [Traduzione inglese integrale](docs/PIPELINE-OPERATIVA.en.md).

- [Specifiche e direttive operative per Astra](docs/DIRETTIVE-ASTRA.md) — **in attesa del completamento di Colibrì**.
- [Proposta tecnica originale: cache predittiva, contesto, politica di ammissione, misure e piano P0–P4](docs/TECHNICAL-SPEC.it.md) — antecedente di STR, da preservare nella cronologia.
- [Registro delle ottimizzazioni Colibrì](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/colibri/README.md) — baseline e storico.

Ogni esperimento STR avrà un numero, commit/diff isolato, raw log, comandi, confronti, criteri di correttezza, stato e rollback. I risultati restano da produrre. Nessun invio al manutentore upstream senza approvazione del proprietario.


## Origine e stato del progetto

Questo repository autonomo è lo spazio di lavoro di riferimento di STR. Sono stati trasferiti il progetto bilingue, la specifica tecnica, le direttive e la copertina dalla [versione storica nel laboratorio Colibrì](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/str/README.md), preservata come archivio. Nessuna implementazione STR, nessun nuovo risultato sperimentale e nessun invio al manutentore upstream. Lo sviluppo offline indipendente è ora autorizzato; l'integrazione GPU rimane sospesa fino al checkpoint concordato di Colibrì e alle condizioni esplicite di non interferenza.

[Licenza e attribuzioni](NOTICE.md).

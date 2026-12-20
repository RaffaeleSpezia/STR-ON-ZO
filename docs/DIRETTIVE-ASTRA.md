# Direttive di sviluppo S.T.R.O.N.Z.O. (STR) — Astra

**20 dicembre 2026 · status: BACKLOG / non avviare prima del checkpoint Colibrì.**

🇬🇧 [English version](DIRETTIVE-ASTRA.en.md)

Leggere [README](../LEGGIMI.md) e la [specifica tecnica precedente](TECHNICAL-SPEC.it.md). Il proprietario ha deciso che STR sarà un progetto distinto, da sviluppare **dopo** il completamento delle ottimizzazioni Colibrì. Queste direttive sostituiscono l'eventuale interpretazione della precedente proposta di predizione contestuale come lavoro da eseguire immediatamente. Le correzioni semplici e comparazioni del predittore già incluse nel piano Colibrì rimangono nel piano corrente; non interrompere né duplicare prove in esecuzione. Archiviare qualunque risultato già acquisito. Nessuna nuova fase STR senza conferma del proprietario dopo il consolidamento di Colibrì.

## Gate STR-00 — Baseline e inventario

- Completare gli esperimenti Colibrì concordati, inclusi i confronti backend programmati, documentare i risultati negativi, inconcludenti e positivi, identificare la ricetta migliore **corretta e riproducibile** (non fissare a priori 12,58 token/s: è un checkpoint storico, non il riferimento futuro).
- Conservare versioni, commit, patch atomiche, hash dei GGUF/MTP, modalità di offload e cache, driver, build flags, topologia NUMA/PCIe, sampler/seed e protocollo di valutazione: stesso modello, contesto e qualità nelle successive prove STR.
- Proporre worktree/branch separato, componenti reversibili, feature flag disabilitate di default. Non alterare pesi, router, driver host o servizi funzionanti. Non effettuare acquisti, accessi o pubblicazioni esterne.
- Quando il proprietario autorizza l'avvio, numerare gli step e riportare stato/risultati sul canale Astra.

## STR-01 — Telemetria e replay causale

- Raccogliere routing esatto per (layer, expert), token e righe confermate, richieste effettive incluse speculative con stato, residenza, copie, durata/byte, miss, vittime e riuso. Separare prefill, reasoning, testo visibile e MTP.
- Replay delle scelte senza informazione futura: cache simulata con budget e comportamento reale, stessa sequenza di richieste per confronto. Oracolo offline separato (futuro noto solo al valutatore) per il limite di miss risparmiabili, non stima diretta di throughput.
- Registrare solo dati di test autorizzati; separare dataset di addestramento/calibrazione, validazione e test, inclusi compiti mai osservati e cambi di argomento.

## STR-02 — Baseline economica e politica simmetrica

- Confrontare cache generalista, profilo fisso, statistiche multiscala CPU (conteggi cumulativi ed EMA) e politica M40 esistente. Prima audit dei simboli/commit effettivi. Separare statistiche osservate da previsione: non gonfiare frequenze del candidato in modo arbitrario.
- Classificare residenti e mancanti con stessa metrica e orizzonte. Confrontare beneficio marginale netto candidato/vittima, misurare miss netti e tempo effettivo, non solo accuracy del prefetch.
- Proteggere esperti attivi/in volo e riutilizzati, isteresi, margini di incertezza, budget copie/byte, quota volatile elastica. Evitare copie e contesa quando incerto. Un errore di previsione non deve impedire al router di scegliere.

## STR-03 — Pianificazione del compito e contesto

- Prima prior di compito senza nuova rete: classificatore economico o profili statistici; integrare routing prefill e stato incrementale del contesto confrontando con la sola storia recente.
- Valutare profili multi-orizzonte 8/32/128/512 token (e oltre quando i dati lo giustificano) e tipologia/fase del compito. Se si introduce una rete multi-horizon, addestrare target di frequenza/probabilità di uso futuro per layer/esperto da trace indipendenti; misurare calibratura e generalizzazione, costo di training/inferenza ed eventuale overhead M40. Non utilizzare dati futuri in esecuzione.
- Confrontare CPU vs M40 per esattamente lo stesso algoritmo/obiettivo: comunicare stato compresso e IDs/score, non intera KV, non bloccare il motore; usare GPU ausiliaria solo se vantaggio netto.

## STR-04 — Specialista temporaneo reversibile

- Implementare la macchina a stati generalista → preparazione → specialista → transizione → generalista o altro specialista; passaggi guidati da confidence, cambiamenti reali nel routing, tempo residuo previsto e costo del trasferimento. Profilo stabile di base, piccoli aggiornamenti, mai una ricostruzione obbligatoria completa.
- Profili temporanei per compito/conversazione; se si sperimenta il riuso futuro dei profili, persistere solo metadati aggregati autorizzati, con chiavi di invalidazione per modello, quantizzazione, backend e versione predittore. Nessun salvataggio di prompt privati non autorizzato.
- Testare richieste A→A e A→B→A, compiti multi-fase interni e fuori distribuzione, interruzioni e predittore assente. Misurare transizioni oltre al throughput stabile. Router esatto sempre autoritativo e fallback RAM.

## STR-05 — Benchmark end-to-end e gates di adozione

- Parità di pesi, contesto, MTP, memoria, riscaldamento, campionamento e condizioni iniziali. Ripetizioni su prompt di riferimento, nuovi, lunghi, misti e con transizioni ripetute.
- Comparazioni: A generalista; B profilo fisso orientato al compito; C CPU adattiva; D M40 solo predice; E M40 + ammissione simmetrica; F STR con contesto multi-orizzonte e transizioni. Ablation una modifica per volta, includendo costo di avvio/aggiornamento profilo, prefill e TTFT.
- Metriche: mediana/minimo/aggregati dei token/s visibili, latenza p50/p95, tempo alla risposta corretta, miss netti, ri-miss vittime, hit HBM, byte PCIe per token e transizione, overhead CPU/GPU, tempo di recupero specializzazione, RAM/VRAM, swap/I/O/stabilità. Testare equivalenza numerica e routing a token fissati, qualità italiana, logica, codice e fedeltà documentale.
- Superamento: guadagno end-to-end ripetibile rispetto a baseline a pari qualità e configurazione. Il costo iniziale e le transizioni devono essere ripagati; esplicitare classi di richieste in cui STR peggiora e disattivarlo quando non conviene. Non promettere 15+ tok/s come risultato STR prima delle prove.
- Per step: ID, ipotesi, timestamp, hardware, commit/hash e comandi, dati grezzi, output/qualità, tabella e dispersione, conclusione motivata (accetta/scarta/inconcludente), limitazioni e rollback. Segnalare checkpoint via canale Astra, senza pubblicare automaticamente upstream.

## Consegna

Prototipo separato, flag di rollback, benchmark, README aggiornato e dossier con risultati riproducibili. Fino alla conferma di avvio, nessuna implementazione STR.

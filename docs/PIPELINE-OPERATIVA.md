# STR — Pipeline di lavoro esplicita e specializzazione per fase

**Proposta di Raffaele Spezia, 21 dicembre 2026.** Estensione della [specifica tecnica](TECHNICAL-SPEC.it.md), da sperimentare con Claude su pch24. Non è un risultato misurato e non modifica il modello o il router.

## 1. Principio operativo

Non limitarsi a dedurre il prossimo compito dai singoli token. Quando il lavoro è complesso e scomponibile, organizzarlo prima in una pipeline esplicita, con obiettivi, deliverable e passaggi. Lo stesso Qwen completo può operare successivamente in profili temporanei differenti:

| Fase | Ruolo logico di Qwen | Risultato da passare alla fase successiva |
|---|---|---|
| 1. Esplorazione | Generalista | Obiettivo, requisiti, vincoli, incertezze e alternative |
| 2. Progettazione | Specialista di dominio (es. ingegneria, economia) | Modello del problema, algoritmi, formule, ipotesi e criteri di verifica |
| 3. Pianificazione | Architetto / pianificatore | Roadmap eseguibile, dipendenze, interfacce, test e decisioni approvate |
| 4. Esecuzione | Programmatore | Codice conforme agli algoritmi e alla roadmap, test unitari, artefatti |
| 5. Verifica e integrazione | Revisore, specialista di dominio o generalista | Test funzionali e di dominio, regressioni, eventuale ritorno a una fase precedente |

Se l'algoritmo e la roadmap sono già stati elaborati in una sessione precedente, non ripetere il brainstorming: verificare che la specifica sia sufficiente e iniziare direttamente dalla fase di esecuzione. La roadmap non deve costringere a nascondere problemi imprevisti: se emergono ambiguità o un difetto dell'algoritmo, tornare esplicitamente alla progettazione, quindi riprendere.

I ruoli sono **descrizioni del compito, non etichette semantiche degli esperti MoE**. La specializzazione fisica consiste unicamente nel cambiare la residenza temporanea dei pesi utili; il router reale rimane autoritativo e tutti i pesi rimangono accessibili. Non ridurre la precisione, non potare gli esperti, non alterare i pesi.

## 2. Interfaccia fra roadmap, pianificatore STR e motore

Per ogni milestone, l'orchestratore fornisce al selezionatore metadati economici da elaborare: identificativo/versione del task e del modello, fase, dominio, tipo di operazione, durata stimata (token o finestre, non un impegno), prossime fasi probabili, obiettivo, hash/riferimenti agli artefatti di handoff, criteri di completamento, incertezza. Le stime sono correggibili e i passaggi espliciti sono segnali disponibili causalmente, non accesso ai token futuri.

STR combina questi metadati con routing reale di prefill/decode, distribuzione storica e medie su più orizzonti per prevedere l'utilità per (layer, expert). Sceglie prima un profilo stabile per la fase e lo corregge gradualmente; conserva un nucleo di esperti utili tra fasi, valuta candidati e vittime sulla stessa scala, limita le copie, astiene quando il vantaggio netto non è robusto e anticipa la prossima fase soltanto se conviene. Non impone la selezione degli esperti al router.

Per un compito lungo e omogeneo l'ipotesi è che la spesa iniziale del profilo si ammortizzi: non assumere che sia sempre così. Il selezionatore può operare su CPU o M40, solo se il vantaggio netto supera overhead di calcolo e comunicazione. L'handoff è parte della roadmap, non un secondo modello.

### Esempio: software di ingegneria

Qwen generalista comprende il problema; il profilo logico ingegnere elabora l'algoritmo e le formule e prepara casi di prova; l'architetto li trasforma in moduli e milestone con contratti e dipendenze; il profilo programmatore implementa senza dover reinventare l'algoritmo a ogni blocco. Il profilo revisore esegue verifiche; se un test rivela una formula sbagliata, ritorna a ingegnere, aggiorna la roadmap e riprende la programmazione. Il caso economico segue la stessa pipeline con una fase di dominio differente.

## 3. Esperimento distintivo — STR-C03-PHASE

Con gli stessi GGUF, prompt sostanziali, artefatti, contesto, seed/sampler, MTP e capacità HBM, testare:
1. Controllo generalista/adattivo tradizionale senza segnale della fase.
2. Roadmap identica fornita al modello, ma non al gestore STR (isola l'utilità del segnale di fase rispetto all'effetto del prompting).
3. Roadmap e segnale di fase forniti a STR, prior per tipo di attività, routing reale e ammissione simmetrica.
4. Ablation: segnale di fase solo, storia recente sola, previsione multi-orizzonte con/senza segnale; controllo a roadmap assente/errata o transizione imprevista.
5. Confrontare lavori lunghi omogenei, sviluppo da roadmap già pronta, ingegneria→programmazione→revisione, economia→programmazione, e A→B→A con storia reale. Ripetere su compiti e domini inediti. Separare le tracce di calibrazione e test; usare replay causale per isolare il costo della cache prima dell'integrazione.

Misurare sia hit/miss HBM e ri-miss vittime, byte/tempo PCIe, latenza transizione, tempo di ammortamento e overhead predittore, sia token/s visibili, TTFT, tempo complessivo fino al deliverable corretto (inclusi brainstorming, handoff, eventuali correzioni), test funzionali e di dominio. Non sommare tempi sovrapposti; non confondere miglioramento di organizzazione con miglioramento di residenza. La fase di sviluppo CPU/replay può partire su pch24; prove GPU e integrazione Colibrì restano vincolate all'isolamento operativo e al checkpoint concordato.

## 4. Criterio di successo

Lo stesso modello completo consegna un risultato equivalente o migliore, con meno tempo totale e/o trasferimenti, e sa ritornare generalista o a un'altra fase senza perdita di accesso agli esperti. Misurare anche quando il metodo peggiora e disattivarlo in quel caso. Un profilo di codice utile non dimostra l'esistenza di un gruppo fisso di «esperti programmatori». Questa è la nostra ipotesi sperimentale.

## 5. Metodo generale di lavoro con le IA — oltre STR

**Estensione del 21 dicembre 2026:** Raffaele osserva che questa procedura è utile indipendentemente dal motore di inferenza e dal modello, anche per sistemi d'IA non MoE. Il metodo trae spunto dall'esperienza del progetto Staffetta con roadmap e milestone; è una lezione operativa del proprietario, non un risultato quantitativo già dimostrato.

Il principio è restringere progressivamente lo spazio delle decisioni: iniziare con un generalista per individuare il problema, passare a specialisti di dominio per risolverlo, formalizzare gli algoritmi, trasformarli in una roadmap con milestone e contratti chiari, e infine far implementare la soluzione a programmatori. Il revisore verifica il collegamento fra requisiti, algoritmo, codice e test. Ogni agente può far emergere una lacuna e chiedere la riapertura di una decisione anziché improvvisare.

A differenza del classico vibe coding, dove il prompt evolve insieme a codice e requisiti spesso impliciti, il prodotto finale deriva da una progettazione esplicita, versionata, verificabile e ripetibile. Un nome descrittivo proposto, non un termine consolidato: **sviluppo AI guidato da specifica e milestone (AI-assisted specification-driven development)**. Può essere implementato da una singola IA che cambia ruolo in successione oppure da più agenti specializzati coordinati da Nexus. La competenza generalista iniziale non è sprecata: viene esercitata dove esplorazione e decisione hanno più valore; non va necessariamente riesercitata a ogni milestone esecutiva.

### Consegne e parallelizzazione

- Ogni milestone dichiara obiettivo, input, decisioni già prese, algoritmo, interfacce, dipendenze, artefatti attesi, criteri di accettazione, test e responsabilità. Conservare cronologia, esiti e ragioni delle modifiche.
- Rappresentare le dipendenze come un grafo aciclico di attività (DAG). Le milestone indipendenti, con interfacce concordate, possono essere eseguite in parallelo su agenti/worktree distinti; quelle dipendenti aspettano l'artefatto necessario. Evitare scritture concorrenti sullo stesso file e merging cieco. Un coordinatore cura integrazione e test di livello superiore.
- La fase di programmazione è una traduzione controllata della soluzione già progettata: meno tempo speso a reinventare algoritmi, meno rielaborazioni e maggiore verificabilità. Se il programma evidenzia un problema di dominio, riaprire la fase pertinente; non costringere un programmatore a seguire istruzioni errate.
- La stessa pipeline è applicabile a Claude, Codex, Qwen, Kimi, OpenCode o altri sistemi, senza presupporre che tutti abbiano una cache di esperti fisicamente configurabile. STR è la variante specializzata per modelli MoE: riutilizza le fasi dichiarate per ottimizzare la residenza HBM, mentre Nexus può organizzare agenti e risorse a livello superiore.
- Non trasformare ogni attività banale in una progettazione onerosa. Per richieste brevi o incerte, generalista diretto o roadmap leggera; per prodotti complessi, specifiche e gate proporzionati al rischio, costo e dipendenze.

### Ipotesi verificabile, distinta dalla velocità del modello

A parità di modello e budget, confrontare generalista end-to-end con pipeline a fasi e milestone (stesso modello), poi coordinazione multi-agente su milestone indipendenti. Stessi requisiti, test ciechi e risorse dichiarate; misurare qualità, difetti/rework, durata totale inclusa pianificazione e integrazione, costo/token complessivi, tempo a deliverable accettato, scalabilità del parallelismo. Solo dopo un confronto attribuire eventuali benefici alla metodologia anziché alla sola intelligenza del modello. Per STR, mantenere separato il confronto del documento precedente fra roadmap con/senza ottimizzazione HBM; il miglior prodotto non implica automaticamente maggiori token/s. Nessuna garanzia universale: l'overhead della procedura può superare il beneficio.

[Full English translation](PIPELINE-OPERATIVA.en.md).

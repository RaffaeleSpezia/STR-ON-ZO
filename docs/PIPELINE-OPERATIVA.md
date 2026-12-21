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

---

## English summary — explicit task pipeline and phase-aware specialization

Use a structured roadmap as a causal signal for STR, rather than relying solely on token-level prediction. A complete MoE model can logically progress through **general exploration → domain engineering/economics → architecture/roadmap → programming → review**, returning to an earlier phase whenever new evidence warrants it. When validated algorithms and specifications already exist, start at implementation instead of repeating design. Handoffs include artifacts, constraints, interfaces, acceptance tests, phase/next-phase metadata and uncertainty. STR predicts task-phase expert-use distributions and only adjusts GPU residency if the net benefit is robust; exact routing, full weights and precision remain unchanged. Roles are workload descriptors, not proven semantic expert clusters.

Evaluate identical roadmaps with phase-aware residency on/off, and ablate prompt/planning effects, phase metadata and multiscale prediction. Test homogeneous long coding, engineering and economic workflows, and A→B→A with real conversation history. Include unforeseen transitions, causal replay, independent test data, total time to a correct deliverable, quality, transfer costs and amortization. Claude may develop offline independently; M40 and MI50 integration must respect non-interference and the existing Colibrì gate. No speedup is claimed before measurement.

# S.T.R.O.N.Z.O.

![Dark Helmet from Spaceballs: original fan art at the laboratory computer](assets/grande-casco.png)

*Cover: a humorous tribute generated for the project, inspired by Dark Helmet (Grande Casco) from Spaceballs (Balle spaziali). Unofficial artwork; no affiliation with the film. Rights to the character belong to their respective owners; no rights to the character are claimed.*

**Self-Tuning Reversible On-demand Neural Zone Optimizer**

**Italian name:** Specialista Temporaneo Reversibile, Orientato alle Necessità, Zero Oblio (Temporary Reversible Specialist, Oriented to Needs, Zero Oblivion).

**Experimental project by Raffaele Spezia · 20 December 2026 · Status: independent offline design/replay authorized; GPU integration pending.**

[Versione italiana](LEGGIMI.md) · We also use the short technical name **STR** in the documentation and repository paths. A “neural zone” here means the dynamically managed placement of expert weights across host RAM and GPU VRAM, not a change to the network architecture.

## Founding idea

A single complete Mixture-of-Experts (MoE) model can act as a temporary specialist for its current task, revert to a generalist when necessary, and specialize again without a full reload, fine-tuning, pruning, or losing access to any weights. The specialist is a **temporary expert residency configuration in GPU high-bandwidth memory (HBM)**, not a second neural network or a router that restricts the model's abilities.

The original model's expert selection remains exact and authoritative. A non-resident expert remains available in the host memory pool. Specialization concerns the speed of access, not the availability of knowledge. The phrase “zero oblivion” is an architectural goal (no removal of weights or exclusion of experts), not a guarantee of flawless quality or memory.

> “An ad hoc specialist that can become a slow-thinking generalist whenever necessary, and become a fast specialist again.” — Raffaele Spezia, translated from Italian.

## Mandatory order of work

STR integration is a **subsequent phase**, distinct from Colibrì optimization. On 21 December the owner authorized independent offline design, prototyping and causal CPU replay on pch24 in parallel; the restrictions below remain applicable to live GPU integration and work that could disturb Astra. Do not start STR installations, training, or benchmarks, and do not change the order of the Colibrì work. First complete and consolidate the existing experiments, archive the patches and all results including negative ones, and establish a reproducible baseline with explicit weights, driver, context, quality, cache, MTP (multi-token prediction), and backend. The STR phase opens only after Colibrì's final checkpoint and the owner's confirmation. The documentation is ready; no STR results are claimed.

## Architecture

```mermaid
flowchart TD
    G[Generalist: all experts accessible] --> C[Task and context analysis]
    C --> P[Multi-horizon utility profile]
    P --> D{Positive net benefit?}
    D -->|No or uncertain| G
    D -->|Yes| S[Temporary specialist: adaptive HBM residency]
    S --> M[Monitor actual routing and task phases]
    M -->|Stable task| S
    M -->|Significant change| T[Selective transition: reuse and minimal replacement]
    T --> C
    T -->|High uncertainty| G
```

- **MI50:** runs the main model and its actual router; retains the expert weights with the greatest predicted utility in HBM.
- **Host RAM:** holds the complete model and, in the reference configuration, the FP16 KV cache; a correct fallback is always available.
- **Planner:** global and recent statistics, task classification, routing observed during prefill, incremental context state, and prediction of upcoming expert groups. It may run on the CPU or M40; the choice is experimental, not mandatory.
- **Cache manager:** compares the future value of candidates and resident experts on the same scale and horizon; authorizes transfers only when their net benefit is robust, respecting capacity, events, queues, and bandwidth.
- **Monitoring and feedback:** detects divergence between the predicted profile and actual routing, updates estimates, records reuse and waste, and returns to a generalist strategy when the advantage is uncertain.

## Multi-horizon prediction

| Candidate horizon | What to predict |
|---|---|
| 1–8 confirmed tokens | Imminent use of specific experts |
| 8–32 | Likely groups and urgency of transfers |
| 32–128 | Adaptive expert ranking |
| 128–512 or more | Usage distribution for the upcoming phase |
| Entire context/task | Initial prior, residency profile, and possible transitions |

These are windows to be measured, not demonstrated capabilities. Over longer horizons, predict the usage distribution and stability of the profile rather than the precise sequence of every future token. The full context may be represented incrementally or in compressed form; prefill routing is a useful signal, but its correlation with decode must be verified. Do not assume that experts have unique semantic labels.

Example: mechanical analysis → Python implementation → mathematical verification. The planner can gradually prepare a new profile while the model continues its response. For short, mixed or unpredictable tasks, specialization may not be worth its cost.

## Cost-benefit principle

`net benefit = expected cost of misses avoided by the candidate − misses induced by evicting the victim − non-overlapped transfer cost − decision overhead`

Keep observed counts and predicted probabilities separate; calibrate resident experts and candidates over a common horizon. Use hysteresis, safeguards, an elastic volatile cache allocation, and a byte budget. Preserve the stable core and do not reset the cache when the profile changes. If no robust benefit is expected, do not move weights.

## Why STR was conceived

In an earlier Colibrì experiment, the median visible-output throughput over five prompts was 10.13 tokens/s with the M40 inactive, 9.87 with prediction only, and 9.83 with prediction and prefetch. Across seven prompts, 430 transfers were completed: 243 were observed to be used, while 187 were not (582 MB transferred). In 406 evictions, the removed expert was requested again from host RAM. The suspected problem is an asymmetric assessment of candidates and eviction victims and excessive data movement, not the absence of statistics. This does not yet demonstrate that STR will provide a benefit.

## Documentation

- [Explicit workflow pipeline, phase-aware residency and general AI development method](docs/PIPELINE-OPERATIVA.en.md) — full English specification of the 21 December extension; including parallel milestones and controlled experiments. [Italian original](docs/PIPELINE-OPERATIVA.md).

- [Development directives for Astra](docs/DIRETTIVE-ASTRA.en.md) — **waiting for completion of Colibrì**.
- [Full technical specification: predictive cache, context, admission policy, measurements, and P0–P4 test plan](docs/TECHNICAL-SPEC.en.md) — English translation of the original proposal that preceded STR.
- [Colibrì optimization log](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/colibri/README.md) (Italian, with English abstract) — baseline and experimental history.

Every STR experiment will have an ID, isolated commit/diff, raw logs, commands, comparisons, correctness criteria, status, and rollback procedure. Results are still to be produced. No submission to the upstream maintainer without the owner's approval.


## Project origin and status

This standalone repository is the canonical workspace for STR. It was initialized by migrating the bilingual concept, technical proposal, development directives and cover from the [Colibrì laboratory's historical snapshot](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/str/README.en.md). The historical source has been retained; no STR implementation, new benchmark results, or upstream submission is claimed. Independent offline development is now authorized; live GPU integration remains on hold until the agreed Colibrì checkpoint and explicit non-interference conditions.

[Licence and attribution](NOTICE.md).

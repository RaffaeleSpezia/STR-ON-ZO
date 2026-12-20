# S.T.R.O.N.Z.O. (STR) — Development directives for Astra

**Self-Tuning Reversible On-demand Neural Zone Optimizer**

**20 December 2026 · Status: BACKLOG / do not start before the Colibrì checkpoint.**

[Versione italiana](DIRETTIVE-ASTRA.md) · [Project README](../README.md) · [Technical specification](TECHNICAL-SPEC.en.md)

Read the project README and preceding technical specification. The owner has decided that STR will be a separate project, to be developed **after** the Colibrì optimization work has been completed. These directives supersede any interpretation of the earlier contextual-prediction proposal as work to be performed immediately. Simple predictor corrections and comparisons already included in the Colibrì plan remain in that plan; do not interrupt or duplicate ongoing tests. Archive any results already obtained. No new STR phase without the owner's confirmation after Colibrì has been consolidated.

## Gate STR-00 — Baseline and inventory

- Complete the agreed Colibrì experiments, including scheduled backend comparisons. Document negative, inconclusive, and positive results. Identify the best **correct and reproducible** configuration (do not assume 12.58 tokens/s is the reference: it is a historical checkpoint, not the future baseline).
- Preserve versions, commits, atomic patches, GGUF/MTP hashes, offload and cache configurations, drivers, build flags, NUMA/PCIe topology, sampler/seed, and evaluation protocol. Use the same model, context, and quality in subsequent STR tests.
- Propose a separate worktree/branch, reversible components, and feature flags disabled by default. Do not alter weights, router, host drivers, or working services. Do not make purchases, change access, or publish externally.
- When the owner authorizes the start, number the steps and report status and results through Astra's channel.

## STR-01 — Telemetry and causal replay

- Collect exact routing by (layer, expert), confirmed tokens and rows, actual requests including speculative requests with state, residency, transfers, duration/bytes, misses, eviction victims, and reuse. Distinguish prefill, reasoning, visible output, and MTP.
- Replay decisions without future information: simulated cache with actual capacity and behavior; use the same request sequence for comparison. A separate offline oracle (the future is known only to the evaluator) may provide an ideal bound on avoidable misses, not a direct throughput estimate.
- Record only authorized test data; keep training/calibration, validation, and test datasets separate, including unseen tasks and topic shifts.

## STR-02 — Low-cost baseline and symmetric policy

- Compare generalist cache, fixed profile, multiscale CPU statistics (cumulative counts and exponential moving averages), and the existing M40 policy. Audit actual symbols/commits first. Keep observed statistics and predictions separate: do not arbitrarily inflate a candidate's frequency.
- Rank resident and non-resident experts using the same metric and horizon. Compare net marginal benefit for candidate versus victim, measuring net misses and actual time rather than prefetch accuracy alone.
- Protect active/in-flight and recently reused experts; use hysteresis, uncertainty margins, copy/byte budgets, and an elastic volatile allocation. Avoid transfers and contention when uncertain. A prediction error must not prevent the model router from selecting an expert.

## STR-03 — Task planning and context

- Start with a task prior without a new neural network: a low-cost classifier or statistical profiles. Integrate prefill routing and incremental context state and compare with recent history alone.
- Evaluate multi-horizon profiles at 8/32/128/512 tokens (and beyond where justified by the data), as well as task type/phase. If a multi-horizon network is introduced, train targets of future usage frequency/probability for each layer/expert using independent traces; measure calibration, generalization, training/inference cost, and any M40 overhead. Do not use future data at runtime.
- Compare CPU and M40 for exactly the same algorithm/objective: communicate compressed state and IDs/scores, not the entire KV cache; do not block the inference engine. Use the auxiliary GPU only when there is a net benefit.

## STR-04 — Temporary reversible specialist

- Implement the state machine generalist → preparation → specialist → transition → generalist or another specialist. Transitions are guided by confidence, actual routing changes, predicted remaining duration, and transfer cost. Preserve a stable core profile; make small updates, never a mandatory full rebuild.
- Maintain temporary task/conversation profiles. If future reuse of profiles is explored, persist only authorized aggregated metadata, with invalidation keys covering model, quantization, backend, and predictor version. No unauthorized storage of private prompts.
- Test requests A→A and A→B→A, tasks with internal phases, out-of-distribution tasks, interruptions, and the predictor being unavailable. Measure transitions in addition to steady-state throughput. The exact model router remains authoritative, with host RAM fallback.

## STR-05 — End-to-end benchmark and adoption gates

- Match model weights, context, MTP, memory, warm-up, sampling, and initial conditions. Repeat tests with reference, unseen, long, mixed, and repeatedly transitioning prompts.
- Comparisons: A generalist; B fixed task-oriented profile; C adaptive CPU; D M40 prediction only; E M40 + symmetric admission; F STR with multi-horizon context and transitions. Ablate one change at a time, including profile startup/update cost, prefill, and TTFT.
- Metrics: median/minimum/aggregate visible tokens/s, p50/p95 latency, time to a correct answer, net misses, re-misses of eviction victims, HBM hit rate, PCIe bytes per token and transition, CPU/GPU overhead, time to recover specialization, RAM/VRAM, swap/I/O/stability. Test numerical equivalence and routing with fixed tokens, Italian language quality, logic, code, and fidelity to source documents.
- Acceptance: repeatable end-to-end benefit against the baseline at equivalent quality and configuration. Initial and transition costs must be recovered. Explicitly identify classes of requests for which STR is worse, and disable it when not worthwhile. Do not promise 15+ tokens/s as an STR result before testing.
- For every step: ID, hypothesis, timestamp, hardware, commit/hash and commands, raw data, output/quality, results table and dispersion, justified decision (accept/reject/inconclusive), limitations, and rollback. Report checkpoints via Astra's channel without automatically publishing upstream.

## Deliverables

Separate prototype, rollback flag, benchmarks, updated README, and a dossier with reproducible results. No STR implementation until authorization to start.

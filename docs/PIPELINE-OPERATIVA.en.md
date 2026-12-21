# STR — Explicit workflow pipeline and phase-specific specialization

**Proposal by Raffaele Spezia, 21 December 2026.** Extension of the [technical specification](TECHNICAL-SPEC.en.md), to be tested with Claude on pch24. It is not a measured result and does not change the model or router. [Italian original](PIPELINE-OPERATIVA.md).

## 1. Operating principle

Do not rely solely on inferring the next task from individual tokens. When a job is complex and decomposable, first organize it into an explicit pipeline, with objectives, deliverables and transitions. The same complete Qwen model can successively operate under different temporary profiles:

| Phase | Qwen's logical role | Output handed to the next phase |
|---|---|---|
| 1. Exploration | Generalist | Objective, requirements, constraints, uncertainties and alternatives |
| 2. Design | Domain specialist (e.g. engineering, economics) | Problem model, algorithms, formulas, assumptions and verification criteria |
| 3. Planning | Architect / planner | Executable roadmap, dependencies, interfaces, tests and approved decisions |
| 4. Execution | Programmer | Code implementing the algorithms and roadmap, unit tests, artifacts |
| 5. Verification and integration | Reviewer, domain specialist or generalist | Functional and domain tests, regressions, possible return to an earlier phase |

If the algorithm and roadmap have already been developed in a previous session, do not repeat brainstorming: verify that the specification is sufficient and begin directly with implementation. The roadmap must not force unexpected problems to be concealed; if ambiguities or an algorithm defect emerge, explicitly return to design and then resume.

The roles are **task descriptions, not semantic labels for MoE experts**. Physical specialization only changes the temporary residency of useful weights; the actual router remains authoritative and every weight remains accessible. Do not reduce precision, prune experts or modify weights.

## 2. Interface between roadmap, STR planner and inference engine

For each milestone, the orchestrator provides the selector with inexpensive metadata to process: task and model identifier/version, phase, domain, operation type, estimated duration (tokens or windows, not a commitment), likely next phases, objective, hashes/references to handoff artifacts, completion criteria, and uncertainty. Estimates can be corrected; explicit transitions are causally available signals, not access to future tokens.

STR combines these metadata with actual prefill/decode routing, historical distributions and averages at multiple horizons to estimate utility by (layer, expert). It first chooses a stable phase profile and adjusts it gradually; preserves a core of experts useful across phases, compares candidates and victims on the same scale, limits copies, abstains when the net advantage is not robust, and anticipates the next phase only when beneficial. It does not impose expert selections on the router.

For a long, homogeneous task, the hypothesis is that the initial profile cost can be amortized; this must not be assumed universally. The selector may run on CPU or M40 only if the net advantage exceeds computation and communication overhead. The handoff is part of the roadmap, not a second model.

### Example: engineering software

A generalist Qwen understands the problem; the logical engineer profile develops the algorithm, formulas and test cases; the architect converts these into modules and milestones with contracts and dependencies; the programmer profile implements without having to reinvent the algorithm at each block. The reviewer profile runs verification; if a test reveals a wrong formula, return to engineer, update the roadmap and resume programming. An economics use case follows the same pipeline with a different domain phase.

## 3. Distinctive experiment — STR-C03-PHASE

With the same GGUF files, substantive prompts, artifacts, context, seed/sampler, MTP and HBM capacity, test:

1. Traditional generalist/adaptive control without a phase signal.
2. Identical roadmap supplied to the model but not the STR manager (isolates the phase signal's value from the effect of prompting).
3. Roadmap and phase signal supplied to STR, activity-type prior, actual routing and symmetric admission.
4. Ablation: phase signal alone, recent history alone, multi-horizon prediction with/without phase signal; controls with absent/incorrect roadmap or unexpected transition.
5. Compare long homogeneous jobs, development from an existing roadmap, engineering→programming→review, economics→programming, and A→B→A with real conversation history. Repeat on unseen tasks and domains. Separate calibration and test traces; use causal replay to isolate cache cost before integration.

Measure HBM hits/misses and victim re-misses, PCIe bytes/time, transition latency, amortization time and predictor overhead, as well as visible tokens/s, TTFT, total time to a correct deliverable (including brainstorming, handoffs and corrections), and functional and domain tests. Do not add overlapping times; do not confuse improved organization with improved residency. CPU/replay development can begin on pch24; GPU tests and Colibrì integration remain subject to operational isolation and the agreed checkpoint.

## 4. Success criterion

The same complete model delivers an equivalent or better result with less total time and/or fewer transfers, and can revert to a generalist or another phase without losing access to experts. Also measure when the technique performs worse and disable it in those cases. A useful coding profile does not establish the existence of a fixed group of “programmer experts.” This is our experimental hypothesis.

## 5. General method for working with AI — beyond STR

**Extension of 21 December 2026:** Raffaele observes that this procedure is useful independently of the inference engine and model, including non-MoE AI systems. The method draws on the Staffetta project's experience with roadmaps and milestones; it is the owner's operational lesson, not an already demonstrated quantitative result.

The principle is to narrow the decision space progressively: begin with a generalist to identify the problem, move to domain specialists to solve it, formalize the algorithms, convert them into a roadmap with clear milestones and contracts, and finally have programmers implement the solution. A reviewer verifies the connections between requirements, algorithm, code and tests. Each agent can identify a gap and request that a decision be reopened instead of improvising.

Unlike classic vibe coding, where the prompt evolves alongside code and often implicit requirements, the final product follows from an explicit, versioned, verifiable and repeatable design. A proposed descriptive name, not a standardized term: **AI-assisted specification-driven development with milestones**. It may be implemented by a single AI changing roles sequentially, or by multiple specialized agents coordinated by Nexus. Initial generalist competence is not wasted: it is used where exploration and decision-making are most valuable, and need not necessarily be exercised again at every implementation milestone.

### Deliverables and parallelization

- Every milestone declares its objective, input, decisions already taken, algorithm, interfaces, dependencies, expected artifacts, acceptance criteria, tests and responsibilities. Preserve chronology, outcomes and reasons for changes.
- Represent dependencies as a directed acyclic graph (DAG). Independent milestones with agreed interfaces can execute in parallel in distinct agent sessions/worktrees; dependent milestones wait for the required artifact. Avoid concurrent writes to the same file and blind merges. A coordinator handles integration and higher-level tests.
- Programming is the controlled translation of an already designed solution: less time reinventing algorithms, less rework and greater verifiability. If the program reveals a domain problem, reopen the relevant phase rather than forcing a programmer to follow incorrect instructions.
- The same pipeline applies to Claude, Codex, Qwen, Kimi, OpenCode or other systems, without assuming that each has a physically configurable expert cache. STR is the specialized variant for MoE models: it uses the declared phases to optimize HBM residency, while Nexus can organize agents and resources at a higher level.
- Do not turn every trivial task into a costly planning exercise. Use a direct generalist or lightweight roadmap for short or uncertain requests; for complex products, scale specifications and gates to risk, cost and dependencies.

### A testable hypothesis, distinct from model speed

With equal model and budget, compare end-to-end generalist work against a phase-and-milestone pipeline using the same model, then evaluate multi-agent coordination over independent milestones. Use identical requirements, blind tests and declared resources; measure quality, defects/rework, total duration including planning and integration, total cost/tokens, time to accepted deliverable and parallel scalability. Attribute any benefit to the methodology rather than merely to model intelligence only after controlled comparison.

For STR, keep the preceding roadmap with/without HBM optimization comparison separate: a better product does not automatically imply a higher token rate. There is no universal guarantee; procedural overhead may exceed the benefit.

## 6. Strategic planning, adaptive prediction and experience memory

**Extension of 21 December 2026, proposed by Raffaele Spezia.** STR should not repeat the same prediction and expert management mistakes on every task. Preserve operational experience separately from predictor weights. The following is a research specification, not a demonstrated result.

### Three coordinated levels

1. **Strategic planning before inference:** a generalist AI (possibly different from Qwen) can analyze the entire roadmap and, given empirical statistics about the model's experts, produce a companion GPU memory plan in JSON: milestone, expected utility profile per (layer, expert), useful residents shared across phases, candidates to prepare for the following phase, estimated duration, confidence, cost and byte constraints. Do not invent semantic competencies for experts; the plan is a revisable prior, not a mandatory call list. Without reliable data, start with a generalist profile.
2. **Neural predictor:** learns multi-horizon usage distributions from real traces, conditioned on roadmap, milestone and observed routing. Evaluate lightweight networks against a statistical prior and the previous predictor; predict the utility of a set over time, not necessarily every future ID. The M40 is a candidate for non-blocking prediction, not a requirement. Validate generalization to unseen tasks.
3. **Parametric feedback controller:** adjusts operational configurations, not model weights. Candidate horizons, planning cadence, admission/eviction margin, minimum residency, hysteresis, protections, transient budget, copy/byte budget and minimum confidence. Observe victim re-misses, wasteful transfers, costs and phase changes. If thrashing increases, it may raise the threshold and stabilize the profile or evaluate a longer horizon; if the profile becomes obsolete or long-horizon prediction loses calibration, shorten the horizon or revert to generalist. Do not assume that extending the window always solves the problem. Bound changes, require sufficient observation windows, cooldown, rollback and measured net benefit against the control. Avoid oscillation and interference with actual routing.

### Persistent experience memory

Propose a compact local registry (e.g. SQLite for metadata and compressed/hash-addressed files for heavy traces; technology to be validated). Each record describes an actual test or replay, distinguishes provenance and records positive, negative or inconclusive outcomes. Do not turn failed attempts into universal rules: remember the conditions under which they failed as well.

| Field | Contents |
|---|---|
| Identity and compatibility | Experience ID, model/tokenizer/weight hashes and precision, backend/version, HBM cache and budget, MTP, context, topology, predictor/policy version |
| Descriptors | Work type, domain, milestone/phase, transition, observed duration, reference/hash of authorized roadmap and artifacts; optionally a compressed representation, no unauthorized private prompts |
| Prediction and configuration | Initial prior, ranking/distributions per layer/expert and horizon, confidence, thresholds, windows, cooldown, budget and operational changes over time |
| Observed outcome | Actual routes, accesses/misses, copy bytes/time, reused eviction victims, unused transfers, latency/overhead, model timings and quality/deliverable where measurable |
| Decision | Reusable / review / reject / inconclusive, reasoning, comparable baseline, repetition count, uncertainty and timestamp |

At the next milestone, retrieve compatible and similar experiences; select a **non-binding** initial prior and configuration based on actually observed benefit and reliability, then correct them using current telemetry. Expert IDs must not be assumed transferable to a different checkpoint. Invalidate or segregate profiles when model, quantization, backend, cache or conditions affecting validity change. Do not blindly reuse the fastest record or confuse correlation with causation. Retain failures and history; compact with deduplication and auditable aggregates without losing provenance. Back up and recover according to Nexus project policy, without storing secrets.

The system can improve its **configuration and decisions** through memory even with fixed neural weights. Optional predictor retraining on additional traces with separate validation is a distinct process, not mandatory after every experience. Preserve versions and rollback; experience memory does not demonstrate learning in the weights of Qwen itself.

### STR-C03-MEM: essential tests, first with causal replay

- Compare on identical roadmap and routes: static policy, planner+predictor, adaptive controller without memory and with compatible prior experiences. Include the statistical-only baseline without ruling out a neural model. Separate training/calibration data from unseen test tasks; no future information at runtime. Also evaluate cold memory, recurring similar milestones, A→B→A, incorrect roadmaps and outdated profiles.
- Previously archived experiences: the earlier M40 system was not adopted because gains were not robust; the A–E comparison and replay tests report eviction costs and unnecessary transfers. [Historical laboratory log](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/tree/main/docs/colibri). Do not infer STR's efficacy from those results. With few independent examples, disclose limits and do not simulate the availability of missing data.
- Metrics: net misses, victim re-misses, PCIe bytes/time per token and transition, HBM hits, controller cost/stability, total time to correct deliverable and tokens/s at equal quality. Replay does not demonstrate tokens/s; perform end-to-end measurement only after authorization and the Colibrì checkpoint, with isolation. Memory is useful only if it reduces unnecessary experimentation and total time without degradation.

No new GPU activity during Astra's test; preserve the separately authorized pch24 development. Do not change Qwen's weights, router or precision. The aim is a flexible selector that accumulates experience, not a system that autonomously modifies the main network.

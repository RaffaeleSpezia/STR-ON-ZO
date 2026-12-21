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

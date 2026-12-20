# Colibrì / STR — Task-oriented dynamic expert profile

**Self-Tuning Reversible On-demand Neural Zone Optimizer**

**Experimental proposal v0.1 · 20 December 2026**  
Concept: Raffaele Spezia; technical development of the proposal: ChatGPT; implementation and validation planned with Astra on the MI50 laboratory. Status: **project to be implemented and measured**, not an established result. No changes to the router, weights, or quantization.

[Original Italian specification](TECHNICAL-SPEC.it.md) · [STR project README](../README.md) · [Current development directives](DIRETTIVE-ASTRA.en.md)

**Scheduling note:** this is a translation of the original Colibrì proposal that preceded the standalone STR project. The current development directives take precedence: STR development must wait for the Colibrì optimization checkpoint and the owner's confirmation. Previously scheduled Colibrì tests remain in the Colibrì plan.

## 1. Objective: an ad hoc model for each task, without changing the model

A Mixture-of-Experts (MoE) model retains all its experts, but the inference engine must decide which weights reside in the GPU's high-bandwidth memory (HBM). The idea is to construct a **task-specific residency configuration** before and during each request. This is a specialization of the cache and inference preparation, not model training or pruning. All experts remain accessible from host RAM, and the exact model router retains the final decision.

Separate two functions:
- **Task planning:** which experts will be most useful throughout a phase of work?
- **Tactical prefetch:** which non-resident experts are actually worth transferring before they are needed?

The planner does not produce answers on behalf of the main model, alter the router's choices, or decode the entire response in advance. The goal is to increase end-to-end throughput by decreasing traffic, waiting, and unnecessary replacements.

## 2. Experimental evidence and limitations of the previous version

From the laboratory reports of 20 December (measurements reported by the agent, not independently replicated):

| Configuration, five-prompt suite | Median visible tokens/s | Minimum |
|---|---:|---:|
| M40 inactive | 10.13 | 9.68 |
| M40 predictions without transfers | 9.87 | 9.60 |
| M40 predictions with prefetch | 9.83 | 9.32 |

Across seven prompts, 430 transfers were completed: 243 experts were used at least once, while 187 were not observed to be used (582 MB transferred). In 406/430 evictions, the removed expert was requested again from host RAM; 92 previously prefetched experts were removed and then requested within eight MTP verification cycles. The median lead time for prefetched experts that were used was 346 ms. It is not yet known how many penalties would have been avoided without individual transfers; counterfactual replay is required. The M40 configuration was not adopted.

Version reported by the laboratory:
- `Counts.add`: statistics keyed by (layer, expert), 48 × 512 experts, cumulative counts and decaying averages (half-lives of 8/32/64/512 rows).
- `Counts.plan`: uses statistics, two hidden vectors of 2,560 elements, and position information; averages two network outputs, masks resident experts, and ranks 192 candidates. One plan is sent every 16 confirmed tokens; plans are discarded after 32 tokens.
- `pm_poll`: up to 32 transfers per plan, two per position, subject to queue capacity. Temporarily raises a candidate's frequency to max(observed frequency, round(score × 1280)).
- `pick_victim`: uses the regular cache policy without a future estimate for the eviction victim on the same scale; protects in-use/in-flight and recent experts.
- The M40 computes the ranking and synchronizes on the CUDA side; communication on the inference-engine side is non-blocking. Weights move RAM→MI50, not M40→MI50.
- The exact training horizon of the outputs must be checked in the source code. These details were reported by a read-only copy of the session and must be verified against the actual commit.

The suspected flaw is asymmetry between candidate admission and victim assessment, not the absence of moving averages. A good candidate may replace an even better resident expert; a correct prefetch can therefore reduce performance.

## 3. Proposed architecture: hierarchical prediction and context

| Candidate horizon | Objective | Possible signals |
|---|---|---|
| 1–8 confirmed tokens | Urgency of an individual expert | Recent hidden state, latest routing, layer sequences |
| 8–32 | Likely near-term groups | Recent averages and phase changes |
| 32–128 | Adaptive ranking | Recent frequencies, per-layer distributions, context and phase |
| 128–512 (or more) | Residency profile for the phase | Task representation, history, routing trends |
| Entire request/conversation | Initial prior and long-term adaptation | General profile, text/input or compressed representations, routing observed during prefill |

These horizons are experimental parameters, not demonstrated capabilities. Count confirmed tokens and MTP rows/cycles separately. A configured context of 262,144 positions does not imply the ability to predict that many future tokens accurately.

For longer horizons, estimate a distribution supported by data, not the identity of every future expert. For mixed tasks (e.g. technical descriptions, mathematical reasoning, code generation, and verification), predict possible phase transitions without assuming that experts have unique semantic labels.

### Flow

1. **Global prior:** COLI_USAGE profile and historical statistics, with a safe fallback.
2. **When a prompt arrives:** lightweight task classifier using a compressed representation of the request and/or available context. Avoid a second full pass over the context if its cost cancels the benefit.
3. **During prefill:** update the profile using newly observed actual routing. Work in blocks without delaying the first token; compare the prefill profile with the subsequent decode distribution (do not assume they match).
4. **Decode:** update estimates at multiple scales using only confirmed events; recalculate at an adaptive cadence or when the task changes significantly.
5. **End of task:** update aggregated statistics only under the chosen persistence policy; keep calibration and test data separate. Do not store sensitive prompts in the repository.

The predictor may use incremental context state (summary/embedding or already available vectors) without receiving the entire KV cache or the weights. Access to all tokens is an option to evaluate, not a requirement. If a network is trained to predict profiles, the objectives are usage counts or probabilities for the next H tokens, separated by layer/expert and horizon. Future labels are used only during offline training/replay. No future information may leak into the predictor at runtime.

### State machine: temporary specialist and reversible generalist

Raffaele's formulation: “An ad hoc specialist that can become a slow-thinking generalist whenever necessary, and become a fast specialist again.”

- **Generalist:** global residency profile and ordinary adaptation. Initial or fallback state in case of uncertainty, heterogeneous workload, an unexpected topic shift, or unavailable predictions. The model does not lose its capabilities; host access costs may be higher, but this must be measured.
- **Preparation:** the planner proposes a profile specific to the task/phase, with confidence and estimated transition cost. Update only experts whose expected benefit over the new phase justifies the cost; use opportunistic, non-blocking transfers.
- **Specialist:** stable profile highly relevant to the task, with exact routing and host RAM fallback. It is neither a separate model nor an irreversible subset of experts; only residency is specialized.
- **Transition:** if observed routing persistently diverges from the profile, reduce aggressiveness, retain still-useful experts, and move to the logical generalist state or directly to the next profile. Do not empty and refill the entire cache from scratch. Hysteresis, cooldown, byte budgets, and plan expiry prevent oscillation.

Dedicated experiment: homogeneous requests A→A and mixed requests A→B→A (for example mechanics, code, text analysis), plus a prompt with internal phase changes and unexpected cases. Compare fixed generalist cache, adaptive planning, and return to generalist. Measure steady-state hit rate and throughput, bytes and time per transition, time to recover the target hit rate, TTFT, and throughput for the entire task. No promise of semantic expert specializations or acceleration before testing.

## 4. From prediction to decision: net cost

Keep **actual measured frequencies** separate from network estimates, without arbitrarily boosting historical frequency. Calibrate non-resident candidates and residents using the same metric and horizon.

For a candidate c and a resident v that can be evicted, calculate:

```
benefit(c, v, H) =
    expected_cost_of_avoided_misses(c, H)
  - expected_cost_of_induced_misses(v, H)
  - incremental_non_overlapped_prefetch_cost(c)
  - incremental_decision_cost

admit only if benefit > robust_margin
```

For each expert, estimate not only expected accesses, but also marginal misses under the cache policy, bytes, and time on the critical path. Do not double-count costs already included; distinguish overlapping asynchronous transfer from actual waiting time. Expert sizes, buffer compatibility, residency by layer, and releasable memory are real constraints. With multiple victims, sum actual eviction costs; use a hysteresis threshold to avoid oscillation. The ranking guides residency; it is not an unconditional transfer order.

- Protect active/in-flight experts and those with imminent reuse; evaluate an elastic allocation for temporary prefetch with expiry, rather than an arbitrary fixed deduction from HBM.
- Do not promote unlikely or duplicate experts; limit bytes/coverage per window, queue size, and available bandwidth, and reduce aggressiveness amid congestion.
- Prediction must not block inference. If it arrives late, is uncertain, or offers no benefit, do not transfer.
- No privileged future information and no bypassing of exact routing. Evict only when the backend confirms buffers/events are safe.

## 5. Implementation and test plan

Each variant has an isolated commit/diff, feature flag disabled by default, and immediate rollback. Verify the actual code first and preserve the working baseline. No global modifications to drivers or weights. Do not interrupt ongoing tests. The standalone STR roadmap and start gate are documented in the [current Astra directives](DIRETTIVE-ASTRA.en.md).

### P0 — Causal replay and improvement bound
Record traces of confirmed routing and actual inference-engine requests (including MTP rows and rejections, distinguishing them). Timestamp/position, IDs, score, residency, misses, transfers, bytes, duration, victims, and reuse. Reproduce cache state, effective capacity, queues, and safeguards. An offline oracle that sees future accesses serves only as an ideal bound on misses, not an implementable policy or direct estimate of tokens/s.

### P1 — Multiscale ranking without a network
Compare the baseline with M40 off against cumulative frequencies / EMA / adaptive combination on CPU. Compare the same admission policy; prefill as a warm start; measure actual overhead. A low-cost rule may or may not outperform the neural network: it is a comparison, not a conclusion.

### P2 — Symmetric admission
Extend the existing predictor with a future assessment of victims, benefit comparison, and hysteresis. Separate the already developed temporary protection, admission gate, and transfer budget through ablation. Measure behavior with the same plans and capacity.

### P3 — Long-horizon task predictor
First test simple task priors and the prefill-derived profile; then compare a multi-horizon network, incremental context, and hidden features. Train/calibrate on traces separate from the test set, with unseen prompts and long conversations involving goal changes. Test 8/32/128/512 confirmed-token horizons and a global profile; evaluate ranking error, calibration, net hits/misses, and speed. Planning cadence must be a parameter; do not predict beyond the window in which predictions are informative.

### P4 — End-to-end laboratory validation
Compare A/B/C and ablations on the same revision, same GGUF/MTP/context of 262,144, FP16 KV in host RAM, same NUMA configuration, HBM capacity and initial policy, and documented sampler and warm-up. Repeat on familiar, unseen, multi-phase, and long-context prompts. Recent baseline reported by the session: 26 GiB, median 12.20 tokens/s with standard MTP; 12.58 with different MTP tuning (minimum 11.41; five prompts). Do not add effects or use the 10.13 baseline when MTP or capacity changes simultaneously. Re-establish the contextual control for each series.

Comparisons:  
A. M40 off, best current configuration.  
B. Low-cost CPU ranking, without a network.  
C. M40 prediction only, no transfers.  
D. M40 + current prefetch.  
E. M40 + symmetric admission.  
F. E + task/prefill profile + long horizon (with and without individual components).

Metrics:
- median/minimum/aggregate visible tokens/s, p50/p95 latency, TTFT/prefill, and total time to a correct answer;
- HBM distribution, net misses avoided relative to causal control, victim re-misses over multiple horizons, discarded transfers, host→GPU bytes per token, queue, GPU/CPU/M40 time, synchronization, and contention;
- unchanged quality/routing at fixed tokens, numerical checks, fidelity/code/logic test prompts; report text differences or hallucinations;
- memory/VRAM, swap/file I/O, and stability. No silent quality regression or context changes.

Adoption criterion: a repeatable end-to-end benefit, not merely more correct predictions. If CPU statistics and the network provide the same benefit, prefer the lower-cost solution and leave the M40 available. Upstream publication is separate and subject to the owner's decision.

## 6. Status and references

- [Overall Colibrì laboratory log](https://github.com/RaffaeleSpezia/qwen4-amd-instinct-mi50/blob/d999cc5b89871d983cdcc77877035dba99cae77d/docs/colibri/README.md) (Italian with English abstract).
- Experimental reports of 20 December 2026 and predictor details: internal laboratory source (not published raw logs).
- This strategy is a technical hypothesis. Numerical results for the new admission policy and long-horizon contextual predictor **are not available yet**. Document positive, negative, or inconclusive outcomes of each phase with reproduction instructions, patches, and data.

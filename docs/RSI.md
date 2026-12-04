# RSI Research Notes

This note describes the repository's experimental recursive self-improvement (RSI) work and the evidence it currently supports. It documents source code, not a benchmark result.

## Scope

In Rogue Colony, “RSI” refers to experiments that change an agent swarm's orchestration scaffold or workspace harness, then evaluate the candidate against bounded tasks. The benchmark code models a fixed language model with a mutable scaffold; it does not train or rewrite the model's weights. This is narrower than the broad idea of an AI system autonomously improving its own model and research process.

## What is implemented

### Scaffold evolution benchmark

[`sabrina_console_desktop/swarm_evo_bench.py`](../sabrina_console_desktop/swarm_evo_bench.py) defines a scaffold containing coordinator and worker counts, concurrency limits, context excerpt limits, and recovery policy. Its benchmark suite separates a search split, a regression gate, and a held-out split with a canary task. A deterministic perturbation injector can introduce specified execution and context faults.

Candidate promotion requires no regression on the gate, staying within the token budget, and a strict improvement under the runner's search/gate comparison. The runner then reports held-out and cross-model transfer results. In the current source, those final held-out and transfer scores are reported after candidate selection; a positive change on those scores is not itself a promotion condition. The scaffold and scorecard serialize `execution_authorized: false`.

The source defines scorecards, but this branch adds no run result and makes no capability-gain claim. A published result should include its source commit, benchmark-suite version, exact model IDs, budget, run environment, and scorecard.

### Harness revision and rollback

[`swarm_console/harness_updates.py`](../swarm_console/harness_updates.py) stores candidate harness settings against a base revision. Its offline probe runs the baseline and candidate against the same fixture responses in disposable, read-only sandboxes. The probe checks fixture reading, blocked writes, instruction loading, and turn limits. Activation requires a passing probe against the current base; rollback restores the base revision.

### Swarm topology and promotion gate

[`swarm_console/eulerian_topology.py`](../swarm_console/eulerian_topology.py) represents hubs, arbiters, bridges, and leaves in an m-Eulerian forest. Its code checks tree structure, local degrees, a Riemann–Hurwitz count, and the number of outer-face promotion ports. Bridge policies restrict which artifacts can cross between connected components. `LogFinPromotionGate` requires an active port, a connected source slot, and a registered checker that accepts the artifact.

These are implementation-level data structures and checks. The mathematical literature below motivates parts of the representation; the presence of code-level invariants does not by itself prove that this implementation realizes a published bijection, improves an LLM, or is safe for arbitrary tasks.

## Evidence boundary

- The benchmark varies orchestration settings and recovery policy; it does not modify foundation-model weights.
- The benchmark's hard promotion gate applies to its search and regression-gate scores. Held-out and transfer results are reported for scrutiny, not used as promotion gates in the current source.
- Structural assertions validate the represented graph according to the code's own rules. They are not empirical evidence of better task performance.
- No credentials, campaign IDs, user-specific telemetry, or local runtime state belong in this public research note.

## References

### Project source

- [`swarm_evo_bench.py`](../sabrina_console_desktop/swarm_evo_bench.py) — scaffold benchmark and scorecard generation.
- [`harness_updates.py`](../swarm_console/harness_updates.py) — candidate probes, activation, and rollback.
- [`eulerian_topology.py`](../swarm_console/eulerian_topology.py) — graph invariants and artifact promotion gate.
- [`workspace_sandbox.py`](../swarm_console/workspace_sandbox.py) — workspace tool and write policies.
- [`runtime.py`](../swarm_command/runtime.py) — task-scoped tool manifest and execution policy.

### Research background

1. Mireille Bousquet-Mélou and Gilles Schaeffer, [“Enumeration of Planar Constellations,” *Advances in Applied Mathematics* 24(4), 337–368 (2000)](https://doi.org/10.1006/aama.1999.0673). Background on planar constellations, permutation factorizations, and their tree/map correspondences.
2. I. P. Goulden and Luis G. Serrano, [“A Simple Recurrence for Covers of the Sphere with Branch Points of Arbitrary Ramification,” *Annals of Combinatorics* 10, 431–441 (2006)](https://doi.org/10.1007/s00026-006-0298-2), [arXiv:math/0508226](https://arxiv.org/abs/math/0508226). Background on genus-zero branched covers, factorizations, and m-Eulerian trees.
3. Aman Madaan et al., [“Self-Refine: Iterative Refinement with Self-Feedback,” NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html), [arXiv:2303.17651](https://arxiv.org/abs/2303.17651). Example of test-time output refinement through iterative feedback; it is related background, not evidence for this repository's benchmark results.
4. Jiaxin Huang et al., [“Large Language Models Can Self-Improve,” EMNLP 2023](https://doi.org/10.18653/v1/2023.emnlp-main.67), [arXiv:2210.11610](https://arxiv.org/abs/2210.11610). Studies self-generated reasoning data and fine-tuning, a different mechanism from Rogue Colony's scaffold search.

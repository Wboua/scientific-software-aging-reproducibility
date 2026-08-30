# Final LRCM matrix

Generated from retained case metadata by `analysis/scripts/run_analysis.py`. Values represent the strongest evidence-supported state reached after the documented reconstruction protocol. Initial outcome, bounded repair, recovery status, external eligibility, and mechanism coding are stored separately. `N/A` and `UNKNOWN` are excluded from dimension-specific denominators and are not failures.

| ID | Artifact | A | I | B | E | N | P | H | Repair |
|---|---|---|---|---|---|---|---|---|---|
| PS001 | DLinear / LTSF-Linear | PASS | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | SAT | N/A |
| PS002 | Hidet | PASS | N/A | N/A | N/A | N/A | N/A | UNSAT | RL0 |
| PS003 | SciJava Ops | PASS | PASS | PASS | PASS | UNKNOWN | PARTIAL | SAT | RL0 |
| PS004 | TimeX++ | PASS | PASS | PASS | PARTIAL | UNKNOWN | N/A | SAT | RL3 |
| PS005 | ADSketch | PASS | PASS | PASS | PASS | PARTIAL | UNKNOWN | SAT | RL2 |
| PS006 | RQuBE / BBFS | PASS | PASS | PASS | PARTIAL | N/A | N/A | SAT | RL0 |
| PS007 | Data Race artifact | PASS | PASS | N/A | N/A | N/A | N/A | UNSAT | RL0 |
| PS008 | RAJAPerf | PASS | PASS | PASS | PASS | PASS | PARTIAL | SAT | RL2 |
| PS009 | NPB-CPP | PASS | PASS | PASS | PASS | PASS | UNKNOWN | SAT | RL3 |
| PS010 | mgm | PASS | PARTIAL | N/A | PARTIAL | PARTIAL | N/A | SAT | RL2 |

The matrix should be read as a capability profile, not as a single reproducibility score. In particular, `E`, `N`, and `P` are distinct endpoints: execution does not establish scientific-result fidelity, and scientific correctness does not establish performance comparability.

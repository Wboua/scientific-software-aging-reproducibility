# Data dictionary

This dictionary defines the classifications used in the replication package. Capability states describe the strongest claim supported by retained evidence after the documented reconstruction protocol. They do not encode the initial execution outcome, repair depth, or amount of analyst effort.

## Capability states

- `PASS`: the applicable case-specific criterion was evaluated and fully supported by retained evidence.
- `PARTIAL`: a scientifically meaningful subset was supported, but the full target or comparison criterion was not established.
- `FAIL`: an applicable criterion was evaluated and demonstrably not satisfied.
- `N/A`: the dimension is inapplicable or cannot legitimately be evaluated because an external prerequisite is unsatisfied.
- `UNKNOWN`: the dimension is potentially applicable, but retained evidence is insufficient for classification.

`N/A` and `UNKNOWN` are analytically distinct. Neither is treated as `FAIL`, and both are excluded from dimension-specific rate denominators.

## LRCM dimensions

- `A` — **availability**: the identified artifact can be obtained from a retained or verifiable source.
- `I` — **installability**: required dependencies and runtime components can be resolved sufficiently for the declared target.
- `B` — **buildability**: compilation or equivalent build preparation succeeds where a build stage applies.
- `E` — **executability**: the declared experimental target or a meaningful documented subset runs to completion.
- `N` — **scientific-result fidelity**: retained output satisfies a defensible case-native scientific, numerical, or correctness oracle.
- `P` — **performance fidelity**: retained measurements support comparison with an appropriate performance target under a sufficiently comparable protocol.

The dimensions are not interchangeable: `E` does not imply `N`, and `N` does not imply `P`.

## External eligibility

`H` records required external hardware or infrastructure independently of the software-capability vector:

- `SAT`: the prerequisite is satisfied for the evaluated target;
- `UNSAT`: the prerequisite is not satisfied; and
- `UNKNOWN`: retained evidence does not establish eligibility.

An unsatisfied external prerequisite can make downstream dimensions `N/A` without constituting a software failure.

## Repair depth

- `RL0`: no repair beyond following the available procedure.
- `RL1`: environment or configuration intervention.
- `RL2`: dependency or toolchain intervention.
- `RL3`: build, packaging, portability, or path intervention.
- `RL4`: scientific-source or target-computation modification.
- `N/A`: intervention depth cannot be established from retained evidence.

RQ3 treats `RL1`–`RL3` as bounded repair. Repair level is recorded independently of initial outcome, final capability state, and recovery status. `RL4` is not counted as recovery without scientific-code modification.

## Initial and recovery outcomes

- `ootb_outcome`: strongest outcome observed before intervention (`PASS`, `PARTIAL`, `FAIL`, `N/A`, or `UNKNOWN`).
- `recovery_status`: whether an initially failing case reached a supported downstream state after bounded intervention. Trace-incomplete historical cases remain separate from evidenced repair outcomes.

## Mechanism coding

Mechanisms identify evidenced barriers or drift processes, such as dependency decay, toolchain drift, environment coupling, runtime-semantic drift, workflow/data orchestration, hardware or infrastructure constraints, performance drift, and trace decay. Coding is non-exclusive: one case may contribute to several mechanisms. Mechanism counts are therefore not artifact-level failure rates or causal effect estimates.

## Provenance labels

- `AUTHOR-REPORTED`: taken from the original publication or artifact documentation.
- `OUR-OBSERVED`: obtained directly from retained executions or files produced during this study.
- `INFERENCE`: an interpretation supported by explicitly linked evidence.

Claim-level evidence links and support judgments are maintained in `evidence/CLAIM_REGISTRY_MASTER.csv` and the supplementary traceability material.

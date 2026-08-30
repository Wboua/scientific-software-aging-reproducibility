# Scientific Software Aging — Replication Package

This repository is the archived replication package for the study **What Breaks When Scientific Software Ages? An Empirical Study of Long-Term Reproducibility, Repairability, and Fidelity** by Walid Bouarifi, Mouad Bana, and Soufiane Khiri.

It contains the structured data, retained evidence, intervention records, analysis scripts, and generated results needed to audit and reproduce the study's evidence-based cross-case analysis. The article manuscript is maintained separately and is not part of the replication package.

## Study scope

The study is an evidence-aware multiple-case investigation of ten published scientific-software artifacts, identified neutrally as PS001–PS010. The purposive maximum-variation corpus spans heterogeneous ecosystems, workloads, preservation mechanisms, expected outputs, and aging pressures. It supports analytical comparison and diagnostic depth; it is not a random sample, and corpus percentages are not population prevalence estimates.

The **Layered Reproducibility Capability Model (LRCM)** evaluates six distinct capabilities:

- artifact availability (`A`);
- installability (`I`);
- buildability (`B`);
- executability (`E`);
- scientific-result or numerical fidelity (`N`); and
- performance fidelity (`P`).

External hardware or infrastructure eligibility (`H`), repair depth (`RL0`–`RL4`), initial outcome, recovery status, non-exclusive failure or drift mechanisms, and claim-level provenance are tracked separately. This prevents successful execution from being treated as proof of scientific fidelity and scientific correctness from being treated as proof of performance comparability.

The study required approximately 180 person-hours across artifact recovery, environment reconstruction, execution, intervention logging, evidence normalization, and cross-case analysis. This is a retrospective campaign-level characterization, not a uniformly instrumented per-case outcome.

## Main empirical profile

All ten retained artifacts satisfy `A=PASS` by construction of the closed corpus. Among dimension-eligible cases, the final post-reconstruction profile is:

- installability: 7/8 `PASS`, 1/8 `PARTIAL`;
- buildability: 6/6 `PASS`;
- executability: 4/7 `PASS`, 3/7 `PARTIAL`;
- scientific-result fidelity: 2/4 `PASS`, 2/4 `PARTIAL`; and
- performance fidelity: 0/2 `PASS`, 2/2 `PARTIAL`.

These counts use dimension-specific denominators. `N/A` and `UNKNOWN` remain visible and are not treated as failures or included in the relevant denominator. The matrix reports the strongest supported state after the documented reconstruction protocol; initial failures and bounded recovery are represented separately.

## Repository layout

```text
analysis/                Case annotations and analysis inputs
analysis/scripts/        Normalization, analysis, robustness, and figure scripts
data/                    Literature matrix and supporting study data
evidence/                Case metadata, claims, logs, outputs, interventions, and hashes
results/                 Normalized data, tables, and generated figures
scripts/                 Repository-validation and evidence-integrity utilities
supplementary/           Claim-to-evidence traceability material
```

The package does not redistribute complete upstream source repositories. Case identities, retained repository states, execution environments, reconstruction boundaries, and evidentiary limitations are documented in the case metadata and evidence records.

## Quick start

Python 3.12 is recommended.

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

python scripts/validate_repository.py
python scripts/verify_evidence_hashes.py
python analysis/scripts/run_analysis.py
python analysis/scripts/robustness_analysis.py
```

Generated analytical outputs are written to `results/normalized/`, `results/tables/`, and `results/figures/`.

## Docker reproduction

The included `Dockerfile` reproduces the normalized validation and cross-case analysis environment. It does not containerize the ten original artifacts, whose heterogeneous historical hardware, VM, CUDA, JVM, compiler, and package constraints are part of the phenomenon under study.

```bash
docker build -t scientific-software-aging-analysis .
docker run --rm scientific-software-aging-analysis
```

To write regenerated outputs into the checked-out repository:

```bash
docker run --rm -v "$PWD:/workspace" scientific-software-aging-analysis
```

## Evidence integrity and provenance

Each case includes a SHA-256 manifest for retained evidence under directories such as `raw/`, `outputs/`, `environment/`, and `interventions/`. Verify these manifests with:

```bash
python scripts/verify_evidence_hashes.py
```

The master claim registry is `evidence/CLAIM_REGISTRY_MASTER.csv`, and the supplementary traceability table links analytical claims to retained evidence. Provenance labels distinguish author-reported material, observations made during this study, and explicitly supported inference. Missing historical evidence is never reconstructed from memory or silently converted into failure.

## Citation and archive

Citation and deposit metadata are provided in `CITATION.cff` and `.zenodo.json`. Release `v1.1.0` is archived under Zenodo DOI [`10.5281/zenodo.22181135`](https://doi.org/10.5281/zenodo.22181135).

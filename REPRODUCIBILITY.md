# Reproduction workflow

This workflow reproduces validation, evidence-integrity checks, normalized cross-case results, robustness analyses, and data-driven figures. It does not rebuild the article manuscript and does not recreate the original heterogeneous execution environments of all ten third-party artifacts.

## 1. Create the analysis environment

Python 3.12 is recommended.

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 2. Validate repository structure

```bash
python scripts/validate_repository.py
```

## 3. Verify retained evidence

```bash
python scripts/verify_evidence_hashes.py
```

This verifies the case-level SHA-256 manifests. Evidence should be checked before analysis so that generated classifications remain tied to the retained records.

## 4. Regenerate the cross-case analysis

```bash
python analysis/scripts/run_analysis.py
python analysis/scripts/robustness_analysis.py
```

These commands rebuild the final LRCM matrix, dimension-specific denominators, repair and recovery summaries, non-exclusive mechanism counts, transition and classification-sensitivity analyses, case-specific comparative tables, and data-driven figures.

The final matrix represents the strongest supported state after reconstruction. Initial outcome, repair depth, external eligibility, and recovery status remain separate variables. `N/A` and `UNKNOWN` are excluded from the relevant dimension denominator and are never silently converted into failure.

## 5. Optional case-specific normalization

```bash
python analysis/scripts/normalize_ps003_jmh.py
python analysis/scripts/normalize_ps005_metrics.py
python analysis/scripts/expand_ps003_statistics.py
python analysis/scripts/build_ps008_presentation_table.py
```

These scripts consume retained case evidence at the paths encoded in the repository. They do not authorize new execution of an original artifact or replacement of missing historical observations.

## 6. Rebuild claim traceability

```bash
python analysis/scripts/build_claim_traceability_appendix.py
```

The resulting material links analytical claims to provenance categories and retained evidence. Author-reported values must remain distinct from study observations and inference.

## 7. Reproduce the normalized analysis with Docker

The Docker image is intentionally limited to the auditable analysis pipeline.

```bash
docker build -t scientific-software-aging-analysis .
docker run --rm scientific-software-aging-analysis
```

To persist regenerated outputs:

```bash
docker run --rm -v "$PWD:/workspace" scientific-software-aging-analysis
```

The default container command performs repository validation, evidence verification, primary cross-case analysis, and robustness analysis. Case-specific historical execution remains governed by the evidence and eligibility boundaries documented under `evidence/PS001`–`evidence/PS010`.

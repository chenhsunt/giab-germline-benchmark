# GIAB Germline Variant Calling Benchmark

Benchmarking a germline short variant calling pipeline against Genome in a
Bottle reference material, reported as an analytical validation study.

## Status
In progress. Validation plan defined; data acquisition next.

## Question
How does this pipeline perform against a known truth set, and where does
performance degrade?

## Approach
- Reference material: GIAB HG002, chromosome 20
- Benchmarking: hap.py (GA4GH standard)
- Metrics: precision, recall, F1, stratified by variant type and region difficulty
- Coverage titration to establish depth-dependent sensitivity

## Why chromosome 20
Standard practice for benchmarking exercises. Keeps data volume manageable
without weakening the analysis. GIAB provides high-confidence calls and
confident-region BEDs at chromosome level.

## Structure
- `docs/validation-plan.md` - intended use and acceptance criteria, defined before analysis
- `scripts/` - pipeline and analysis code
- `results/` - metrics and figures
- `notebooks/` - exploratory analysis

## Reproducing
See `environment.yml`. Raw data is not committed; sources and versions are
documented in the validation plan.
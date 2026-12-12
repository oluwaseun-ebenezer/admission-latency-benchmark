# Admission Latency Benchmark: In-Tree CEL and Out-of-Tree Kyverno

This repository holds the reproducible pipeline and evidence for a
small-scale benchmark comparing native In-Tree CEL `ValidatingAdmissionPolicy`
against Out-of-Tree Kyverno admission webhooks in Kubernetes, measured at the
`kube-apiserver` admission layer.

## Repository layout

- [infra/](infra/README.md): provisions and tears down the testbed.
- [policies/](policies/README.md): the identical policy implemented in both engines.
- [benchmarks/](benchmarks/README.md): drives request traffic against the testbed.
- [analysis/](analysis/README.md): turns raw evidence into statistics and figures.
- [data/raw/](data/raw/README.md): immutable evidence captured per run.
- [data/processed/](data/processed/README.md): cleaned and aggregated evidence ready for analysis.

## How the pieces fit together

1. [infra/](infra/README.md) provisions a Kubernetes testbed on a dedicated virtual machine.
2. [policies/](policies/README.md) defines the identical label validation rule in both engines, so the comparison is fair.
3. [benchmarks/](benchmarks/README.md) drives request traffic at the testbed and triggers both engines.
4. Each run's evidence is captured into [data/raw/](data/raw/README.md).
5. [analysis/](analysis/README.md) cleans that evidence into [data/processed/](data/processed/README.md) and computes the statistics and figures used to answer the research question.

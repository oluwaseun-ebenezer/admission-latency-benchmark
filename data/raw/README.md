# data/raw/

Part of the pipeline described in [README.md](../../README.md).

Immutable per-run dumps: one record per benchmark run (of the N=40) pairing
the k6 run window with the `kube-apiserver` admission-duration metric
snapshot diff, taken before and after the 60 second window, with the first
5 seconds discarded.

Never edit a file here after it is committed. Corrections happen downstream
in [data/processed/](../processed/README.md), with the transformation
scripted in [analysis/](../../analysis/README.md).

This evidence is produced by [benchmarks/](../../benchmarks/README.md)
running against [policies/](../../policies/README.md).

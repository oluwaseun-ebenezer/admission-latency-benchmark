# benchmarks/

Part of the pipeline described in [README.md](../README.md).

k6 scripts and run orchestration tooling.

k6's role is narrowed to pure dry-run traffic generation only
(`constant-arrival-rate` executor at 10 req/s and 100 req/s against
`/api/v1/namespaces/default/pods?dryRun=All`). k6's own latency and other
metrics are not analyzed. The dependent variable is sourced entirely from
`kube-apiserver`'s built-in admission-duration Prometheus histograms,
captured as described in [data/raw/](../data/raw/README.md).

Benchmarks are run against the policies defined in
[policies/](../policies/README.md), on the testbed provisioned by
[infra/](../infra/README.md).

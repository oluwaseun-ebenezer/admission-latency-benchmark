# policies/

Part of the pipeline described in [README.md](../README.md).

Identical baseline label validation policy (`environment: production`),
implemented twice for a head-to-head comparison:

- CEL `ValidatingAdmissionPolicy` and `ValidatingAdmissionPolicyBinding`
  (In-Tree engine).
- Kyverno `ClusterPolicy` (Out-of-Tree engine, installed via Helm).

Both must be verified for behavioural parity (same accept or reject outcome
on identical sample Pod manifests) before any benchmark run.

These policies run on the testbed provisioned by
[infra/](../infra/README.md) and are exercised by
[benchmarks/](../benchmarks/README.md).

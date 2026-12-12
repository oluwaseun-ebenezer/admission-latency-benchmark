# infra/

Part of the pipeline described in [README.md](../README.md).

Terraform definitions for the Azure testbed virtual machine, covering the
resource group, network security group, virtual machine, disk, and public
IP. It also contains the idempotent bash setup script, run via cloud-init,
that installs Docker, `kind`, `kubectl`, Helm, Kyverno (via Helm, pinned
version), k6, and Python 3.12 on the host.

No Ansible is used. A single host with a linear, one-time setup does not
warrant it.

Teardown: prefer `terraform destroy` to guarantee no billable resources are
left running. Deallocate (stop) the virtual machine between working
sessions rather than destroying the definition, unless the testbed is done
for good.

This testbed is provisioned so that [policies/](../policies/README.md) can
be installed and exercised by [benchmarks/](../benchmarks/README.md).

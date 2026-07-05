# Plan: Ansible validation in `make verify` (Phase 1)

## Context

The toolbox is predominantly Ansible (14 playbooks, 12 roles), but `make verify` only runs
shellcheck and yamlfmt. There is no syntax checking or linting for playbooks and roles, so
errors surface minutes into a live deployment instead of at commit time. This phase adds
`ansible-playbook --syntax-check` (blocking) and `ansible-lint` (baseline'd so the current
tree passes, gating new violations) to `make verify` and the pre-commit hook.

Rollout decision: baseline + gate. Existing findings are recorded in a skip list and burned
down later; new violations fail verification immediately.

## Changes

### New file: `hack/ansible-lint.sh`

Follows the containerized pattern of `hack/shellcheck.sh` and `hack/yamlfmt.sh`:

- `CONTAINER_ENGINE=${CONTAINER_ENGINE:-podman}`; container image
  `ghcr.io/ansible/community-ansible-dev-tools:latest` (bundles ansible-lint, ansible-core,
  and common collections).
- `OPENSHIFT_CI` env variable short-circuits to run natively (same convention as the other
  two hack scripts), so the same script works inside CI images.
- Volume-mounts `${PWD}` into the container and re-invokes itself.
- Runs two checks:
  1. `ansible-lint` against the repository, configured by `.ansible-lint`.
  2. `ansible-playbook --syntax-check` for every playbook, executed from
     `deploy/openshift-clusters/` so `ansible.cfg` and relative role paths resolve.

Playbooks to syntax-check:

- `deploy/openshift-clusters/*.yml` (setup, clean, redeploy, kcli-install, kcli-redfish,
  redfish, init-host, assisted-install)
- `helpers/*.yml` (apply-rpm-patch, build-and-patch-resource-agents, collect-tnf-logs,
  force-new-cluster)
- `helpers/etcd/playbooks/*.yml` (validate-access, collect-diagnostics)

Syntax-check requires the repo's collections (`deploy/openshift-clusters/collections/requirements.yml`).
Install them inside the container into a host-mounted cache directory
(`~/.cache/tnt-ansible-collections`, exposed via `ANSIBLE_COLLECTIONS_PATH`) so the
download is a one-time cost.

### New file: `.ansible-lint` (repo root)

- `profile: basic` to start.
- `exclude_paths`: `.claude/` (docs/skill content), `deploy/aws-hypervisor/templates/`
  (CloudFormation YAML, not Ansible).
- `skip_list`: populated during implementation with the exact rule IDs that fire on the
  current tree, under a header comment marking them as baseline debt to burn down.
  Result: the current tree passes; any new rule violation fails `make verify`.

### Makefile (root)

- New `ansible-lint` target invoking `hack/ansible-lint.sh`.
- Added to `verify` (the pre-commit hook `hack/pre-commit` already runs `make verify`, so
  no hook wiring change is needed; only its failure hint text is extended).

### Bug fix bundled with this phase: non-interactive input validation in `setup.yml`

In `deploy/openshift-clusters/setup.yml` the topology/method `assert` tasks only run in
interactive mode. `ansible-playbook setup.yml -e topology=typo -e interactive_mode=false`
skips validation and fails late with a confusing error deep in the role. Add asserts that
always run (`topology in supported_topologies`, `method in supported_methods`) so bad
input fails fast in `pre_tasks`.

### Docs

- Root `README.md` and `CLAUDE.md`: document the new `make ansible-lint` target alongside
  shellcheck/yamlfmt.

## Verification

- `make ansible-lint` and `make verify` pass on the clean tree (baseline works).
- Introduce a deliberate lint violation in a scratch playbook, confirm `make verify`
  fails, then remove it.
- Introduce a typo'd module name in a scratch playbook, confirm syntax-check catches it.
- Run `ansible-playbook setup.yml -e topology=bogus -e interactive_mode=false` against a
  dummy inventory and confirm it fails fast in `pre_tasks` before any SSH attempt.
- `hack/shellcheck.sh` passes on the new script.

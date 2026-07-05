# Plan: `make doctor` configuration preflight (Phase 3)

## Context

First-time configuration spans six files in four directories (`instance.env`,
`inventory.ini`, `config_<topology>.sh`, two copies of `pull-secret.json`, optional
`vars/kcli.yml`), and validation only happens deep inside the deploy playbooks, minutes
into a run. The `/setup` Claude Code command guides interactive setup, but there is no
non-interactive way to answer "is my setup complete and valid" before spending 30-60
minutes on a deployment. This phase adds `make doctor`: a standalone, read-only preflight
that validates all configuration and prints a concrete fix command for every failure.

## Changes

### New file: `deploy/openshift-clusters/scripts/doctor.sh`

Pure preflight: read-only, changes no state, safe to run at any time. Sources
`deploy/aws-hypervisor/scripts/common.sh` for helpers and env defaults.

Output format: one line per check, `[PASS]`/`[WARN]`/`[FAIL]`, with a concrete fix command
on failure (mirroring the fix-hint style of `hack/pre-commit`). Summary at the end; exits
non-zero if and only if any check FAILed.

Checks are ported from the two places validation logic already exists:
`.claude/commands/setup.md` (the `/setup` validation steps) and
`roles/dev-scripts/install-dev/tasks/config.yml` (the in-playbook preflight).

**Common checks (always run):**

- Required tools on PATH: `make`, `aws`, `jq`, `rsync`, `ansible-playbook`, `go`,
  `timeout` (WARN with the coreutils hint on macOS, per `deploy/README.md` prerequisites).
- SSH key: `SSH_PUBLIC_KEY` from `instance.env` if set, else `~/.ssh/id_ed25519.pub`,
  else any `~/.ssh/id_*.pub` (WARN with `ssh-keygen` hint).
- Ansible collections: `ansible-galaxy collection list` cross-checked against the six
  entries in `collections/requirements.yml` (name presence only, not versions).
- `inventory.ini`: exists, differs from `inventory.ini.sample`, contains `[metal_machine]`.

**AWS section (skipped with a note if `instance.env` is absent):**

- `instance.env` sources cleanly in a subshell; `REGION` and `AWS_PROFILE` are set.
- Credentials are live: `timeout 15 aws sts get-caller-identity` (WARN on timeout, FAIL on
  auth error).

**dev-scripts section:**

- Per topology (arbiter/fencing/sno): `config_<topology>.sh` exists in
  `roles/dev-scripts/install-dev/files/`. Missing is a WARN naming the copy-from-example
  command, since a user may only ever use one topology.
- `pull-secret.json` exists there and passes `jq .`.
- CI cross-check (same logic as `config.yml`): if a config file references
  `registry.ci.openshift.org`, the pull secret must contain that auth entry.
- CI token live check (same as `config.yml`): if `CI_TOKEN` is set and the release image
  is on the CI registry, curl the registry `/v2/` endpoint with the token, 10 s timeout;
  WARN on network failure, FAIL on 401.

**kcli section (skipped with a note if neither `vars/kcli.yml` nor the kcli pull secret
exists):**

- `roles/kcli/kcli-install/files/pull-secret.json` exists and is valid JSON.
- WARN if it differs (`cmp`) from the dev-scripts copy; they are meant to be the same
  secret per the `/setup` docs.

**Targeting:**

- `make doctor` runs common checks plus every auto-detected section.
- `make doctor <cluster-type>` (reusing the existing `MAKECMDGOALS` parsing pattern at the
  top of `deploy/Makefile`) validates strictly for that deployment: the named method's
  section becomes mandatory and its method-specific WARNs are promoted to FAILs
  (for example `make doctor fencing-kcli` requires the kcli pull secret;
  `make doctor arbiter-ipi` requires `config_arbiter.sh`).

### Makefile (`deploy/Makefile`)

- New `doctor` target and `help` entry.
- Extend the `deploy <cluster-type>` argument parsing to also accept `doctor <cluster-type>`.

### Integration touches

- `deploy-cluster.sh`: the existing "inventory.ini not found" / "no instance found" error
  messages gain a "run 'make doctor' to check your setup" hint.
- `status.sh` (Phase 2) already points at doctor when config files are missing.

### Docs

- `deploy/README.md`: document doctor at the top of the Configuration section.
- Root `README.md`: position doctor as the non-Claude complement to `/setup` in the
  "First-Time Setup Helper" section.
- `CLAUDE.md`: add to the command list.

## Verification

- `make doctor` on the pristine repo (nothing configured): common checks report, method
  sections skip with clear notes, exit code reflects FAILs only.
- Fabricate configs step by step (copy `instance.env.template`, create `inventory.ini`,
  add a valid and then an invalid `pull-secret.json`, add a config file referencing the CI
  registry without matching auth) and confirm each check transitions PASS/WARN/FAIL as
  designed.
- `make doctor fencing-ipi` vs `make doctor fencing-kcli`: confirm method targeting
  promotes the right WARNs to FAILs.
- `bash -n` and `hack/shellcheck.sh` pass on the new script.
- The AWS credential check and CI token check are exercised only in their failure/timeout
  paths in the implementation environment; flag in the PR that a run with real
  credentials is the remaining manual test.

# Plan: /prepare skill — installation preparation

## Context

The repo has first-run scaffolding (`/setup`), validation (`make doctor <type>`), and deployment
(`make deploy <type>`), but the middle step — turning "TNF agent cluster on latest 4.21 nightly
on ARM" into correctly written config files — is manual and relies on knowledge scattered across
READMEs and commented template blocks (aarch64 IPv6-IPI limitation, Metal3 arm64 overrides,
`AGENT_E2E_TEST_SCENARIO` prefixes, digest-pinned images for agent installs, CI registry auth).

Goal: a `/prepare` command that takes topology (SNO/TNA/TNF), method (ipi/agent), medium
(aws/external), and a version spec ("4.21 nightly", "latest 4.22 EC/RC", "4.20 GA", explicit
pullspec), resolves the release image, writes `config/config_<topology>.sh`, enforces the
constraint matrix, runs `make doctor <topology>-<method>`, validates access to the *specific*
image, and prints the deployment commands without running them. Usable non-interactively by
Claude agents preparing their own environments. Logic is delegated to helper scripts; the skill
file stays a thin orchestrator.

Decisions agreed with the maintainer:

- **Agent installs (all topologies) pin the release image by digest** (`ocp-release@sha256:...`);
  IPI uses tags.
- **v1 scope: dev-scripts only** (`*-ipi`, `*-agent`). No kcli, assisted, or baremetal-adopt.
- **IPv6/dual-stack: x86_64 only** (every topology); hard-block on aarch64. IPv4 default.
- **CI_TOKEN is always required** — every generated config gets an active `export CI_TOKEN="..."`;
  `OPENSHIFT_CI` stays commented out. No "no-token" mode.
- **IPv6/dual-stack + agent**: allow, emitting mapped scenario names (`TNF_IPV6`, `TNF_IPV4V6`, …)
  with a warning that the scenario must exist in dev-scripts' agent e2e list.

## File set

| Path | Status | Purpose |
|---|---|---|
| `helpers/resolve-release-image.sh` | new | version spec → concrete pullspec (+ digest, + access validation) |
| `helpers/prepare-config.sh` | new | write `config/config_<topology>.sh` from example, enforce constraint matrix |
| `.claude/commands/prepare.md` | new | the `/prepare` skill (thin orchestrator) |
| `.claude/commands/prepare/README.md` | new | human-facing usage doc (parity with `setup/README.md`) |
| `helpers/README.md` | edit | document both scripts (existing section style: description, flags, examples) |
| `CLAUDE.md` | edit | one-line mention under Common Commands/Utilities |

No changes to `deploy/Makefile`, `deploy/common.sh` (`CONFIG_SYNC_MANIFEST` already syncs
`config/config_{arbiter,fencing,sno}.sh`), `doctor.sh`, or the Ansible role.

## Key existing code to reuse / conform to

- Script skeleton and conventions: `helpers/build-metal3-arm64.sh` (`#!/usr/bin/bash`,
  `set -euo pipefail`, `COLOR_*`, `msg_err/warn/ok/info` to stderr, `valreq()`, while/case
  long-flag parsing, `usage()` heredoc).
- Release-controller API + digest precedent: `helpers/resource-agents-build/custom-payload.sh`
  (Accepted-phase filtering with jq/python3 fallback; `oc adm release info`; repo-sans-tag
  helper).
- Regexes the generated config must satisfy:
  `deploy/openshift-clusters/roles/dev-scripts/install-dev/tasks/config.yml` — extracts
  `^export CI_TOKEN="..."` and `^export AGENT_E2E_TEST_SCENARIO="..."`; hard-fails on scenario
  prefix ≠ topology (arbiter→TNA, fencing→TNF, sno→SNO); checks pull-secret auth for
  `registry.ci.openshift.org`; live-checks CI token.
- Skill format and delegation targets: `.claude/commands/setup.md` (credentials/first-run stay
  there; /prepare points at it for anything missing).
- Templates: `config/config_{arbiter,sno}_example.sh` (banner-separated IPI/Agent sections,
  active `OPENSHIFT_CI="true"`), `config/config_fencing_example.sh` (flat; active `CI_TOKEN`
  placeholder; commented aarch64 Metal3 block; `BMC_DRIVER=redfish`).

## 1. `helpers/resolve-release-image.sh`

```
resolve-release-image.sh (--version SPEC | --pullspec IMAGE) [options]
  --version SPEC        X.Y[-KIND] or X.Y.Z; KIND = nightly|ec|rc|prerelease|ga (default ga)
  --pullspec IMAGE      explicit passthrough (digest/validation still apply)
  --arch x86_64|aarch64 default x86_64 (explicit — hypervisor arch, never uname)
  --digest              output repo@sha256:... (used by /prepare when method=agent)
  --pull-secret PATH    default <repo>/config/pull-secret.json
  --validate-access     verify the specific resolved image is pullable with these creds
  --ci-token TOKEN      bearer auth for registry.ci.openshift.org (nightly fallback path)
  --quiet / -h|--help
```

**Stdout = exactly one line (final pullspec); all diagnostics to stderr.**
Exit codes: 0 ok, 2 usage/invalid spec, 3 resolution failed, 4 digest failed, 5 access denied.
All fetches through one `fetch_url()` wrapper (`curl -fsS --connect-timeout 30`).

Resolution logic:

- **nightly**: release-controller tags API, pick first `.phase=="Accepted"` `.pullSpec`:
  - x86_64: `https://amd64.ocp.releases.ci.openshift.org/api/v1/releasestream/<X.Y>.0-0.nightly/tags`
  - aarch64: `https://arm64.ocp.releases.ci.openshift.org/api/v1/releasestream/<X.Y>.0-0.nightly-arm64/tags`
- **ga/ec/rc/prerelease**: version discovery from `.../releasestream/4-stable/tags` filtered to
  `^X.Y.` (ga = no `-ec.`/`-rc.`; prerelease = union of ec+rc; max via `sort -V`); fallback to
  the quay tag API (`https://quay.io/api/v1/repository/openshift-release-dev/ocp-release/tag/`,
  paginate on `.has_additional`). Construct tag `<ver>-multi` (x86_64; fall back to `-x86_64`
  with a warn if `-multi` missing) or `<ver>-aarch64` (aarch64); verify existence via quay
  `?specificTag=`; emit `quay.io/openshift-release-dev/ocp-release:<tag>`.
- **Digest**: prefer `oc adm release info --registry-config <pull-secret> <pullspec> -o
  jsonpath={.digest}` (also proves access); fallback without `oc`: docker-v2 token dance with
  curl+jq (Basic auth from pull-secret `auths[<registry>]`, or `--ci-token` bearer for
  registry.ci), manifest HEAD → `Docker-Content-Digest` header (send manifest-list + OCI-index
  + v2 Accept headers).
- **--validate-access** without digest/oc: same token-dance HEAD; 401/403 → exit 5 with a fix
  hint pointing at /setup (pull secret) or the CI console (token refresh).
- aarch64 gate: never emit `-multi`; log that an explicit aarch64 payload is required.

## 2. `helpers/prepare-config.sh`

```
prepare-config.sh --topology arbiter|fencing|sno --method ipi|agent --release-image PULLSPEC \
                  --ci-token TOKEN [options]
  --ip-stack v4|v6|v4v6   default v4
  --arch x86_64|aarch64   default x86_64
  --metal3-tag YYYY-MM    aarch64 Metal3 override tag (default: current constant)
  --output PATH           default <repo>/config/config_<topology>.sh
  --force                 overwrite existing output (backs up to .bak, reports old release image)
  -h|--help
```

Topology synonyms accepted: `tna→arbiter`, `tnf→fencing`. Stdout = path written; exit codes:
0 ok, 2 usage, 3 constraint violation, 4 output exists w/o --force, 5 self-check failed.

Constraint matrix (hard blocks, exit 3, explicit messages):

- aarch64 + ip-stack ≠ v4 → blocked (IPv6 IPI unsupported on aarch64, see
  `deploy/aws-hypervisor/README.md`).
- aarch64 + `-multi` tag or payload without aarch64/arm64 → blocked (explicit aarch64 payload
  required; CI auto-discovery does not work on aarch64).
- `--ci-token` missing or still a placeholder → usage error (CI token always required).

Warnings (not blocks): agent + ip-stack ≠ v4 → warn that `<PREFIX>_IPV6` / `<PREFIX>_IPV4V6`
must exist in dev-scripts' agent e2e scenario list.

Transform (copy example → temp file → targeted sed/awk → self-check → install):

- Replace `^export OPENSHIFT_RELEASE_IMAGE=` (exactly one in each example).
- Replace `^export IP_STACK="..."`.
- Always write an active `export AGENT_E2E_TEST_SCENARIO="<TNA|TNF|SNO>_<IPV4|IPV6|IPV4V6>"`
  (replace the active line in arbiter/sno; uncomment+set the commented one in fencing) — prefix
  must match topology (the Ansible role hard-fails otherwise).
- CI vars: always an active `export CI_TOKEN="<token>"` (replace fencing's placeholder; insert
  for arbiter/sno) and **comment out any active `export OPENSHIFT_CI`** (arbiter/sno ship it
  active).
- aarch64: uncomment the Metal3 override block (fencing) or append the equivalent block
  (arbiter/sno), tag from `--metal3-tag`; keep the pointer comment to
  `helpers/build-metal3-arm64.sh`.

Self-check before install (drift armor): grep the role's exact `^export ...` patterns; assert no
`<PASTE` placeholder survives; `bash -n`; `( source tmpfile )` in a clean subshell.
On install, remind on stderr that make targets auto-sync via `sync-config`.

## 3. `.claude/commands/prepare.md`

Frontmatter: `description: Prepare a dev-scripts cluster config with a resolved OpenShift release image`.

- **Argument grammar**: `/prepare <topology> <method> <medium> <version...> [key=value...]` —
  topology `tna|arbiter`, `tnf|fencing`, `sno`; method `ipi|agent`; medium `aws|external`;
  version free text mapped to resolver spec ("4.21 nightly"→`4.21-nightly`, "latest 4.22
  EC/RC"→`4.22-prerelease`, "4.20"/"4.20 GA"→`4.20`, contains `/` or `@sha256:`→`--pullspec`).
  Optional `ip-stack=`, `arch=`, `force=true`.
- **Non-interactive contract**: if all positional args are present, never prompt open-endedly.
  Missing prerequisites → one consolidated failure block listing each item with its fix
  (`run /setup dev-scripts`, CI Token section, `/setup external` for inventory), then stop.
  Interactive prompting only for humans invoking with missing args.
- **CI token sourcing**: reuse the token from an existing `config/config_<topology>.sh` (any
  topology) when present and non-placeholder; otherwise ask the human / fail the agent path with
  the /setup pointer. Never echo the token back into chat.
- **Arch determination**: `arch=` wins; medium=aws reads `INSTANCE_TYPE` from
  `config/instance.env` (Graviton families → aarch64); external defaults x86_64 with a note.
- **Constraint matrix table** duplicated as prose so Claude can explain failures; enforcement
  lives in the scripts.
- **Execution steps** (each one Bash call, branch on exit codes):
  1. `helpers/resolve-release-image.sh --version <spec> --arch <arch> [--digest] --pull-secret
     config/pull-secret.json --validate-access [--ci-token …]` → capture pullspec.
  2. `helpers/prepare-config.sh --topology <t> --method <m> --release-image <pullspec>
     --ip-stack <s> --arch <a> --ci-token <tok> [--force]`. Exit 4 + human present → ask once;
     agent callers must pass `force=true` explicitly.
  3. `cd deploy && make doctor <topology>-<method>` — final gate; relay FAIL lines verbatim.
- **Final output — print, never run**:
  - aws: `cd deploy && make deploy <topology>-<method>` (+ note: instance already up per
    `make status` → `make <topology>-<method>` reuses it).
  - external: `ansible-playbook deploy/openshift-clusters/setup.yml -e "topology=<t>"
    -e "interactive_mode=false" [-e "method=agent"] -i deploy/openshift-clusters/inventory.ini`,
    preceded by the first-time `init-host.yml` note.
- **Scope note**: dev-scripts only; kcli/assisted/baremetal-adopt out of scope.

## 4. Docs

- `.claude/commands/prepare/README.md`: usage examples, "what it does" step list, "what it does
  NOT do (deploy)", pointer to the helper scripts for scripted use.
- `helpers/README.md`: "Release Image Resolver" and "Config Preparer" sections + top-list
  bullets.
- `CLAUDE.md`: one line under utilities.

## Implementation order

1. `helpers/resolve-release-image.sh` (skeleton from build-metal3-arm64.sh; spec parsing;
   nightly path; stable/prerelease path; digest + validation; exit-code table in usage()).
2. `helpers/prepare-config.sh` (args + matrix; per-example transforms; self-check; install).
3. Offline test matrix for prepare-config.sh (fix transforms against real example drift).
4. `.claude/commands/prepare.md` + `prepare/README.md`.
5. `helpers/README.md`, `CLAUDE.md`.
6. `make verify`.

## Verification

Offline (CI-safe, no network):

- `make verify` — `hack/shellcheck.sh` globs all `*.sh`, so both new scripts are covered
  automatically; plus `bash -n` on both.
- prepare-config matrix into temp outputs: {arbiter,fencing,sno} × {ipi,agent} ×
  {x86_64,aarch64} × {v4,v6,v4v6}; assert per output: role regexes match (incl. scenario
  prefix), no `<PASTE` placeholder, `( source out )` succeeds, aarch64 outputs have uncommented
  IRONIC_IMAGE/VBMC_IMAGE/SUSHY_TOOLS_IMAGE, `OPENSHIFT_CI` not active, `CI_TOKEN` active.
- Constraint blocks: aarch64+v6 → exit 3; missing --ci-token → exit 2; existing output without
  --force → exit 4. `--help` on both; resolver rejects garbage specs (exit 2).

Online (requires access to quay.io and the release controllers — run on a developer machine):

- `--version 4.21-nightly` → `registry.ci.openshift.org/ocp/release:4.21.0-0.nightly-…`;
  `--arch aarch64` → `ocp-arm64/release-arm64` pullspec.
- `--version 4.20` → `quay.io/...:4.20.<z>-multi`; aarch64 → `-aarch64` tag;
  `4.22-prerelease` → latest ec/rc.
- `--digest` with and without `oc` on PATH → single-line `ocp-release@sha256:…`.
- `--validate-access` with a good pull secret → 0; a secret lacking registry.ci auth against a
  nightly → exit 5 + actionable hint.
- End-to-end: `/prepare tnf agent aws 4.21 nightly` → config written, doctor runs, command block
  printed, nothing deployed; with pull-secret removed → consolidated failure list, no prompt
  loop.

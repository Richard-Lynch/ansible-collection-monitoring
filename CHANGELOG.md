<!--
Copyright: (c) 2026, Richard Lynch
SPDX-License-Identifier: GPL-3.0-or-later
-->

# Changelog

All notable changes to this collection are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the collection
uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- `service_alloy`: the config directory's mode is now set to `0755` and the config files' to `0644`; before, they kept whatever the umask or an earlier run gave them. A host whose config files have another mode reports a change and restarts Alloy once on the first converge; others are unchanged.
- `service_node_exporter`: the downloaded archive in `/tmp` is written with mode `0644`. Nothing restarts because of it.
- `config_log_backfill`: error messages spell "unparsable" without the extra "e". The script runs only during a play, so nothing restarts.
- `textfile_exporters`: `wan-egress-ip-metrics.sh` checks the address in the shell instead of through `grep -q`, which could fail by chance under `pipefail`. An answer of several lines is now rejected even if one of them is an address.

## [1.5.0] — 2026-12-19

### Fixed

- `config_logs`: a converge that changes nothing now reports `changed=0`. Removing the validation's scratch copy counts as a change only when a copy was already there before the run, so plays using the role can be re-run to `changed=0`.
- `config_logs`: `--check` no longer fails on a host whose baseline or drop-in would change. The post-restart read-back is skipped under `--check` (nothing was restarted), and so is the validation, which under `--check` reported "accepted" without running `alloy fmt`. A real apply runs both, as before.
- `service_alloy` (binary install): the installed-version probe and the final version read-back are pure reads and now run under `--check`, so a dry run of an image-based host succeeds. When an install would happen, `--check` reports it as a change instead of failing on the staging steps.
- `service_loki`: the ruler tenant-directory read and the ruler probe run under `--check`, so `--check` on an unchanged host exits 0. Under `--check` on a host whose Loki volume does not exist yet, the read and its gate are skipped rather than creating the volume.
- `service_loki`: Loki restarts only when its parsed config changes (`tasks/config_changed.yml`). A byte-only difference, such as a reworded comment, no longer restarts it; a changed value (compared as canonical JSON, so `1` -> `true` counts), a first install or a deployed config that does not parse still does. A compose-file change is still applied by the deploy.
- `service_alert_manager`: the subject and the notification type of a group that mixes firing and resolved alerts are taken from the first FIRING alert, not from the first alert, which can be a resolved one. A group of several alerts says `(N firing, M resolved)` instead of `(+ more: N alerts)`.

### Added

- `service_alert_manager`: route options are validated before anything is rendered (`tasks/validate.yml`). `alertmanager_discard_routes`, `alertmanager_severity_routes` and each entry's `discard_routes` must be lists of mappings with `matchers` (and a `reason` for a discard route), and a `group_by` must be a non-empty list of label names; every `matchers` must be a non-empty list of matcher strings. `discard_routes: null` used to fail with an opaque template error, and `group_by: alertname` rendered a config Alertmanager refuses.
- `service_alert_manager`: a pre-flight renders the subject and type of a mixed firing/resolved group (`files/preflight/mixed-group.json`) with the target image and fails the play unless they name the firing alert.
- Molecule: `config_logs` `default` scenario gains idempotence, side-effect and check steps (second converge `changed=0`, `--check` on a changed baseline exits 0, validation through a stub formatter; the read-back skip under `--check` is proven on a host, since it needs systemd and a running agent); `service_loki` cases for the restart decision; `service_alert_manager` cases for each malformed route option and a golden file of the default `alertmanager.yml` render.

## [1.4.0] — 2026-12-19

### Security

- `service_alloy`: log lines are redacted before they ship. `targets.alloy` declares a `loki.process "redact_default"` and `"redact_docker"` in front of the two Loki writers, each rewriting the value of an `apikey=`, `api_key=` or `api-key=` parameter to `REDACTED`, every match in the line: any case, `=` or `%3D`, optional spaces round it, and an optional opening quote (logfmt `apikey="v"`). A URL logged with its API key in the query string otherwise stores the key in Loki. Only sources that forward through these components are redacted: a drop-in rendered by an earlier version keeps forwarding to the writer until the play that owns it runs again, so converge every play that installs a drop-in (the baseline and each owner).

### Changed

- `config_logs`: the baseline sources forward to `loki.process.redact_default` / `redact_docker` instead of the `loki.write` sinks, and `config_logs_forward_to` defaults to `loki.process.redact_default.receiver`. Converge `service_alloy` 1.4.0 on a host before (or in the same play as) `config_logs` 1.4.0.
- `config_logs`: both entrypoints refuse to install a drop-in that forwards to a `loki.process` no `*.alloy` file in `config_logs_dir` declares, since that fails the whole agent's config load and `alloy fmt` cannot see it. Under `--check` they warn instead.
- `config_logs`: `config_logs_forward_to` must be one `loki.process.<id>.receiver` or `loki.write.<id>.receiver`; and both entrypoints warn, naming the files, when another drop-in in `config_logs_dir` still forwards straight to a `loki.write`.
- Rolling back: put `config_logs` back to an earlier version (or remove its 1.4.0 drop-ins) before `service_alloy`. An older `targets.alloy` declares no `redact_*`, and a drop-in that forwards to one fails the whole agent's config load.

## [1.3.0] — 2026-12-19

### Added

- `service_alert_manager`: an `alertmanager_severity_routes` entry may set `group_by`, which replaces the top-level grouping for that route only, so one cause across many services can be one notification. It may also set `discard_routes` (each `matchers` + `reason`): children grouped and timed by that route that go to the `discard` receiver, so a synthetic alert can prove the route's grouping without a notification. The `discard` receiver now also renders when only such a child uses it. A configuration without either key renders the same file as before.

## [1.2.0] — 2026-12-09

### Added

- `service_alert_manager` option `alertmanager_severity_routes` (default `[]`): child routes to the `apprise` receiver, each with `matchers` and optional `group_wait`, `group_interval` and `repeat_interval`, placed after the discard routes. A timing an entry leaves out is inherited from the top-level route. For a per-severity repeat policy, such as a warning re-sent once a day while every other alert keeps the top-level repeat. The default renders the same file as before.

## [1.1.2] — 2026-12-05

### Fixed

- `config_log_alerts`: a `--check` run failed on a host whose rules matched. The LogQL validation queries, the ruler's rule list and the reads of the rule file in the container were skipped under `--check`; they now run, since each one only reads.
- `config_log_alerts`: `--check` now reports a rule file it would copy as `changed`. The copy is a `docker cp` command, so `--check` skips it and nothing else reported the change. In that case the writability and ruler gates defer to a real run. A real run, and a `--check` run with nothing to copy, assert both gates as before.

### Changed

- `config_log_alerts`: the pending-copy decision and the writability gate moved to internal tasks files (`_install_pending.yml`, `_writable_gate.yml`). The molecule scenario runs them in a nested `ansible-playbook --check`, with cases that must fail and near-misses that must pass.

## [1.1.1] — 2026-11-07

### Fixed

- **`alertmanager_silence` and `alertmanager_silence_info` run on a target.** 1.1.0 imported
  `require_common` from `richard_lynch.common`'s module_utils PACKAGE; AnsiballZ ships module_utils
  FILES and stubs the package `__init__.py`, so both modules passed every unit test and failed on the
  first live run (`Could not find imported module support code` / `has no attribute
  'require_common'`). They import `module_utils.version` (common >= 1.1.1, now the declared
  dependency). A unit test fails any module_utils import that does not name a file.

## [1.1.0] — 2026-11-07

### Added

- **`alertmanager_silence`** — one Alertmanager silence as desired state, found by its identity
  (comment + normalized matcher set), never by its server-generated id. Honest `changed`,
  `--check` and `--diff`; a refresh is ONE write (a POST carrying the existing id, which
  Alertmanager handles as expire-and-replace); `state: absent` expires the silence and every
  duplicate; a read-back that does not show the desired state is a failure, never a pass. Built on
  `richard_lynch.common` (`DesiredState`, `FetchUrlTransport`, `http_argument_spec`), so the
  connection options and the redaction are the shared ones. Replaces the `uri` loops that expired
  and re-created silences on every run.
- **`alertmanager_silence_info`** — list silences, filtered by state and comment substring,
  normalized the same way.
- `plugins/module_utils/alertmanager/client.py`: the pure-Python client and `SilenceResource`
  (no Ansible imports; a script or a test drives it through `UrllibTransport`), and
  `docs/resources/alertmanager_silence.md`, the resource model a provider in another language would
  implement from.
- Unit tests against a fake Alertmanager that enforces the v2 silences API (server-generated ids,
  id-carrying POST = replace, state from the clock, DELETE = expire, Alertmanager's own 400s), with
  the five defects of the `uri` approach pinned as cases, and a token-never-in-output case.

## [1.0.5] — 2026-11-07

### Fixed

- `service_homepage` retries its post-deploy HTTP check: a container that has just been restarted resets its first connections, so a single attempt can fail the first converge of a healthy deploy. The check makes up to `homepage_health_retries` + 1 attempts (new option, default 12), `homepage_health_delay` seconds apart (new option, default 5), and an assert after the loop fails the run if the endpoint never answers 200.

## [1.0.4] — 2026-11-06

### Changed

- The CI, release and disclose callers use ansible-devkit `v0.4.1`.

### Fixed

- `service_grafana` no longer prints the admin and database passwords under `--diff`: the include of `richard_lynch.common.deployment_config` that renders `grafana.env` passes `apply: {no_log: true, diff: false}`, which reaches the included template task.
- `service_homepage` renders the caller's dashboard config the same way, so widget API keys are not printed under `--diff`. Its config validation reduces each service card to its name and href before the gates read it, so a card's widget block (and its key) no longer leaves the no_log fact it was rendered into.
- `service_alert_manager` writes the mTLS client certificate and key with `no_log` and `diff: false`, renders `alertmanager.yml` (which carries the heartbeat push URL and its token) with `apply: {no_log: true, diff: false}`, and its HTTPS check on the heartbeat URL reports only the URL's scheme. `alertmanager_heartbeat_url` and `alertmanager_heartbeat_mtls_key` are `no_log` in the argument spec.

## [1.0.3] — 2026-11-04

### Changed

- The CI, release and disclose callers use ansible-devkit `v0.3.2`, whose CI selects molecule scenarios with `ci/affected-scenarios.sh` (shipped in the repository, not in the built collection; the sanity ignores cover its two intended shellcheck notes).

### Fixed

- `config_alerts` runs to the end under `--check`. The promtool validation read the staged candidate's path from the staging task's result, which a check-mode run does not produce, so every dry run of a play that registers rules failed at the copy into the container. The validation now runs under `--check` too (it stages, checks and removes scratch files only); when the container does not exist yet, the run reports that the rules were not validated instead of failing. The reload and the loaded-rules read-back are skipped, since nothing was installed. The molecule scenario runs the role under a real `--check` with validation and reload on.

## [1.0.2] — 2026-11-03

### Fixed

- Argument spec descriptions no longer contain template delimiters that break
  `validate_argument_spec`. `service_alert_manager`'s spec carried a literal unbalanced double
  brace in one option's description, so every play using the role failed validation before its
  first task ("Syntax error in template"); `config_alerts` and `config_log_alerts` carried
  balanced ones in their entrypoint descriptions. All three now describe the delimiters in words.

### Changed

- The CI, release and disclose callers use ansible-devkit `v0.2.2`.

## [1.0.1] — 2026-11-03

The first release published to Galaxy; 1.0.0 exists only as the git tag `v1.0.0`.

### Added

- `service_node_exporter` has a README, which Galaxy's importer requires of every role.
- `meta/main.yml` with `galaxy_info` (author, description, license, minimum Ansible version) for
  every role that lacked one, so each role carries a description on Galaxy.

## [1.0.0] — 2026-11-03

### Added

- Service roles, each a Docker Compose project deployed with `richard_lynch.common.deployment_config`: `service_prometheus`, `service_alert_manager`, `service_loki`, `service_grafana`, `service_alloy`, `service_node_exporter`, `service_uptime_kuma`, `service_apprise` and `service_homepage`.
- Cross-cutting roles that any play calls for its own host or service: `config_metrics` (scrape targets), `config_logs` (Alloy log shipping), `config_alerts` (Prometheus rules, promtool-checked and read back from the ruler), `config_log_alerts` (Loki ruler rules), `config_log_backfill`, `textfile_exporters` and `apprise_notify_config`.
- Every installation-specific value is an option the caller sets: hosts, addresses, URLs, dashboard cards and credentials.

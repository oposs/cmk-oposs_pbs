# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### New

### Changed

### Fixed

## 1.4.2 - 2026-12-10

### Changed

- Every release now reaches the plugin's page oposs-pbs on the Checkmk Exchange (exchange.checkmk.com) on its own; until now it was uploaded by hand and could lag behind GitHub. Checkmk reviews each upload before the Exchange shows it.

## 1.4.1 - 2026-11-12
### Fixed
- The usage perfometer of `PBS Datastore` no longer has the same name as the
  metric `oposs_pbs_datastore_used_pct`, which collides on Checkmk 3.0. The
  metric keeps its name and its graph history.
- `agent_oposs_pbs --test-file` now filters the stored API answers like a
  real PBS does, by task type, start time, limit and backup group. Before, a
  job showed the last run of another task type, and every backup group showed
  the size and guest name of the newest snapshot in the datastore.

## 1.4.0 - 2026-11-09
### New
- The package carries the release version in its check plugin (`__version__`).
- The special agent from the MKP carries the release version in
  `agent_oposs_pbs`.

### Fixed
- **A failed verification no longer shows OK while the next run is going.**
  While a job ran, `PBS Verify Job`, `PBS Sync Job` and `PBS Prune Job`
  showed only `verification running` (or `sync running`, `prune running`),
  which hid a failed last run and the age levels. They now show the running
  job next to the result of the last finished run, e.g. `verification
  running, Last verification failed at …: bad chunks` as CRIT, as
  `PBS Datastore` already does for garbage collection.
- The `PBS Backups` service now shows its two metrics with a title and a
  count unit, as "Backup groups monitored" and "Backup groups unhealthy",
  and draws them in the graph "Backup groups health". Before, Checkmk listed
  them only under their raw names `oposs_pbs_backups_total` and
  `oposs_pbs_backups_unhealthy`.

## 1.3.2 - 2026-10-05
### Fixed
- **Push sync jobs now get a `PBS Sync Job` service.** PBS 3.3 and later
  list only pull jobs unless asked for both, so push jobs were never
  discovered; older PBS versions are still read the old way. The API token
  needs the `RemoteAudit` role on `/remote` to see any sync job. (#2)
- **The `oposs_pbs/datastore` host label no longer flips between two values
  for a guest backed up to more than one datastore**, which raised a
  `Check_MK Discovery` WARN on every flip. The label now lists all such
  datastores, sorted and comma-separated (for example
  `oposs_pbs/datastore:extern,extern2`); label conditions that match one
  datastore name need adjusting for these hosts. (#3)

## 1.3.1 - 2026-10-04
### Fixed
- **A group backed up daily no longer reports `cadence ~7 days` behind a
  `keep-daily 1` / `keep-weekly 7` prune policy, which made the stale alarm
  come a week late.** The cadence now comes from the backups the agent saw
  land, not from the snapshots that prune kept. This also stops the stale
  alarm that turned on and off for groups whose few remaining snapshots were
  taken within hours of each other.
- **A backup group that is backed up two or three times in quick succession
  once a day no longer turns stale every afternoon.** With runs at 00:00 and
  02:15 the `PBS Backups` summary showed e.g. `STALE 17 hours 56 minutes
  (cadence ~2 hours 15 minutes)` although every night's backup had
  succeeded; the cadence now follows the long gap (here about 21 hours 45
  minutes), and a single long outage still does not become the cadence.

## 1.3.0 - 2026-09-12
### New
- **The state reported when no garbage collection run is known is now
  configurable** (`PBS datastore` rule, "State when no garbage collection run
  is known"). A freshly created datastore legitimately has no GC run yet, and
  a permanent UNKNOWN for it was not useful. Default stays UNKNOWN.

### Changed
- **Job and garbage collection findings are now remembered between agent
  runs** and topped up incrementally. Each worker type is queried on its own
  (`typefilter`), so its reach no longer depends on how busy the server is,
  and once a type's whole history has been read the next run fetches only what
  started since. On a live PBS with 13732 tasks this cut a warm run from 21 s
  to 0.6 s. The incremental query deliberately reaches back to the start of any
  run still in flight: PBS filters `since` on a task's *start* time, so a
  multi-hour garbage collection would otherwise never be seen finishing.
- The "Task list fetch limit" is now a per-worker-type limit, and its default
  rose from 1000 to 3000. It bounds how far the first run can see; later runs
  are incremental, but only once a type's whole history has been read in one
  go. On the two production servers this was measured against, the busiest
  type held 1138 and 1308 tasks, so 3000 covers them with room to grow.

### Fixed
- **A datastore no longer reports "GC not run yet" for a garbage collection
  that runs fine.** Every job and GC state was derived from one global task
  list truncated at the task limit. That window reaches back only as far as
  overall task volume allows, so on a busy server the last GC run fell out of
  it and the check turned "I did not find one" into "it never ran". The check
  now says which of the two it means, and only claims "GC never run" when the
  agent actually reached the end of the task history.
- **A running garbage collection no longer hides the state of the last
  completed one.** "GC running" was reported *instead* of the last run, so a
  datastore whose GC had not succeeded for months looked healthy for as long as
  one kept running -- including the case where GC aborts and is retried nightly.
  The last completed run is now always evaluated, and the running one is
  reported alongside it with how long it has been going.
- **The garbage collection age is now measured from the last *successful*
  run, not from the last attempt.** The age -- and with it the configured
  "Maximum age since last garbage collection" levels and the
  `oposs_pbs_gc_age` metric -- was only evaluated when the newest run had
  ended `OK`. A datastore whose GC aborts and is retried nightly therefore
  kept those levels permanently inactive, precisely the case they exist for:
  on a production server this hid the fact that nothing had been collected for
  168 days behind a recent, failed attempt. The failed attempt and the age of
  the last success are now reported as the two separate facts they are.

## 1.2.1 - 2026-09-02
### Changed
- Licence is now GNU General Public License v2, aligning this plugin
  with the rest of the OPOSS Checkmk plugin set. The repository
  previously carried no LICENSE file at all.

### Fixed
- **A backup group no longer loses its guest name while a snapshot is still
  being written.** A running backup — or, more commonly, a sync job pulling a
  namespace from another PBS — is listed by `/snapshots` before its manifest
  exists: no size, no comment, no verification. The agent took that entry as
  the group's newest snapshot, so the guest name went empty and the group fell
  back to a piggyback host named after its bare VMID (`105` instead of
  `abacus`). The real host then received no data for as long as the write ran,
  which on a multi-hour sync is far longer than `piggyback_max_cachefile_age`
  — its `PBS Backup ...` service went stale and vanished, and reappeared once
  the sync finished. Unfinished snapshots are now skipped when determining a
  group's guest name, size and verification state, and a guest name already
  known is never overwritten with an empty one.
- **The reported backup cadence is no longer stretched by pruned history.** The
  median gap was taken over every retained snapshot, but prune thins the old
  end of a retention into weeklies and monthlies. A daily backup could
  therefore report a cadence of 2.5 days, which delayed the stale-backup alarm
  from 2 days to 5. The cadence is now measured over the seven most recent
  gaps, so it reflects how often the backup currently runs.
- **A group whose facts could not be read is no longer cached as fresh.** When
  a refresh found no finished snapshot there was nothing to learn, but the
  empty result was stored with the current `last_backup`, so the cache gate
  considered it up to date. The group then sat on its bare VMID until the next
  backup or verify job — hours, or a whole day. Such a refresh now leaves the
  entry dirty and the next run retries it.
- **Learned state moved from `tmp/` to `var/`.** `$OMD_ROOT/tmp` is a tmpfs
  that `omd restart` empties, and the cache holds learned guest names and
  cadence history rather than scratch. Losing it put every backup group on its
  bare VMID until the refresh budget had worked through the backlog. Measured
  against a 38-group PBS, a cold start took five runs to clear.
- **The refresh budget is now a real deadline, and defaults below Checkmk's
  check timeout.** A `/snapshots` call started just under the budget could
  outlive it by a whole HTTP timeout; a run that overruns `cmc_check_timeout`
  (60 s by default) is killed and prints nothing at all, so every guest of that
  PBS loses its record for that run. Each call is now capped at the remaining
  budget, a refresh that cannot finish is not started, and `--refresh-budget`
  defaults to 45 s instead of 120 s.
- **One failed reading no longer discards unrelated data.** A failure of
  `/version` marked the whole server unreachable; a failure of `/status`,
  `/namespace`, or a single namespace's `/groups` dropped every backup group of
  that datastore. Each call is now contained: the version is optional, a lost
  namespace index falls back to the root namespace, a failing namespace is
  skipped on its own, and `/status` failure costs only the datastore's capacity
  and GC fields.

## 1.2.0 - 2026-08-10
### Changed
- **Sync, verify and prune jobs now have separate check-parameter rulesets.**
  The three job kinds run on very different schedules and carry very different
  urgency, so each now has its own "Maximum age since last successful run"
  levels. The former `PBS job (sync/verify/prune)` ruleset keeps its internal
  name (`oposs_pbs_job`) and is now titled `PBS sync job`; two new rulesets
  `PBS verify job` (`oposs_pbs_verify_job`) and `PBS prune job`
  (`oposs_pbs_prune_job`) were added. Existing rules therefore keep applying —
  but only to sync jobs. If you relied on one rule covering verify or prune
  ages as well, re-create it under the matching new ruleset. Defaults are
  unchanged (no age levels).

## 1.1.0 - 2026-08-06
### New
- **Ignore backup groups by regex.** The special agent rule gained
  `Ignore these backup groups (regex)`. Matching groups are excluded from all
  backup monitoring — no piggyback service, no roll-up entry, no
  missing-guest-name complaint — so backups of decommissioned machines can be
  retained without alerting. The pattern is searched in
  `<datastore>/<namespace>/<type>/<id>` (e.g. `store1//vm/105`). Ignored groups
  are skipped before any snapshot enumeration, so ignoring also saves API calls.
  The `PBS Server` service reports the number of ignored groups.

### Changed
- **A PBS server that backs up its own VM now reports that backup on itself.**
  Previously the agent emitted a piggyback block addressed to the host that
  produced the output. When the backup's resolved piggyback host name equals
  the Checkmk host name (case-insensitive, exact), the `PBS Backup` service now
  appears directly on the PBS host, and the PBS host acquires the
  `oposs_pbs/backup` and `oposs_pbs/datastore` host labels. If this applies to
  you, re-run service discovery on both the PBS host and the affected
  piggyback host. Setups where the names differ are unaffected.

## 1.0.0 - 2026-07-21
### Changed
- **BREAKING: `PBS Backup` services are now per backup group.** The service
  item is now fully qualified as `<datastore>[/<namespace>] <type>/<id>`
  (e.g. `store1 host/data`, `store1/prod vm/101`) instead of just the
  datastore. A host that backs up several groups into one datastore now gets
  one service per group, and services for datastores a host never writes to
  no longer appear. The observed backup cadence is now shown directly in the
  service summary (e.g. `cadence ~1 day`, or `cadence ~1 day (assumed)` when
  derived from a fallback). **After upgrade:** run a service rediscovery on the
  affected piggyback hosts, remove the vanished old items, and re-point any
  per-item `PBS backup freshness (piggyback)` rules to the new item names.

## 0.4.0 - 2026-07-14
### New
- **PBS Backups roll-up service.** A single `PBS Backups` service on the PBS host
  summarizes the health of *every* backup group (vm/ct/host). It goes WARN/CRIT
  if any backup is stale (missed cadence) or its newest snapshot failed
  verification, and lists exactly which ones in the service details (guest host,
  datastore/namespace, backup, reason) so you can see what went bad without
  visiting each piggyback host. Metrics `oposs_pbs_backups_total` and
  `oposs_pbs_backups_unhealthy` are emitted. Thresholds are configurable via the
  new *PBS backups roll-up* check ruleset (same knobs as the per-guest backup
  check). Additive: the per-guest `PBS Backup` services are unchanged.

## 0.3.0 - 2026-07-14
### New
- **Guest-name piggyback mapping.** The PBS Backup piggyback host now defaults to
  the PVE guest name (read from each backup's snapshot comment) instead of the
  numeric VMID. This is the same host name the built-in Checkmk Proxmox VE agent
  piggybacks under (`vm["name"]`), so the PBS Backup service attaches to the
  *same* Checkmk host as the VM's Proxmox VE data, honouring any piggyback
  hostname-translation rule identically. A new `{guest}` placeholder is available
  for custom templates and is the new default; it falls back to the backup-id
  when a backup has no guest name (e.g. `host/` backups, whose id already is the
  hostname).
- The **PBS Server** service now reports vm/ct backups that have no guest name
  (and therefore land on their VMID) with a configurable state (new *PBS server*
  check ruleset, default WARN), so the gap can be fixed at the PVE backup
  `notes-template` (set it to `{{guestname}}`).
- PBS Backup piggyback hosts now get discovered host labels `oposs_pbs/backup:yes`
  and `oposs_pbs/datastore:<datastore>` for filtering and alerting on "has a PBS
  backup".

### Changed
- The default piggyback host template changed from `{id}` to `{guest}` (see
  above). **Migration:** existing piggyback services under numeric VMIDs go stale
  after the upgrade and can be deleted; the same backup data reappears under the
  guest hostname. An existing state cache refreshes each group once (bounded by
  the refresh budget) to learn the guest name.

## 0.2.2 - 2026-07-13
### Fixed
- The agent no longer probes the PBS `/nodes` index. That endpoint requires more
  than the `Audit` privilege a least-privilege monitoring token holds, so every
  run logged a `403 ... permission check failed` on the PBS host. The local node
  is always reachable via the `localhost` alias (`/nodes/localhost/tasks` etc.),
  which we now use directly — collection was already unaffected (it fell back to
  `localhost`), but the recurring server-side 403 log entry is now gone.

## 0.2.1 - 2026-07-12
### Fixed
- The API-token secret is now resolved correctly when passed from the GUI via the
  Checkmk password store. `replace_passwords()` does not rewrite the inline
  `<id>:<file>` reference produced for a bare `Secret`, so the agent was sending
  the raw reference as the secret and every request failed with `401
  Unauthorized`; the reference is now resolved explicitly via
  `password_store.lookup()`.

## 0.2.0 - 2026-07-10
### Changed
- The special agent now **degrades gracefully** instead of aborting: a slow or
  failing datastore, task-list, job-config, or per-group `/snapshots` call is
  logged to stderr and skipped, and the remaining sections are still emitted.
  A group whose snapshot refresh fails reuses its last cached value (or a neutral
  placeholder) rather than crashing the whole run.
- Expensive `/snapshots` refreshes are now bounded by a per-run **refresh budget**
  (`--refresh-budget`, default 120 s). Once exceeded, remaining groups report their
  cached values and are refreshed on a later run, so a large datastore on slow
  (e.g. USB) storage warms up gradually without exceeding the datasource timeout.
- The state cache is now **persisted incrementally** (throttled during collection,
  after each datastore, and on `SIGTERM`/`SIGINT`), so a run killed mid-collect
  keeps its forward progress instead of restarting cold.
- Backup **cadence** is now also derived from `last-backup` timestamps observed
  across runs, so a group reports a usable interval even before a full `/snapshots`
  enumeration succeeds.
- New `--timeout` option (default 60 s, was a fixed 30 s) for the per-request HTTP
  read timeout; both it and the refresh budget are exposed in the agent ruleset.

### Fixed
- A single slow backup group no longer produces a traceback and zero output; this
  previously broke all monitoring for a PBS host whose datastore held large backup
  groups on slow storage.

## 0.1.0 - 2026-07-09
### New
- Initial release. Server-side **special agent** monitoring Proxmox Backup Server
  (PBS) via its REST API with an API token — no software installed on the PBS host.
- **PBS Server** service: API reachability, version and node.
- **PBS Datastore** service (per datastore): usage levels, backup/group counts,
  garbage-collection state, and the datastore-wide deduplication factor
  (`index-data-bytes / disk-bytes` from `gc-status`).
- **PBS Sync Job / Verify Job / Prune Job** services: last scheduled-run state with
  optional age levels.
- **PBS Backup** service (piggyback, on each backed-up guest's host): backup
  freshness expressed as "missed backups" against the observed snapshot interval,
  newest-snapshot verification state, and the logical protected-data size. The
  observed interval is learned from snapshot history; per-group `/snapshots` calls
  are gated by a per-host state cache to keep API load low.
- Configurable piggyback host mapping (`{id}` / `{type}` / `{comment}` template plus
  optional regex rewrite), datastore include/exclude, and TLS verification
  (default on, optional CA file).
- Rulesets for the special agent and for datastore-usage, job-age, and
  backup-freshness check parameters.

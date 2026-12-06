# Alert-to-ticket pipeline: Prometheus → Keep → Jira

Prometheus watches the applications, workers and probes, evaluates alert rules, and the
alerts end up in [Keep](https://www.keephq.dev/). A Keep workflow enriches each alert with
data from the CMDB (Jira Assets), creates one Jira ticket per root cause, and comments on and
closes the ticket when the alert resolves.

```
Prometheus (scrape + rules)  ──►  Alertmanager  ──►  Keep workflow  ──►  Jira
        ▲                                                │  ▲
        │ targets/*.yml (file_sd)                        ▼  │
        └─ prometheus.yml                              CMDB (ci lookup + routing)
```

The delivery path from Alertmanager to Keep is outside this repository.

## Repository layout

```
prometheus/
  prometheus.yml                 Prometheus configuration
  rules-consolidated.yml         Alert rules
  rules.yml                       Original file - Backup - Not Used
  targets/
    applications.yml             Applications and workers (file_sd)
    blackbox/
      http.yml  tcp.yml  icmp.yml  dns.yml    Blackbox probe targets (file_sd)
keep/
  grafana-topology-routing-unified.yml    Main Keep workflow
  grafana-edw-topology-routing.yml        Original file - Backup - Disabled
```

The CMDB service keeps its own `routing.yaml` (see [CMDB routing](#cmdb-routing-external)).

---

## `prometheus.yml`

Scrape configuration and entry point of the Prometheus side.

- **Global:** scrape and evaluation every 10 s.
- **Alerting:** sends alerts to `alertmanager:9093`.
- **Rules:** loads `./prometheus/rules-consolidated.yml` and `./prometheus/rules-website.yml`,.
- **Scrape jobs:** `applications` reads `targets/*.yml`. The four `blackbox-*` jobs read one
  file each from `targets/blackbox/`. Everything per-target lives in the target files, while
  the probe settings (module, `relabel_configs`, intervals) stay in this file.

Prometheus does not re-read this file by itself. After changing it, restart the service (or
reload, if `--web.enable-lifecycle` is enabled).

## `targets/applications.yml`

The applications and workers that can generate tickets. Prometheus re-reads this file on its
own, with no restart or reload.

Each entry is a target group:

```yaml
- targets: ["edw:8000"]
  labels:
    job: edw                 # unique per system (see below)
    tier: app                # app | worker
    display_name: "EDW"      # short name used in dashboards and ticket summaries
    ci_name: "EDW"           # exact Name of the CI in Jira Assets
```

| Label | Purpose |
|---|---|
| `job` | Must be unique per system. The APP rule matches `up` with `app_up` through it, so two systems sharing a value would suppress each other. |
| `tier` | `app` or `worker`. The rules select targets by this label. Any other value is ignored by the rules. |
| `ci_name` | The workflow uses it to look up the CI in the CMDB. If the CI does not exist in Assets, no ticket is created. |
| `display_name` | Used in the ticket summary and in dashboards. |

### Adding a system

1. Create the CI in Jira Assets, and make sure its resolver group is listed in the CMDB
   `routing.yaml`.
2. Add a target group to `targets/applications.yml` (or create a new `targets/<name>.yml`; any
   `*.yml` directly inside `targets/` is picked up).
3. For `tier: app`, the application itself must publish `app_up` with an `app` label. The DB
   alert and its summary come from that metric.
4. Check the Targets page in Prometheus. A syntax error makes Prometheus log an error and skip
   that file.

No rule or workflow change is needed.

## `targets/blackbox/*.yml`

Targets for the blackbox exporter, one file per probe type. They live in a subfolder on
purpose: the `applications` job only reads `targets/*.yml`, so these files are never scraped as
applications.

| File | Job / module | Content |
|---|---|---|
| `http.yml` | `blackbox-http` / `http_2xx` | URLs. TLS certificate expiry is exposed automatically. |
| `tcp.yml` | `blackbox-tcp` / `tcp_connect` | `host:port` entries. |
| `icmp.yml` | `blackbox-icmp` / `icmp` | IPs or hostnames reachable from the Swarm node. Empty (`[]`) today. |
| `dns.yml` | `blackbox-dns` / `dns_udp` | The resolver to test. The query name is set in `blackbox/blackbox.yml`. |

To add a probe, add the URL or `host:port` to the matching file. Prometheus picks it up by
itself.

## `rules-consolidated.yml`

Alert rules, one rule per layer instead of one per system. Targets are selected by the `tier`
label, so new systems need no rule change.

| Alert | Layer | Fires when |
|---|---|---|
| `TargetSystemUnavailable` | app | `up{tier="app"} == 0`, unless the DB alert of the same system is active. |
| `AppUnhealthy` | db | The last known `app_up` of a `tier="app"` system is 0 (the app is running but its database is not). |
| `IntegrationWorkerUnavailable` | worker | `up{tier="worker"} == 0`. |
| `IntegrationLastRunFailed`, `IntegrationStale` | integration | Integration run failures and staleness. No ticket action matches them today. |

What the workflow reads from the rules, and therefore must not be changed casually:

- **Annotation `summary`:** the workflow detects the layer from its text. Words `db`,
  `database` or `unreachable` mean DB; `scraped` or `cannot` mean APP.
- **Alert name:** a name containing `integrationworker` is treated as a worker alert.
- **Labels:** `source: grafana` (the workflow trigger filter), `severity`, and `dependency`
  (shown as "Target System" in worker tickets).
- **Layer ordering:** the `unless` in the APP rule makes a database outage open only the DB
  ticket, not an extra APP ticket.

The `layer` label is informational; the workflow does not read it.

## `grafana-topology-routing-unified.yml` (Keep workflow)

Triggered by every alert with `labels.source = grafana`.

**Steps (on firing alerts)**

| Step | What it does |
|---|---|
| `cmdb_lookup` | Calls `GET {cmdb_url}/ci/{ci_name}` to get the CI, resolver group, impacted integrations and routing. |
| `impact_rows`, `informed_text` | Format the impacted integrations and informed groups for the ticket. |
| `rc_layer`, `rc_label`, `rc_verb` | Classify the alert as `db` or `app` from the summary text and build the ticket wording. |
| `routing_label` | Takes the resolver label returned by the CMDB (`routing.labels`). |

**Actions**

| Action | When | Result |
|---|---|---|
| `create-jira-root-cause-db` / `-app` | Alert is firing, has a `ci_name`, matches that layer, and no ticket is open for that layer yet | Creates the ticket in the CMDB-routed project with the resolver label. |
| `create-jira-worker-isolated` | Alert name contains `integrationworker` | Creates a ticket for the single failing worker. |
| `enable-creation-after-resolved` | Alert resolved | Re-enables ticket creation for a future incident. |
| `comment-ticket-*` | Alert resolved and a ticket exists | Posts "Alert resolved automatically by Keep." on the ticket (Jira REST API). |
| `close-ticket-*` | Alert resolved and a ticket exists | Moves the ticket to the Done status. |

Per-layer state (`inc_*`, `arm_*`, `tkt_*`, `url_*`, `sum_*`, with suffix `db`, `app` or
`worker`) is stored as enrichment on the alert. Each layer has its own flag, so a DB ticket can
be created while an APP ticket is open.

**Where the project comes from:** `routing.project` returned by the CMDB, not from the alert.

**Requirements in Keep**

- A Jira provider named `jira_free`.
- Secrets: `CMDB_TOKEN`, `JIRA_USER`, `JIRA_TOKEN`.
- The `consts` at the top of the file: `jira_host`, `jira_issue_type`, `jira_done_status`,
  `grafana_url`, `cmdb_url`, `grafana_dashboard_path`.

**Alert requirements:** labels `ci_name` and `display_name` (they come from the target labels
in `prometheus.yml`), plus `severity` and `source: grafana` from the rules.

## CMDB routing (external)

The project and the resolver label of each ticket come from the CMDB service, which reads its
own `routing.yaml`:

```yaml
default_project: OPS      # Jira project key used when a group has no project of its own
label_prefix: resolver-   # label = prefix + group name in lower case, spaces as hyphens
groups:
  Current Students: {project: }
  Data Squad: {project: }
  Integration Squad: {project: }
```

A group without a `project` uses `default_project` (label mode). Set a `project` to send that
group's tickets to its own project. The CMDB may cache lookups, so a change can take a moment
to show up. Run `cmdb validate` after editing, since every resolver group used in the data files
must be listed.

---

## Deployment

The Prometheus service mounts the whole folder (`../prometheus:/etc/prometheus:ro`), so
`targets/` is available at `/etc/prometheus/targets` with no stack change.

1. Put the files in the layout above. Files must be readable by every user (`644`, and `755`
   for folders), since the Prometheus image runs as `nobody`.
2. Validate: `promtool check config /etc/prometheus/prometheus.yml`
   (it also checks the rule files).
3. Restart Prometheus once to load the new `prometheus.yml`.
4. Check the Targets page, then query `up{tier="app"}`, `up{tier="worker"}` and
   `app_up{tier="app"}`.
5. Import the workflow into Keep and test: bring one application down, then its database.

Load `prometheus.yml` with the `tier` labels before the rules, because the rules select by
`tier`.

## Behavior notes

- **Database first, then app:** only the DB ticket is opened.
- **App first, then database:** only the APP ticket is opened. The database state is published
  by the application itself (`app_up`), so it cannot be observed while the application is down.
- **Open tickets and upgrades:** a ticket opened under older enrichment keys is not closed
  automatically by a newer version of the workflow. Close it by hand.
- **Keep version:** the workflow was validated on Keep v0.54.3. On v0.55.0 the comment action
  (`http` provider) returned 404 in this environment, while the same request worked outside
  Keep. Use `test-jira-comment-http.yml` before upgrading.
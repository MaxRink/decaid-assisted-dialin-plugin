# Private research metrics and Grafana dashboard

The optional collector exporter describes the **current retained research dataset**. It includes shot-clock distributions, dose/yield and temperature distributions, separate machine/beverage flow summaries, grinder coordinates, taste categories, and all reported algorithm results. It exports no record/series IDs, ordinal, revision, raw values as labels, names, timestamps, IP addresses or device identifiers.

The [example dashboard](../collector/monitoring/grafana/dashboards/research-overview.json) defaults to `kind=shot` and manual/measured evidence. Algorithm/taste panels also follow the grinder filter; the retained-record overview is explicitly labeled as all grinders. Its evidence-mode selector can explicitly include fictional practice or replay. Different grinder models remain labeled separately. A single-select coordinate-unit filter, with no All option, prevents native-setting/delta panels from putting micrometres and dial marks on the same axis; other panels retain their physical measurement units. Taste describes the current observation; a next-shot proposal is not its measured outcome, and the dashboard makes no causal algorithm-success claim.

## Semantics and resource limits

Every exported sample is a **gauge**, including `_sum`, `_count` and `_bucket`. They are snapshots of retained observations, not monotonically increasing event counters. Do not apply `rate()` or `increase()`. A correction subtracts its previous contribution and adds the latest revision; equal/older retries do not add anything. A restart streams existing validated records to reconstruct the same aggregate. Retention rebuilds it after deleting expired records, so counts can decrease.

Missing values are excluded rather than converted to zero. Actual zero sums remain present while their count is positive. Histogram thresholds include zero-count buckets and `+Inf`; quantiles are interpolated bucket estimates. These thresholds are display/analysis bins, not espresso quality targets.

| Metric family | Meaning and important labels |
| --- | --- |
| `decaid_research_metrics_available` | 1 for a complete aggregate; 0 when the fixed series budget was exceeded. |
| `decaid_research_retained_records` | All current private observation files, not unique users/grinders. |
| `decaid_research_storage_bytes`, `*_storage_limit_bytes`, `*_record_limit` | Current storage and configured limits. |
| `decaid_research_observations` | Counts by source, evidence mode and observation kind. |
| `decaid_research_measurement_sum`, `*_measurement_count` | Means use sum/count; labels keep kind, mode, model and physical quantity separate. |
| `decaid_research_distribution_bucket` | Cumulative retained-data buckets for pump/pouring/recording time, dose, yield and observed temperatures. |
| `decaid_research_grinder_sum`, `*_grinder_count` | Current setting, step and RPM summaries; model/unit labels must remain separate. |
| `decaid_research_categories` | Closed coffee, controller/clock, taste and completeness categories. Unknown/missing is not false. |
| `decaid_research_approaches` | Per-observation algorithm result/status/coordinate-provenance counts. One entry per algorithm; structured comparisons take precedence over primary advice. |
| `decaid_research_directions` | Proposed finer/coarser/none counts by algorithm; not accepted physical changes. |
| `decaid_research_recommendation_delta_sum`, `*_recommendation_delta_count` | Proposed minus current setting only with equal explicit units and known native/measured/estimated provenance. Positive does not universally mean coarser. |
| `decaid_research_phases` | Phase-summary counts by role and provenance; not unique shot counts. |

Example pump-time mean, for measured shot records only:

```promql
sum by (model) (decaid_research_measurement_sum{kind="shot",mode="measured",quantity="pump_time_seconds"})
/
sum by (model) (decaid_research_measurement_count{kind="shot",mode="measured",quantity="pump_time_seconds"})
```

Example retained-population median:

```promql
histogram_quantile(0.5,
  sum by (model, le) (decaid_research_distribution_bucket{
    kind="shot",mode="measured",quantity="pump_time_seconds"
  })
)
```

These use the [Prometheus text exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/) and ordinary PromQL. Time-series charts show how the retained population changes at scrape time; they are not individual-shot timelines.

Labels come only from the shared schema's finite enums or fixed metric definitions. A second, hard **20,000 active-series** budget bounds the allowed Cartesian combinations. Corrections discard orphaned sums/buckets rather than retaining historic labels. On overflow the aggregate map is discarded, ingestion and private records continue normally, and only availability/storage/count/limit gauges remain. HTTP 200 and Prometheus `up=1` then mean the endpoint works, **not** that research data is available: alert on `decaid_research_metrics_available != 1`. The dashboard shows a prominent red unavailable banner and withholds plots rather than presenting partial data as zero.

A scheduled hourly retention rebuild or a restart can restore availability after corrections, retention or administrator cleanup reduce the active groups. There is no automatic upward budget adjustment or public rebuild route. An individual correction does not trigger a full disk scan to recover an over-budget exporter. This fixed resource contract is deliberate; operators needing a larger multidimensional dataset should use controlled offline analysis of the private records.

Enabling metrics adds one bounded-memory streaming read of retained records at startup and each hourly cleanup. Successful writes apply reversible updates; repeated scrapes use cached exposition until the dataset changes. Scrapes do not reread files. The separate listener allows at most 16 connections and has the same header/request limits as ingestion. Files exceeding 64 KiB, malformed stored records or mismatched record identities fail validation rather than entering metrics. Keep one writer for the private directory.

## Enable a private listener

Metrics are off unless `RESEARCH_METRICS_PORT` is explicitly set. Direct Node example:

```sh
RESEARCH_DATA_DIR=/srv/decaid-research/private \
RESEARCH_METRICS_PORT=8788 \
node collector/server.js
```

`RESEARCH_METRICS_BIND_HOST` defaults to `127.0.0.1`; `::1` is also allowed. `0.0.0.0` is an explicit opt-in intended for a private container network. The metrics port must differ from ingestion. `GET /metrics` exists only on this separate listener; the public ingestion listener returns 404, and the supplied Caddy configuration has no metrics route. The Host header must be a single exact authority: `localhost`, `127.0.0.1`, `[::1]`, or the bundled private scraper name `collector`, each with the listener's actual port (the port may be omitted only for port 80). Other names, wrong ports, missing/duplicate Host headers and trailing-dot aliases are rejected. This also rejects a foreign-host same-origin request without Origin, limiting DNS-rebinding access. For SSH forwarding, keep the local forwarding port equal to the metrics listener port. No wildcard or externally supplied Host allowlist is accepted. Browser Origin requests are rejected and no CORS headers are provided. There is no metrics authentication: use loopback/private networking and an authenticated administrative path, never expose this port publicly.

Aggregates can still reveal small cohorts. Keep Prometheus and Grafana private even though labels contain no personal identifiers. Do not publish these dashboards as a public research catalog.

## Optional Prometheus and Grafana deployment

The monitoring overlay provides the [Prometheus scrape configuration](../collector/monitoring/prometheus.yml), [Grafana datasource/dashboard provisioning](../collector/monitoring/grafana/provisioning), private volumes and networks. It publishes **no monitoring ports**. Set a strong, unique `RESEARCH_GRAFANA_PASSWORD` in your ignored `collector/.env`; no default administrator password is supplied.

```sh
docker compose --env-file collector/.env \
  -f collector/compose.yaml -f collector/compose.monitoring.yaml config

docker compose --env-file collector/.env \
  -f collector/compose.yaml -f collector/compose.monitoring.yaml up --build -d
```

To explicitly allow Grafana administration on the server's loopback address, add the separate local overlay:

```sh
docker compose --env-file collector/.env \
  -f collector/compose.yaml -f collector/compose.monitoring.yaml \
  -f collector/compose.monitoring-local.yaml up --build -d
```

Connect to `http://127.0.0.1:3000`, or use SSH local forwarding from your own computer to that loopback port. Sign in as `admin` with your configured password. Grafana disables anonymous access, signup and analytics. Prometheus is accessible only inside its private networks; Grafana queries it through the provisioned datasource. The collector's Caddy/TLS route remains unchanged. Official references: [Prometheus scrape configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) and [Grafana provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).

The overlay currently pins the images in
[`collector/compose.monitoring.yaml`](../collector/compose.monitoring.yaml)
(Prometheus `v3.17.0` and Grafana `13.4.1`). Review newer security patches and
pin approved digests for your deployment; the checked-in tags are examples, not
a perpetual update policy.

Prometheus retains **30 days / 512 MB** of scraped aggregate history in its own volume. Collector retention, corrections, local opt-out or deleting collector files do **not** rewrite previously scraped history. Plan separate monitoring/backup retention and deletion. Grafana has its own settings volume. Stopping the stack preserves these volumes; remove only explicitly identified monitoring volumes when intentionally deleting monitoring history. Do not delete unrelated data or Caddy certificate volumes.

## Validation

`node --test test/research-metrics.test.js` exercises real private HTTP scrapes, text parsing, privacy, source/kind/mode separation, true zero values, corrections/retries, restart reconstruction, retention, orphaned-label removal, cache behavior and the series budget.

`sh ci/monitoring-smoke.sh` builds an isolated collector, runs real `promtool`, starts the Prometheus and Grafana images resolved from `collector/compose.monitoring.yaml` (so dependency-update PRs test their proposed versions), inserts only fictional practice observations, verifies an actual scrape and provisioned dashboard/datasource, and executes every dashboard panel query with populated results, including all 11 algorithm approaches. It removes its own containers/network/image and ephemeral data afterwards. The CI collector job runs this check. Set `MONITOR_SCREENSHOT_DIR` to a task-owned output directory when Playwright browsers are installed to additionally capture populated desktop/phone views and check phone overflow. No test contacts or modifies a live collector.

### Monitoring image security limits

The optional monitoring stack stays on private Docker networks; only the explicitly enabled local Grafana overlay publishes a loopback port. Do not expose Prometheus or Grafana publicly. Image tags and successful dashboard smoke tests are not security certification.

**Dated scan (2027-01-02).** Trivy 0.77.0 was run against the `linux/arm64`
images with `--severity HIGH,CRITICAL --ignore-unfixed=false`, reporting all
findings including those with upstream fixes. The checked-in tags resolved to
these manifests: `prom/prometheus:v3.17.0`
`sha256:a6f2ddb4d32d78318cb4b13444db5bc15121785be19b74599ae1067a9a20761c`
(arm64 `sha256:edf14390f821ce04e6544c7e32624348af1e366f896774009b22ca626f8fc6e7`)
and `grafana/grafana:13.4.1`
`sha256:5733544633c2af3000acf7cb689848aaa9a87f8562d15e3f27b3f0f1341263a7`
(arm64 `sha256:01a790ee1bdd70c45062363f641620926414ad58d3b853b2d853d389ceb446dc`).
Re-scan the digests actually deployed before enabling the overlay; the tags
can move, and these results are not a clearance.

| Image | HIGH/CRITICAL rows | Remaining advisories and locations | Upstream fix |
| --- | ---: | --- | --- |
| Prometheus v3.17.0 | 12 across `bin/prometheus`, `bin/promtool` | 6 advisories: `CVE-2026-97044` in `golang.org/x/net` 0.63.0 and Go 1.27.4 `net/http`; `CVE-2026-97048`, `CVE-2026-97049`, `CVE-2026-97050`, `CVE-2026-97053` in Go 1.27.4 standard library | `golang.org/x/net` 0.64.0 and Go 1.27.5; the current upstream image has not been rebuilt with them |
| Grafana 13.4.1 | 98 across the OS layer and 14 bundled datasource plugin binaries | 12 advisories: Alpine `busybox`/`busybox-binsh`/`ssl_client` 1.37.0-r31 (`CVE-2026-124747`, `CVE-2026-140044`, `CVE-2026-38754`) and `libcrypto3`/`libssl3` 3.5.9-r0 (`CVE-2026-107494`, `CVE-2026-124709`); embedded `github.com/grafana/tempo` (`CVE-2026-21728`, `CVE-2026-28377`) in the bundled Tempo datasource plugin; Go 1.27.3/1.27.4 standard library and `golang.org/x/net` 0.62.0/0.63.0 across bundled plugin binaries | Newer Alpine base packages, Tempo `2.10.3`+, x/net 0.64.0 and Go 1.27.5; Grafana 13.4.1 still ships the older builds |

Grafana 13.4.0 scanned 111 HIGH/CRITICAL rows and 13.4.1 scans 98; the same 12
advisories remain, and the patch-level bump does not clear them. The
advisories are not blanket-ignored. Applicability for the supplied stack, which
must be rechecked if the deployment changes:

- **Network boundary:** the base overlay publishes no ports, `monitoring` is an
  internal Docker network, and only `compose.monitoring-local.yaml` publishes
  Grafana on `127.0.0.1:3000`. Prometheus is reachable only from Grafana on that
  private network. There is no inbound path from an untrusted network in the
  supplied configuration. Do not add a public reverse proxy or publish ports.
- **Bundled plugin binaries:** only the Prometheus datasource is provisioned.
  The CloudWatch, Azure Monitor, PostgreSQL, InfluxDB, Jaeger, Loki, MSSQL,
  MySQL, OpenTSDB, Prometheus, Stackdriver, Tempo, Zipkin and Pyroscope
  datasource plugins are bundled but have no configured datasource or
  credentials. A request cannot reach their Go HTTP paths through the supplied
  provisioning, so the Go/x/net advisories in those binaries are not demonstrably
  exploitable here; they remain in the image and are not cleared.
- **Embedded Tempo (`CVE-2026-21728`, `CVE-2026-28377`):** the stack runs no
  Tempo server, has no Tempo datasource configured and stores no S3
  credentials. The Tempo datasource plugin is still bundled with Grafana and
  has no configured datasource; the Tempo status-config endpoint is not exposed
  by Grafana. The advisories remain unresolved in the image.
- **Alpine OS packages (`busybox`, `ssl_client`, OpenSSL):** the overlay does
  not run busybox `httpd`/`wget` or expose OpenSSL QUIC endpoints. The container
  entrypoint still relies on the Alpine userland, so this is a reduced
  exposure judgment, not a fix. Rebuild/replace when Grafana publishes a newer
  base image.
- **Administrative boundary:** Grafana anonymous access, signup and analytics
  are disabled and a strong unique password is required; Prometheus admin API
  is disabled. The local overlay is loopback-only. Keep it disabled where
  residual findings are unacceptable.

Historical scan notes for the Caddy/Go build refresh are in
[`DEPENDENCY_AUDIT.md`](DEPENDENCY_AUDIT.md). Follow
[monitoring security tracking](https://github.com/MaxRink/decaid-assisted-dialin-plugin/issues/20)
for remaining upstream image updates; do not suppress findings merely to obtain
a green result.

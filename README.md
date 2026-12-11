# dt-otelcol-k8s

A custom OpenTelemetry Collector distribution for Kubernetes observability on Dynatrace. It ships cluster-scoped metrics, topology (Smartscape entities + edges), Kubernetes events, **and host-level metrics + journald logs** to a Dynatrace environment using stock OTel components supplemented by a few thin custom components (see Components).

## What it ships

| Capability | How |
|---|---|
| Cluster / namespace / node / workload / pod / service entities + edges | OTel entity events (`k8s_objects`) mapped by the extension's logs pipeline |
| Pod → top-level workload resolution (RS→Deployment, Job→CronJob) | `k8sattributes` |
| Container entities with image (no init containers) | `k8s_cluster` entity events |
| K8s Events → `KUBERNETES_EVENT` log records + `kubernetes.events` metric, repeats batched per 5 min | `transform` + `filter` + `log_dedup` |
| K8s anomaly detection → `KUBERNETES_ANOMALY_DETECTION` log records (not routed yet) | `alertingengine` connector |
| OTel Host Monitoring (`dt.entity.otel:host` + `:process` + journald logs) | `hostmetrics` + `journald` |

All processors are stock OTel components. See [Known gaps](docs/ARCHITECTURE.md#known-gaps).

## Components

| Component | Type | Purpose |
|---|---|---|
| `alertingengine` | custom connector | Metric anomaly detection → Davis events (`KUBERNETES_ANOMALY_DETECTION`) |

The two custom processors this collector used to ship were replaced by stock components; [docs/CUSTOM_PROCESSORS.md](docs/CUSTOM_PROCESSORS.md) records what replaced them and what was lost.

## Build

Requires [OpenTelemetry Collector Builder](https://github.com/open-telemetry/opentelemetry-collector/tree/main/cmd/builder). The Makefile pins the Go toolchain to **1.26.0** (`GO_TOOLCHAIN`): the 1.22–1.25 linkers fail on generics when linking `pkg/ottl` into `filterprocessor`.

```sh
make build              # builds ./dist/dtotelcol via OCB
make docker-build       # main image (distroless) for Deployment + agent DaemonSet
make docker-build-host  # host-monitoring image variant (debian-slim + journalctl)
```

## Deploy

### Prerequisites

```sh
export DT_ENDPOINT=https://<your-tenant>.live.dynatrace.com
export DT_API_TOKEN=<metrics.ingest token>        # dt0c01.* API token
export DT_PLATFORM_TOKEN=<logs write token>       # dt0s16.* platform token
export K8S_CLUSTER_NAME=<cluster-name>
export K8S_CLUSTER_UID=<cluster-uid>
```

See [docs/TOKEN_WORKAROUND.md](docs/TOKEN_WORKAROUND.md) for why two tokens are currently required.

### Apply to cluster

```sh
make deploy         # deploys Deployment + DaemonSet to current kubectl context
make deploy-kind    # deploys to a local kind cluster
make undeploy       # removes all resources
```

### Local kind cluster

```sh
make kind-cluster   # create local cluster
make kind-load      # load Docker image into kind
make create-secret  # create DT_API_TOKEN secret
make deploy-kind
```

## Configuration

| File | Purpose |
|---|---|
| `config/deployment.yaml` | OTel collector config — cluster metrics, topology, events (single-replica Deployment) |
| `config/daemonset.yaml` | OTel collector config — per-node kubeletstats + cAdvisor CPU throttling (DaemonSet) |
| `config/host.yaml` | OTel collector config — hostmetrics (10s/5m/1h scrapers) + journald (DaemonSet, runs as root) |
| `builder-config.yaml` | OCB manifest listing all receiver/processor/exporter/connector components |

`deploy/k8s/configmap*.yaml` are generated from `config/*.yaml`. Edit the files in
`config/` and run `make configmaps` (`make deploy` does this too). Don't edit the
ConfigMaps by hand.

### Host monitoring

The `dt-otelcol-host` DaemonSet runs alongside `dt-otelcol-agent` and feeds the
[OTel Host Monitoring extension](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector/use-cases/host-monitoring),
producing `dt.entity.otel:host` and `dt.entity.otel:process` entities visible
in **Infrastructure & Operations**. Two image variants exist because the
`journald` receiver shells out to `journalctl`, which is absent from the
distroless base used by the other components:

| Image | Base | Used by |
|---|---|---|
| `dt-otelcol-k8s` | `distroless/static:nonroot` | `dt-otelcol` Deployment, `dt-otelcol-agent` DaemonSet |
| `dt-otelcol-k8s-host` | `debian:12-slim` + `systemd` (for `journalctl`) | `dt-otelcol-host` DaemonSet |

The host DaemonSet runs `privileged`, `hostNetwork`, `hostPID`, `runAsUser: 0`,
mounts the host root at `/hostfs` and the in-memory journal at
`/run/log/journal`.

**Metric overlap caveat**: `system.cpu.*`, `system.memory.*`,
`system.filesystem.*`, and `system.network.*` from `hostmetrics` cover the same
underlying measurements as `k8s.node.*` from `kubeletstats`. Both are ingested
in parallel under different keys — see the
[upstream docs](https://docs.dynatrace.com/docs/ingest-from/opentelemetry/collector/use-cases/host-monitoring#metric-overlap-with-kubernetes-monitoring).

## OpenPipeline

OpenPipeline configuration ships inside the `custom:dt-k8s-otel-topology`
extension, under `extension/src/openpipeline/`. Install it with
`make extension-upload`; the only separate step is the logs routing rule below.

| File | Purpose |
|---|---|
| `logs.pipeline.json` | OTel entity-event mapping, Smartscape entity + edge extraction for all K8s entity types, and the `kubernetes.events` counter metric |

Metrics need no extension pipeline — DT's built-in OTel metrics enrichment
attaches `dt.smartscape.*` IDs, and the logs pipeline computes identical IDs so
metrics and entities line up. Logs need `openpipeline/k8s-logs-routing.yaml`
(`dtctl apply -f …`), because `dt.openpipeline.source` is assigned server-side
from the ingest path — an extension ingest source cannot claim logs pushed to
the generic OTLP endpoint.

## Testing

```sh
# Quick checks after a deploy (requires dtctl and a live cluster)
make smoke-test
# Full compatibility checks
CLUSTER_NAME=<cluster-name> DTCTL_CONTEXT=<context> python3 test/compat/compat_checks.py
```

## Known limitations

The full list, with evidence, is in [docs/ARCHITECTURE.md → Known gaps](docs/ARCHITECTURE.md#known-gaps). The main ones:

- **Two tokens required** — metrics use a classic API token; logs use a platform token. See [docs/TOKEN_WORKAROUND.md](docs/TOKEN_WORKAROUND.md).
- **Logs need a separate routing rule**, and anomaly-detection records are not routed yet.
- **No init-container, Job, CronJob, ConfigMap, Secret, PV/PVC or CRD entities.**
- **Deleted objects' nodes are not ended explicitly**; they expire.
- **Model differences** — Entity type names, metric key names, and units differ from Dynatrace's own Kubernetes monitoring.

## Reference docs

| Doc | Purpose |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | End-to-end data flow, routing, entity model and known gaps |
| [CUSTOM_PROCESSORS.md](docs/CUSTOM_PROCESSORS.md) | The removed custom processors and their stock replacements |
| [TOKEN_WORKAROUND.md](docs/TOKEN_WORKAROUND.md) | Two-token workaround details |

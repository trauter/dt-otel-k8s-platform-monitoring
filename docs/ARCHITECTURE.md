# dt-otelcol-k8s — Architecture

How Kubernetes telemetry gets from the cluster into Dynatrace Smartscape entities.

> [!WARNING]
> **Known issue — the logs ingest source does not work.**
>
> The intended design was for both signals to route statically off ingest
> sources bundled in the extension, with no routing rules at all. That works for
> metrics. It does **not** work for logs.
>
> `dt.openpipeline.source` is assigned server-side from the ingest path, so an
> `extension`-type ingest source only claims data delivered through the
> extension execution path (EEC). This collector pushes straight to
> `/api/v2/otlp/v1/logs`, so its logs land on the built-in OTLP source and the
> extension's source never matches them.
>
> The failure is **silent**: the source installs, reports `enabled: true`, and
> matches nothing. Records sit in `logs:default`, no entities are created, and
> no error is raised anywhere.
>
> **Workaround — a custom dynamic routing configuration.**
> `openpipeline/k8s-logs-routing.yaml` is applied separately with `dtctl` and
> routes logs to the bundled pipeline by rule. No logs ingest source is shipped
> in the extension, deliberately, so nothing implies routing that does not
> happen.
>
> Cost of the workaround: the rule references the pipeline by **`objectId`**
> rather than `customId`, so it must be re-resolved whenever the extension is
> installed into a different environment — reintroducing exactly the manual step
> that bundling was meant to eliminate.
>
> Tracked as a platform request: OpenPipeline should let extension ingest
> sources claim OTLP-pushed data.

## Overview

```mermaid
flowchart TB
    subgraph K8S["Kubernetes cluster"]
        API["Kubernetes API"]

        subgraph DEP["dt-otelcol (Deployment, 1x)"]
            R1["k8s_cluster<br/>metrics, 60s +<br/>container entity events"]
            R2["k8s_objects/entities_watch + _pull<br/>watch + pull, 15m"]
            R3["k8s_objects/events<br/>watch"]

            P1["transform/workload_dims"]
            P2["filter/container_entities → transform/entity_events →<br/>groupbyattrs/pod → k8sattributes → transform/entity_workload →<br/>transform/openpipeline_source_logs<br/>(OTel entity events)"]
            P3["transform/k8sevents → filter/k8sevents →<br/>log_dedup/k8sevents → transform/openpipeline_source_logs"]
        end

        subgraph DS["dt-otelcol-agent (DaemonSet)"]
            R4["kubeletstats → transform/static_pod_uid →<br/>k8sattributes / hostmetrics"]
        end
    end

    subgraph DT["Dynatrace"]
        subgraph ING["Ingest"]
            E1["/api/v2/otlp/v1/metrics"]
            E2["/api/v2/otlp/v1/logs"]
        end

        subgraph ROUTE["Routing"]
            RULE["logs routing rule<br/><i>k8s-logs-routing.yaml</i>"]
        end

        subgraph PIPE["OpenPipeline — bundled in the extension"]
            PL["k8s-otel-logs<br/>10 entity processors<br/>+ kubernetes.events counter"]
        end

        subgraph BUILTIN["OpenPipeline — built-in"]
            PE["default OTel metrics enrichment"]
        end

        subgraph OUT["Output"]
            SS["Smartscape entities<br/>K8S_CLUSTER / NAMESPACE / NODE /<br/>DEPLOYMENT / DAEMONSET / STATEFULSET /<br/>REPLICASET / POD / SERVICE / CONTAINER"]
            MET["Metrics + dt.smartscape.* IDs"]
            LOG["Grail logs (default_logs)"]
        end
    end

    API --> R1 & R2 & R3
    R1 --> P1 --> E1
    R2 --> P2 --> E2
    R3 --> P3 --> E2
    R4 --> E1

    E1 --> PE --> MET
    E2 --> RULE --> PL
    PL --> SS & LOG & MET
```

Metrics need no extension pipeline: DT's built-in OTel metrics enrichment
attaches `dt.smartscape.*` IDs to k8s metric data points on its own. The logs
ingest source is deliberately not shipped (see the Known issue above).

## Logs routing

Only logs are routed by the extension's config, and they need a **custom
dynamic routing rule** (`openpipeline/k8s-logs-routing.yaml`, applied with
`dtctl`) rather than an ingest source — see the Known issue above. The rule
references the pipeline by `objectId`, which must be re-resolved per environment.

The collector still stamps `dt.openpipeline.source` on logs — not because an
ingest source can use it, but because the *routing rule* matches on it. That
keeps the rule tied to the extension identity instead of enumerating
`event.provider` values, so new providers route without editing the rule.

### Evidence

Three variants were tried against a live tenant before settling on the rule.
All left records in `logs:default`:

| Attempt | `dt.openpipeline.source` sent | Result |
|---|---|---|
| 1 | `custom:dt-k8s-otel-topology` | `logs:default` |
| 2 | `extension:custom:dt-k8s-otel-topology` | `logs:default` |
| 3 | bare name + `dt.event.route_to_openpipeline: "true"` | `logs:default` |

The `extension:` prefix is a red herring — DT prepends it to every extension's
**logs-scope** source on store and to no other scope, so it was never ours to
get wrong.

To check which path a record took:
```dql
fetch logs, from:now()-5m | filter isNotNull(entity.type)
| summarize cnt=count(), by:{dt.openpipeline.pipelines}
```
`logs:k8s-otel-logs` means the workaround is working; `logs:default` means it is
not.

## Entity model

```mermaid
flowchart LR
    C["K8S_CLUSTER"]
    NS["K8S_NAMESPACE"]
    ND["K8S_NODE"]
    W["K8S_DEPLOYMENT<br/>K8S_STATEFULSET<br/>K8S_DAEMONSET<br/>K8S_REPLICASET"]
    SVC["K8S_SERVICE"]
    POD["K8S_POD"]
    CON["CONTAINER"]

    NS -->|belongs_to| C
    ND -->|belongs_to| C
    W -->|belongs_to| C & NS
    SVC -->|belongs_to| C & NS
    POD -->|belongs_to| C & NS
    POD -->|runs_on| ND
    POD -->|is_part_of| W
    CON -->|is_part_of| POD & W
    W -->|"is_part_of (RS → Deployment)"| W
    CON -->|belongs_to| C & NS
    CON -->|runs_on| ND
```

Entity IDs are hashed from `idComponents` (the component *name* and the value).
The logs pipeline must use exactly the components DT's built-in metrics
enrichment uses, or the IDs on metric data points will point at entities that
don't exist:

| Type | idComponents (name ← field) |
|---|---|
| `K8S_CLUSTER` | `k8s.cluster.uid` |
| `K8S_NAMESPACE` / `K8S_NODE` / `K8S_SERVICE` | `k8s.cluster.uid`, `k8s.<type>.name` |
| `K8S_DEPLOYMENT` / `STATEFULSET` / `DAEMONSET` / `REPLICASET` | `k8s.cluster.uid`, `k8s.namespace.name`, **`k8s.workload.kind`**, **`k8s.workload.name`** |
| `K8S_POD` | `k8s.cluster.uid`, `k8s.pod.uid` |
| `CONTAINER` | `k8s.cluster.uid`, `k8s.pod.uid`, `k8s.container.name` |

Workload IDs hash the record's `k8s.workload.kind` and `k8s.workload.name`, so
each workload processor matches only `k8s.workload.kind == "<type>"`.

Each `extract-*` processor writes a node only from records of its own
`entity.type`. Records of other types go through its `ref-*` twin
(`extractNode: false`), which only computes the ID their edges need. Without
that gate, pod records overwrote the Deployment and Node fields with a Pod
object.

Some records also need the ID of an *owner* of a different kind, for an
`is_part_of` edge. A deployment-owned pod or container record has kind
`deployment` but needs its ReplicaSet's ID. A ReplicaSet record (whose
`k8s.deployment.name` the collector sets from `ownerReferences`) has kind
`replicaset` but needs its Deployment's ID. ID components can only reference
fields, so the processing stage adds constants for the hash:

| Helper field | Added where | Used by |
|---|---|---|
| `k8s_otel.replicaset_kind = "replicaset"` | `k8s.replicaset.name` set, kind ≠ replicaset | `enrich-k8s-replicaset-owner` |
| `k8s_otel.deployment_kind = "deployment"` | `k8s.deployment.name` set, kind ≠ deployment | `enrich-k8s-deployment-owner` |

These fields are ID inputs only. They stay on stored entity-event records, because
the storage stage allows only `bucketAssignment`/`noStorage`.

Pod, container and ReplicaSet edges match the ActiveGate model. Known gaps: no
Job/CronJob/ConfigMap/Secret/PVC entities, so the pod edges to them are missing;
no CONTAINER nodes for init containers (see `docs/CUSTOM_PROCESSORS.md`).

Static pods (e.g. `kube-proxy`) need a fix on the metrics side as well: `kubeletstats`
reports them under the kubelet's config-hash UID, not the mirror pod's API UID,
so their pod/container IDs would point at entities that don't exist.
`transform/static_pod_uid` drops the hash UID, and `k8sattributes` re-fills
`k8s.pod.uid` by pod name + namespace.

`CONTAINER` is the native Dynatrace type, not a custom one. `k8s.object` (the
full serialized API object) is extracted for every type except `CONTAINER` and
`K8S_CLUSTER`, neither of which has an underlying API object.

## Deployment shape

- **Deployment (1 replica)** — cluster-scoped collection: `k8s_cluster` metrics,
  entity events (k8s_objects watch + 15m pull, k8s_cluster containers), event
  watch. Single instance to avoid duplicate topology.
- **DaemonSet** — per-node `kubeletstats`; a second DaemonSet handles host
  metrics.
- **Two tokens** — metrics use a classic API token, logs a platform token
  (see `docs/TOKEN_WORKAROUND.md`).

`groupbyattrs/pod` before `k8sattributes` is load-bearing: `k8s_objects` pull
mode batches every pod in a namespace into one `ResourceLogs`, so without the
split all pods in a namespace inherit the last pod's workload metadata.

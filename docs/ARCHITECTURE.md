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
            R4["kubeletstats → transform/static_pod_uid → k8sattributes<br/>+ prometheus/cadvisor (CPU throttling)"]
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
            PL["k8s-otel-logs<br/>entity-event mapping → 10 node types<br/>+ kubernetes.events counter"]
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

Not shown: the `alertingengine` connector turns `k8s_cluster` metrics into
`KUBERNETES_ANOMALY_DETECTION` log records (`logs/alerts`). Those records are
not routed yet (see Known gaps).

## Topology as OTel entity events

Topology leaves the collector as
[OTel entity events](https://opentelemetry.io/docs/specs/otel/entities/entity-events/),
built from stock components only:

- Event name `entity.state` or `entity.delete`; attributes `entity.type`
  (`k8s.<kind>`, `container`), `entity.id` (`{"k8s.<kind>.uid": …}`, containers
  `{"container.id": …}`), `entity.description` (names, pod phase and node, owner
  names, and `k8s.object`, the full object without `managedFields`), and
  `entity.report.interval` = 900 s.
- `k8s_objects/entities_watch` sends every change, deletes included.
  `k8s_objects/entities_pull` re-sends every object every 15 min so unchanged
  nodes stay alive. Both cover namespaces, nodes, pods, services and the four
  workload kinds.
- Containers come from `k8s_cluster`'s built-in entity events, because OTTL
  cannot fan one pod record out into N container records.
  `transform/entity_events` renames them to the format above.
- `/api/v2/otlp/v1/logs` stores map attributes as JSON strings and drops the
  event name. The pipeline's `map-otel-entity-events` step parses them onto the
  flat `k8s.*` fields the extractors read; a record with `entity.description`
  is a state event. This stands in for the platform's own mapping on the newer
  `/otlp/v1/logs` endpoint.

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

Pod, container and ReplicaSet edges match the ActiveGate model, except for the
entities listed under Known gaps.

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

## Known gaps

Checked on a GKE test cluster, 2026-12-11.

### Topology

- **Init containers get no CONTAINER node.** `k8s_cluster` emits entity events
  for `spec.containers` only (25 of 150 container nodes on the test cluster
  were init containers). Closing this needs a fan-out over the pod spec, which
  OTTL can't do.
- **Containers that have not started** have no `container.id`, so
  `filter/container_entities` drops them until they start.
- **Digest-referenced images** show as `k8s.container.image = sha256:<digest>`,
  because `k8s_cluster` parses the status image, not the spec.
- **Deletes don't end nodes.** `entity.delete` events are stored, but no
  extractor acts on them; Smartscape retires a node some time after its updates
  stop (delay not measured). A container delete carries only `container.id`,
  so it can't even be mapped to the node ID, which hashes pod UID and container
  name.
- **Workload names can be missing for a moment.** `k8sattributes` looks each pod
  up in its own informer cache. A record that gets there before the pod does
  carries no owner names, so the pod or container has no `k8s.workload.*` and
  no pod → workload edge until the pod's next record. Two cases:
  - *New pods:* our watch and the `k8sattributes` informer receive the same
    ADDED event independently. Seen once in ~370 pod records over an hour; the
    pod's next update, 36 ms later, had the workload.
  - *Collector start:* the pull runs at once. If `k8sattributes` hasn't listed
    all pods yet, every pod in that pull lacks owner names until it changes or
    the next pull, up to 15 min. Not seen on the test cluster; more likely on
    large clusters. `wait_for_metadata: true` on `k8sattributes` blocks start-up
    until the cache is synced (timeout `wait_for_metadata_timeout`, default
    10 s, after which the collector exits and restarts). It fixes this case
    only. Not enabled.
- **No Job, CronJob, ConfigMap, Secret, PV/PVC or CRD entities,** so pods of
  Jobs have no `is_part_of` edge to a Job node. Static pods (e.g. `kube-proxy`)
  have no workload by design: their owner is the Node.
- **No `entity.relationships`.** Edges are derived in the pipeline from
  description fields.
- **The mapping lives in this extension.** Drop `map-otel-entity-events` once
  the platform maps entity events itself on `/otlp/v1/logs`.

### Events and alerts

- **K8s events are log records** (`logs:k8s-otel-logs`) plus the
  `kubernetes.events` counter metric, not Davis events. The `KUBERNETES_EVENT`
  records in the `events` table come from Dynatrace's own Kubernetes
  monitoring.
- **`log_dedup` limits:** no cluster-wide cap, records arrive up to 5 min late,
  each record shows the first update of its interval, and the processor is
  alpha. See `docs/CUSTOM_PROCESSORS.md`.
- **No OOM-kill events** (dropped on purpose; options are in
  `docs/CUSTOM_PROCESSORS.md`).
- **Anomaly records land in `logs:default`.** `logs/alerts` doesn't run
  `transform/openpipeline_source_logs`, so the routing rule never matches its
  `KUBERNETES_ANOMALY_DETECTION` records (28 in 7 days on the test tenant).
  They aren't Davis events either: the logs pipeline has no Davis event step.

### Metrics

- No OTel equivalent for `dt.kubernetes.cluster.readyz`, workload conditions,
  or `dt.kubernetes.pod.containers_desired`.
- Entity types, metric keys and units differ from Dynatrace's own Kubernetes
  monitoring: CPU is in cores rather than millicores, and monotonic sums need
  `rate()`.

### Deployment

- **Logs need a separately applied routing rule** that references the pipeline
  by `objectId` (see the Known issue at the top).
- **Two tokens:** a classic API token for metrics, a platform token for logs
  (`docs/TOKEN_WORKAROUND.md`).
- **One replica:** cluster-scoped collection pauses while the `dt-otelcol`
  Deployment restarts.

# dt-otelcol-k8s — Claude Working Instructions

## 1. Always commit after changes

After every config, code, or pipeline change — commit immediately before reporting the task done. Do not leave uncommitted changes.

Use a descriptive commit message that explains WHY (not just what).

## 2. Always verify metrics in Dynatrace after changes

After any change that affects metric collection or enrichment, verify in DT that both layers are correct:

### 2a. Raw OTel dimensions
Verify the metric carries the expected OTel semantic-convention attributes:
```dql
fetch metric.series, from:now()-10m
| filter metric.key == "<metric.key>"
| fields metric.key,
         k8s.cluster.uid, k8s.namespace.name, k8s.pod.uid, k8s.pod.name,
         k8s.container.name, k8s.node.name,
         k8s.workload.name, k8s.workload.kind
| limit 5
```
Check that none of the expected fields are null, and that workload names match the actual pod names (wrong workload names indicate the k8sattributes namespace-batch bug is active).

### 2b. Derived Smartscape entity IDs
Verify the OpenPipeline enrichment is firing and producing entity IDs:
```dql
fetch metric.series, from:now()-10m
| filter metric.key == "<metric.key>"
| fields metric.key,
         dt.smartscape.k8s_cluster,
         dt.smartscape.k8s_namespace,
         dt.smartscape.k8s_pod,
         dt.smartscape.container,
         dt.smartscape.k8s_deployment   -- whichever are relevant
| limit 5
```
Every `dt.smartscape.*` field relevant to the metric's entity scope must be non-null. A null value means the OpenPipeline enrichment step is not matching (check the matcher condition in the pipeline settings, and verify the idComponent fields are present on the metric).

### 2c. Entity properties
Verify the entity itself has correct properties (not just the metric):
```dql
smartscapeNodes K8S_POD   -- or CONTAINER etc.
| filter id == "<entity-id>"
| fields id, name, k8s.workload.name, k8s.workload.kind, k8s.namespace.name, k8s.container.name
```
If entity properties are wrong (e.g. workload.name shows a different service), it means the entity pipeline's k8sattributes enrichment is affected by the namespace-batch shared-resource bug — the entity properties will then pollute DQL queries that use entity-enriched dimensions.

## 3. ~~Known issue: k8sattributes namespace-batch bug~~ (RESOLVED)

**Status:** Fixed. `groupbyattrs/pod` processor inserted before `k8sattributes` in the topology pipeline (now `logs/entities`, where it still does the same job for pod and container entity events).

**Was:** `k8sobjects` pull mode and `k8s_cluster` receiver group all pods from the same namespace into one shared `ResourceLogs`. `transform/topology` wrote per-pod attributes (like `k8s.pod.uid`) to the *shared* resource, overwriting previous values. `k8sattributes` then read only the last-written pod UID and applied that pod's workload metadata to all records in the batch — resulting in every pod entity having the same wrong `k8s.workload.name`.

**Fix:** `groupbyattrs/pod` (with `keys: [k8s.pod.uid]`) splits the shared `ResourceLogs` into one per distinct `k8s.pod.uid` record-level attribute value before `k8sattributes` runs. Each pod now resolves its own workload metadata correctly.

**Note:** `k8s_cluster` receiver (metrics pipeline) already emits per-pod `ResourceMetrics` — the bug never affected metric data points, only the topology log pipeline.

## 4. Deployment notes

- Build: `make build` (OCB, produces `./dist/dtotelcol`)
- Image: `<your-registry>/dt-otelcol-k8s:<git-sha>`
- Push: `docker push <your-registry>/dt-otelcol-k8s:<sha>`
- Deploy: `make deploy K8S_CLUSTER_NAME=... K8S_CLUSTER_UID=... DT_ENDPOINT=https://<tenant>.live.dynatrace.com/api/v2/otlp COLLECTOR_IMAGE=<your-registry>/dt-otelcol-k8s:<sha> KUBECTL_FLAGS=--context <your-context>`
- Kind deploy (optional, for an isolated spike only): `make deploy-kind DT_ENDPOINT=...`
- Rollout check: `kubectl rollout status deployment/dt-otelcol daemonset/dt-otelcol-agent -n dt-otelcol`
- Deploy to and verify on your real cluster context only. A kind cluster is not needed.

## 5. OpenPipeline

All pipelines live in the extension under `extension/src/openpipeline/`. One
routing rule (`openpipeline/k8s-logs-routing.yaml`) is applied separately —
see "Why logs still need a routing rule" below.

Use the **`dt-extension-deploy` skill** to upload and activate. The dtctl
platform token is sufficient; no classic API token is needed except for the
one-time developer-CA upload.

Bump `EXT_VERSION` in the Makefile and `version:` in `extension/src/extension.yaml`
together — DT rejects a re-upload of an existing version.

### What ships

| File | `customId` | Scope |
|---|---|---|
| `logs.pipeline.json` | `k8s-otel-logs` | OTel entity-event mapping + Smartscape extraction (10 types) + `kubernetes.events` counter |

### Topology = OTel entity events

The collector sends topology as [OTel entity events](https://opentelemetry.io/docs/specs/otel/entities/entity-events/)
(`logs/entities`, stock components only — the custom `dtk8stopology` processor is gone):

* EventName `entity.state` / `entity.delete`; attributes `entity.type` (`k8s.<kind>`,
  `container`), `entity.id` (`{k8s.<kind>.uid: …}`, containers `{container.id: …}`),
  `entity.description` (names, pod phase/node, owner names, `k8s.object` = full
  object JSON without `managedFields`), `entity.report.interval` = 900.
* Sources: `k8s_objects` watch (changes; DELETED → `entity.delete`) + 15m pull
  (refresh) for namespaces/nodes/pods/services/workloads; `k8s_cluster`'s built-in
  entity events for **containers only** (OTTL can't fan a pod out into containers,
  and DT's built-in metrics enrichment creates no CONTAINER or K8S_POD nodes — it
  only attaches IDs). No init containers; digest-referenced images show as
  `sha256:<id>`.
* gen2 `/api/v2/otlp/v1/logs` stores map attributes as **JSON strings** and **drops
  EventName**. `map-otel-entity-events` (processing) parses them onto the flat
  `k8s.*` fields the extractors read; a state event is one with
  `entity.description`, a delete carries type + id only. It stands in for the
  platform's built-in mapping planned for the gen3 `/otlp/v1/logs` endpoint.
* Each `extract-*` processor only writes a node from records of its own
  `entity.type`; records of other types use the `ref-*` twin (`extractNode:
  false`) just to compute the ID for their edges. Without that gate, pod records
  overwrote Deployment/Node fields (their `k8s.object` held a Pod).

### Metrics: no extension pipeline

DT's built-in OTel metrics enrichment already attaches `dt.smartscape.*` IDs to
k8s metric data points. The extension used to ship its own metrics pipelines and
ingest source; they were removed in 1.3.0 as redundant.

### Entity IDs must match the built-in formula

The logs pipeline must hash the **same idComponent names** as the built-in
metrics enrichment, or metric IDs point at entities that don't exist. The
component *name* is part of the hash, not just the value:

* Workloads (deployment/statefulset/daemonset/replicaset): `k8s.cluster.uid`,
  `k8s.namespace.name`, **`k8s.workload.kind`**, **`k8s.workload.name`**, and
  the matcher is gated on `k8s.workload.kind == "<type>"`. Using
  `k8s.deployment.name` as the component (or dropping the kind) gives a
  different ID.
* Owner IDs for `is_part_of` edges to a different kind (pod/container → ReplicaSet,
  ReplicaSet → Deployment): the processing stage adds constant helper fields
  `k8s_otel.replicaset_kind` / `k8s_otel.deployment_kind`, and
  `enrich-k8s-replicaset-owner` / `enrich-k8s-deployment-owner` hash them in
  place of the record's own kind. They're ID inputs only; they stay on stored
  records because the storage stage only allows `bucketAssignment`/`noStorage`.
* Static pods (kube-proxy): `kubeletstats` reports the kubelet config-hash UID.
  `transform/static_pod_uid` (DaemonSet) drops it, so `k8sattributes` re-fills
  the API UID by name + namespace. Without that, pod/container IDs on those
  metrics point at entities that don't exist.
* CONTAINER: `k8s.cluster.uid`, `k8s.pod.uid`, `k8s.container.name`.
* Cluster/namespace/node/pod/service: component name == field name.

### Logs: routed by rule

Logs need `openpipeline/k8s-logs-routing.yaml`, applied with
`dtctl apply -f openpipeline/k8s-logs-routing.yaml --plain`. Its `pipelineId`
*is* an objectId and must be re-resolved if the extension is installed into a
different environment.

#### Why logs still need a routing rule

`dt.openpipeline.source` is assigned **server-side from the ingest path**. An
`extension`-type ingest source therefore only claims data delivered through the
extension execution path (EEC). This collector pushes straight to
`/api/v2/otlp/v1/logs`, so its logs arrive on the built-in OTLP source and must
be routed by rule.

This was verified the hard way — setting `dt.openpipeline.source` on logs to the
bare name, to the `extension:`-prefixed name, and adding
`dt.event.route_to_openpipeline: "true"` all left records in `logs:default`.
Do not re-add a logs ingest source expecting it to work; it installs cleanly and
silently never matches.

To diagnose routing, read `dt.openpipeline.pipelines` off an ingested record:
```dql
fetch logs, from:now()-5m | filter isNotNull(entity.type)
| summarize cnt=count(), by:{dt.openpipeline.pipelines}
```
`logs:k8s-otel-logs` means the rule is working; `logs:default` means it is not.

DT normalizes a logs-scope ingest source to `extension:<name>` on store — that is
cosmetic and true of every extension, not a bug.

### Spans

Span-based entity extraction is not currently shipped. The previous standalone
`k8s-spans-entity-extraction.yaml` was removed in the extension migration and is
recoverable from git history if it is reintroduced.

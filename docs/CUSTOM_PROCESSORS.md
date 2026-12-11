# Custom Processors

This page covers the custom OTel processors this collector shipped, alongside
the custom connector `alertingengine` (see the README): what each one adds or
added, what is lost without it, and the stock alternatives checked so far.
`dtk8seventsprocessor` has been replaced by stock components (section 2).

---

## Summary

| Processor | Pipeline | Adds | Lost without it | Stock alternative |
|---|---|---|---|---|
| `dtk8stopology` | `logs/topology` | One CONTAINER record per container, with image | Container nodes, their image and their edges | Build container nodes from container metrics (covers all but init containers) |
| ~~`dtk8seventsprocessor`~~ (removed) | `logs/events` | Event throttle; OOM-kill events | Cluster-wide event cap; OOM-kill events (dropped on purpose) | **In use:** `filter/k8sevents` + `log_dedup/k8sevents` |

---

## 1. `dtk8stopology` (`logs/topology` pipeline)

**What it does:**

1. **Container fan-out.** For each `K8S_POD` record it emits one `CONTAINER`
   record per `spec.containers[]` and `spec.initContainers[]` entry, carrying
   `k8s.container.name`, `k8s.container.image` (the spec string), pod UID and
   name, namespace, node, workload name and kind, and cluster UID.
2. **Workload-dims cache.** It remembers each pod's `k8s.workload.name/.kind`
   and fills them in when `k8sattributes` misses a pod during informer warm-up.
3. **Cluster record.** It emits one `K8S_CLUSTER` record per batch.

**Why not stock OTTL:** OTTL cannot turn one input record into N output records.

**Lost without it:**

- *Fan-out:* the logs pipeline's `extract-container` matcher requires
  `k8s.container.name`, and only the fanned-out records carry it. The topology
  pipeline would create no CONTAINER nodes, no `k8s.container.image`, and no
  container → pod / namespace / node / workload / ReplicaSet edges. Nothing else
  creates container nodes since extension 1.3.0 removed the metrics pipelines.
- *Cache:* for about one pull cycle (120 s) after a collector restart, some pods
  lack workload dims and their pod → workload edge.
- *Cluster record:* nothing. Every topology record carries `k8s.cluster.uid`,
  and `extract-k8s-cluster` fires on any of them.

### Stock alternative: container nodes from container metrics

The `k8s_cluster` receiver's `k8s.container.*` metrics already carry what a
container node needs. Checked on a GKE 1.36 test cluster (2026-12-11):

| Field / edge | On `k8s.container.*` metrics? | Notes |
|---|---|---|
| ID inputs: `k8s.cluster.uid`, `k8s.pod.uid`, `k8s.container.name` | ✅ | DT's built-in enrichment already sets `dt.smartscape.container` |
| Namespace, pod name, node, workload name/kind | ✅ | Workload dims from `k8sattributes` + `transform/workload_dims` |
| `container.id` | ✅ | Not on topology container nodes today |
| Image | `container.image.name` + `container.image.tag` | Split into two fields; see the digest caveat below |
| Edges to pod, namespace, node, deployment | ✅ | Built-in enrichment sets the target `dt.smartscape.*` IDs |
| Edge to ReplicaSet | ⚠️ | `dt.smartscape.k8s_replicaset` is null, but `k8s.replicaset.name` is present, so the existing `k8s_otel.replicaset_kind` helper works |

**Missing or worse than the fan-out:**

- **Init containers.** The receiver only reports `spec.containers`. On the test
  cluster, 25 of 150 container nodes had no container metric, most of them init
  containers (`token-broker-adc-init`, `config-init`, `csi-init`, …).
- **Containers not yet started** that also have no requests or limits produce
  no metric, so they get no node until they start.
- **Digest-referenced images.** The receiver parses the *status* image. For
  `kube-dns` this gave `container.image.name = "sha256"` and the digest as the
  tag. `k8sattributes` parses `spec.image` instead. Disable the receiver's
  `container.image.name/.tag` resource attributes and extract them with
  `k8sattributes`, which does not overwrite attributes that are already set.
- **Single image string.** Topology nodes have one `k8s.container.image`.
  Concatenate name and tag in OTTL if the node property should stay the same.

**Required work:** re-add an extension metrics pipeline (plus its ingest
source) with a CONTAINER `smartscapeNode` step (`extractNode: true`). It must
use the built-in idComponents `k8s.cluster.uid`, `k8s.pod.uid`,
`k8s.container.name`. The 1.2.0 version omitted the cluster UID and so produced
IDs that did not match.

---

## 2. `dtk8seventsprocessor` (removed): replaced by `filter` + `log_dedup`

**What it did:**

1. **Throttle.** Dropped `KUBERNETES_EVENT` records above 1000 per hour per
   (namespace, involved object, reason), and above 10000 per hour per cluster.
2. **OOM kills.** On each Pod `MODIFIED` watch record, emitted a
   `KUBERNETES_INFERRED_EVENT` ("Container OOM killed") for every container
   whose `lastState.terminated.reason == "OOMKilled"`. It never deduplicated:
   `lastState` stays `OOMKilled` until the next termination, so every later pod
   update re-sent the event (14 events for 5 OOM kills on a test cluster).
3. **Implicitly,** it dropped every record that was neither a mapped K8s Event
   nor a pod, such as `DELETED` watch records.

**What replaces it** (`logs/events` pipeline):

- `filter/k8sevents` drops every record without
  `event.provider == "KUBERNETES_EVENT"`, i.e. what `transform/k8sevents` did
  not map. This keeps the implicit drop from point 3.
- `log_dedup/k8sevents` batches repeats instead of throttling them (below).
- **OOM-kill events are dropped on purpose.** They are not needed. The `pods`
  watch in `k8s_objects/events` existed only for them and is gone too.

### `log_dedup/k8sevents`

`log_dedup` (contrib, alpha for logs, also in `otelcol-contrib`) collapses
matching records within an interval into one record. That record gets
`log_count`, `first_observed_timestamp` and `last_observed_timestamp`
attributes.

```yaml
log_dedup/k8sevents:
  interval: 5m
  conditions:
    - log.attributes["event.provider"] == "KUBERNETES_EVENT"
  include_fields:   # dedup key = the old throttle's key
    - attributes.k8s\.namespace\.name
    - attributes.dt\.kubernetes\.event\.involved_object\.name
    - attributes.dt\.kubernetes\.event\.reason
```

Behaviour (read from the v0.153.0 source):

- Records that match no condition pass through unchanged.
- `include_fields` only sets the dedup key; the kept record is not modified.
  Resource attributes and scope are part of the key as well.
- The **first** record of each interval is kept; later ones only increase
  `log_count`. `dt.kubernetes.event.count` and `.last_seen` therefore show the
  first update in the interval, not the last.
- Each key emits at most one record per interval: 12 per hour at `5m`, against
  up to 1000 per hour from the old throttle.

Differences from the old throttle: there is no cluster-wide cap (a storm across
many distinct objects still emits one record per object per interval), records
are delayed by up to one interval, and the processor is alpha.

The collector's `KUBERNETES_EVENT` records land in **`logs`**
(`logs:k8s-otel-logs`). The `KUBERNETES_EVENT` records in the `events` table come
from Dynatrace's own Kubernetes monitoring (`dt.openpipeline.source ==
"kubernetes_event"`), not from this collector. Because the dedup flushes on its
interval, a record's `timestamp` is the flush time; `first_observed_timestamp`
and `event.start` carry when it happened.

Measured on kind (2026-12-11, crash-looping test pod): 49 event updates in
10 minutes arrived as 10 records, e.g. one BackOff record with
`log_count = 13` per interval.

### If OOM-kill signals are wanted again

Tested on GKE 1.36 with a pod that OOM-killed itself 6 times (2026-12-11):

| Option | Result |
|---|---|
| `k8s_cluster` resource attribute `k8s.container.status.last_terminated_reason` (disabled by default) | **Works.** Empty until the first kill, then `OOMKilled`, while `k8s.container.restarts` rises. `container.id` is also a dimension, so every restart starts a new series: a DT-side alert must aggregate per container (pod UID + container name) and must not gap-fill the `OOMKilled` series with 0, or data gaps look like kills. |
| cAdvisor `container_oom_events_total` (via `prometheus/cadvisor`) | **Does not work.** Stayed 0 on every series, per container and per pod. |
| OTTL on pod watch records | **Not recommended.** No loop over `containerStatuses[]`, so one event per pod without a container name, and it re-fires like the old processor. |

---

## Capability tiers

| Capability | Stock only | + custom processors |
|---|---|---|
| Cluster / namespace / node / workload / service / pod entities, edges, `k8s.object` | ✅ OTTL + `k8sattributes` + OpenPipeline | ✅ same |
| Pod → top-level workload edges (RS→Deployment, Job→CronJob) | ✅ `k8sattributes` | ✅ same |
| Container nodes with image and edges | ❌ (✅ if built from metrics, minus init containers) | ✅ `dtk8stopology` |
| Workload dims during `k8sattributes` warm-up | ⚠️ gap of about one pull cycle | ✅ cache |
| K8s Events → `KUBERNETES_EVENT` Davis records | ✅ `transform/k8sevents` + `filter/k8sevents` | ✅ same |
| Event volume cap | ✅ `log_dedup` per key, no cluster cap | ✅ same (`dtk8seventsprocessor` removed) |
| OOM-kill events | ❌ dropped on purpose (see section 2 if wanted again) | ❌ same |

---

## What stock OTel already covers

All stateless field mapping that used to live in the custom processors now runs
in stock `transform` processors and `k8sattributes`:

| Capability | Component |
|---|---|
| Per-kind topology attrs (`k8s.topo.node.type`, `event.provider`, identity fields) | `transform/topology` |
| `k8s.object` (full K8s object JSON) | `transform/topology` — `String(body)` |
| Pod → top-level workload resolution | `k8sattributes` (same config as the metrics pipeline) |
| `k8s.workload.name/.kind` cascade | `transform/workload_dims` (log_statements) |
| K8s Event → Davis field mapping | `transform/k8sevents` |
| K8S_CLUSTER entity | OpenPipeline — fires on every record with `k8s.cluster.uid` |
| Namespace / node matchers | Name-based matchers in OpenPipeline |

Three older reasons for keeping custom code no longer apply:

1. **Heartbeat/TTL refresh.** Topology runs in pull mode every 120 s and
   re-lists every object each cycle, so entities refresh without it.
2. **Stateful UID cache.** Smartscape IDs key on cluster UID plus names, never
   on `k8s.namespace.uid` / `k8s.node.uid`.
3. **Two-level owner resolution.** `k8sattributes` resolves pod → RS →
   Deployment and pod → Job → CronJob, as it does for metrics.

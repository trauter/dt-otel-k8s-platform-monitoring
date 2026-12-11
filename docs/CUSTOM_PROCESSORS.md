# Custom Processors

This page covers the custom OTel processors this collector shipped, alongside
the custom connector `alertingengine` (see the README): what each one adds or
added, what is lost without it, and the stock alternatives checked so far.
`dtk8seventsprocessor` has been replaced by stock components (section 2).
`dtk8stopology` has been replaced by OTel entity events from stock components
(section 1).

---

## Summary

| Processor | Pipeline | Adds | Lost without it | Stock alternative |
|---|---|---|---|---|
| ~~`dtk8stopology`~~ (removed in 1.4.0) | `logs/topology` | One CONTAINER record per container, with image | Init-container nodes; spec image string for digest-referenced images | **In use:** `k8s_cluster` container entity events in `logs/entities` |
| ~~`dtk8seventsprocessor`~~ (removed) | `logs/events` | Event throttle; OOM-kill events | Cluster-wide event cap; OOM-kill events (dropped on purpose) | **In use:** `filter/k8sevents` + `log_dedup/k8sevents` |

---

## 1. `dtk8stopology` (removed in 1.4.0): replaced by OTel entity events

Topology now leaves the collector as OTel entity events built from stock
components only (`logs/entities`, see `docs/ARCHITECTURE.md`). What the
processor did, and what does that job now:

| It did | Now |
|---|---|
| **Container fan-out:** one `CONTAINER` record per `spec.containers[]` and `spec.initContainers[]` entry, with the spec image string | `k8s_cluster`'s built-in container entity events. `filter/container_entities` keeps only those; `transform/entity_events` renames them to the spec format. |
| **Workload-dims cache** for pods `k8sattributes` missed during informer warm-up | Dropped. See the gap below. |
| **Cluster record,** one per batch | Dropped. `extract-k8s-cluster` fires on every record that carries `k8s.cluster.uid`. |

**Why `k8s_cluster` and not OTTL:** OTTL cannot turn one pod record into N
container records. DT's built-in metrics enrichment does not fill the gap
either: it puts `dt.smartscape.container` IDs on container metrics but creates
no `CONTAINER` nodes (checked on a kind cluster that ran only this collector).

**Lost compared with the fan-out:**

- **Init containers.** `k8s_cluster` reports only `spec.containers`. On a GKE
  test cluster, 25 of 150 container nodes were init containers
  (`token-broker-adc-init`, `config-init`, `csi-init`, …).
- **Containers that have not started** have no `container.id` yet.
  `filter/container_entities` drops them until they start.
- **Digest-referenced images.** The receiver parses the *status* image, so
  `kube-dns` shows `k8s.container.image = sha256:<digest>` instead of the spec
  image string.
- **Container deletes.** A `k8s_cluster` delete event carries only
  `container.id`. The Smartscape ID hashes the pod UID and container name, so
  the delete cannot be mapped. The node ends when state events stop refreshing
  it.
- **Warm-up gap.** Pods that `k8sattributes` has not synced yet when the first
  pull runs carry no owner names. They get them on their next change or the
  next 15 m pull. `wait_for_metadata: true` on `k8sattributes` would close the
  gap (not enabled).

**Alternative not taken:** building container nodes from `k8s.container.*`
metrics. That needs an extension metrics pipeline again, and it has the same
gaps for init containers and digest images.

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
| Container nodes with image and edges | ✅ `k8s_cluster` entity events, minus init containers | ✅ same (`dtk8stopology` removed) |
| Workload dims during `k8sattributes` warm-up | ⚠️ gap until the next change or 15 m pull | ⚠️ same (cache removed with `dtk8stopology`) |
| K8s Events → `KUBERNETES_EVENT` Davis records | ✅ `transform/k8sevents` + `filter/k8sevents` | ✅ same |
| Event volume cap | ✅ `log_dedup` per key, no cluster cap | ✅ same (`dtk8seventsprocessor` removed) |
| OOM-kill events | ❌ dropped on purpose (see section 2 if wanted again) | ❌ same |

---

## What stock OTel already covers

All stateless field mapping that used to live in the custom processors now runs
in stock `transform` processors and `k8sattributes`:

| Capability | Component |
|---|---|
| Entity events (`entity.type`, `entity.id`, `entity.description`, event name) | `transform/entity_events` |
| `k8s.object` (full K8s object JSON, no `managedFields`) | `transform/entity_events` — `String(body)` |
| Container entities | `k8s_cluster` entity events + `filter/container_entities` |
| Pod → top-level workload resolution | `k8sattributes` (same config as the metrics pipeline) + `transform/entity_workload` |
| `k8s.workload.name/.kind` cascade | DT side: `map-otel-entity-events` in the logs pipeline |
| K8s Event → Davis field mapping | `transform/k8sevents` |
| K8S_CLUSTER entity | OpenPipeline — fires on every record with `k8s.cluster.uid` |
| Namespace / node matchers | Name-based matchers in OpenPipeline |

Three older reasons for keeping custom code no longer apply:

1. **Heartbeat/TTL refresh.** `k8s_objects/entities_pull` re-lists every
   object every 15 m, and `k8s_cluster` re-emits container state on each 15 m
   resync, so entities refresh without it. A 15 min gap between updates keeps
   a node's Smartscape lifetime continuous (checked on kind, 2026-12-11).
2. **Stateful UID cache.** Smartscape IDs key on cluster UID plus names, never
   on `k8s.namespace.uid` / `k8s.node.uid`.
3. **Two-level owner resolution.** `k8sattributes` resolves pod → RS →
   Deployment and pod → Job → CronJob, as it does for metrics.

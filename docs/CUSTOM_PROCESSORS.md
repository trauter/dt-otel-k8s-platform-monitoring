# Custom Processors

This page covers the custom OTel processors this collector shipped, alongside
the custom connector `alertingengine` (see the README): what each one adds or
added, what is lost without it, and the stock alternatives checked so far.
`dtk8stopology` has been replaced by OTel entity events from stock components
(section 1).

---

## Summary

| Processor | Pipeline | Adds | Lost without it | Stock alternative |
|---|---|---|---|---|
| ~~`dtk8stopology`~~ (removed in 1.4.0) | `logs/topology` | One CONTAINER record per container, with image | Init-container nodes; spec image string for digest-referenced images | **In use:** `k8s_cluster` container entity events in `logs/entities` |
| `dtk8seventsprocessor` | `logs/events` | Event throttle; OOM-kill events | Cap on K8s event volume; all OOM-kill events | `log_dedup` for events; OOM metric + DT-side alert |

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

## 2. `dtk8seventsprocessor` (`logs/events` pipeline)

**What it does:**

1. **Throttle.** Drops `KUBERNETES_EVENT` records above 1000 per hour per
   (namespace, involved object, reason), and above 10000 per hour per cluster.
2. **OOM kills.** On each Pod `MODIFIED` watch record, emits a
   `KUBERNETES_INFERRED_EVENT` ("Container OOM killed") for every container
   whose `lastState.terminated.reason == "OOMKilled"`.

**Known issue:** OOM events are not deduplicated. `lastState` stays
`OOMKilled` until the container terminates again, so every later update to
that pod (readiness flips, other containers restarting) emits the event again.
OOM events also bypass the throttle.

**Why not stock OTTL:** the throttle needs counters that persist across
batches. The OOM fan-out needs a loop over `containerStatuses[]` and emits new
records. OTTL can do neither.

**Lost without it:**

- *Throttle:* event storms pass uncapped. Events still flow, because
  `transform/k8sevents` does all the field mapping.
- *OOM:* all OOM-kill events. Kubernetes records a container OOM kill only in
  pod status, not as an Event.

### Stock alternative: batch events with `log_dedup`

The `log_dedup` processor (contrib, alpha for logs, included in
`otelcol-contrib`, not yet in `builder-config.yaml`) collapses matching records
within an interval into one record. That record gets `log_count`,
`first_observed_timestamp` and `last_observed_timestamp` attributes.

```yaml
log_dedup/k8sevents:
  interval: 5m
  conditions:
    - log.attributes["event.provider"] == "KUBERNETES_EVENT"
  include_fields:   # dedup key = the throttle's key
    - attributes.k8s\.namespace\.name
    - attributes.dt\.kubernetes\.event\.involved_object\.name
    - attributes.dt\.kubernetes\.event\.reason
```

Behaviour (read from the v0.153.0 source):

- Records that match no condition pass through unchanged, so the pod records
  used for OOM detection are unaffected.
- `include_fields` only sets the dedup key; the kept record is not modified.
  Resource attributes and scope are part of the key as well.
- The **first** record of each interval is kept; later ones only increase
  `log_count`. `dt.kubernetes.event.count` and `.last_seen` therefore show the
  first update in the interval, not the last.
- Each key emits at most one record per interval: 12 per hour at `5m`, against
  1000 per hour from the throttle today.

Differences from the custom throttle: there is no cluster-wide cap (a storm
across many distinct objects still emits one record per object per interval),
records are delayed by up to one interval, and the processor is alpha.

### Stock alternative: OOM kills

| Option | How | Status |
|---|---|---|
| `k8s_cluster` last terminated reason | Enable the resource attribute `k8s.container.status.last_terminated_reason`; alert in DT when `k8s.container.restarts` rises with reason `OOMKilled` | Attribute exists in receiver v0.153.0 (disabled by default); not tried |
| cAdvisor OOM counter | Add `container_oom_events_total` to the `prometheus/cadvisor` keep regex (DaemonSet); `cumulativetodelta` is already in that pipeline; alert in DT on `> 0` | Exposed by the kubelet on GKE 1.36 (checked). Not verified that a real OOM kill shows up: the killed container's cgroup is replaced, so its series may vanish before the increment is scraped |
| OTTL on pod watch records | Match `OOMKilled` in `String(...containerStatuses)` and tag the record | Not recommended: one event per pod with no container name, and it re-fires like the custom processor |

Caveat for the `k8s_cluster` option: a resource attribute becomes a metric
dimension. The first OOM therefore opens a new series (`reason = OOMKilled`)
whose restart count is already raised. An alert that looks only at the increase
within one series misses that first OOM. It must compare restarts per container
across reasons, or fire when an `OOMKilled` series appears.

Both metric options yield a Davis event from a DT-side alert, not a
`KUBERNETES_INFERRED_EVENT` log record from the collector.

---

## Capability tiers

| Capability | Stock only | + custom processors |
|---|---|---|
| Cluster / namespace / node / workload / service / pod entities, edges, `k8s.object` | ✅ OTTL + `k8sattributes` + OpenPipeline | ✅ same |
| Pod → top-level workload edges (RS→Deployment, Job→CronJob) | ✅ `k8sattributes` | ✅ same |
| Container nodes with image and edges | ✅ `k8s_cluster` entity events, minus init containers | ✅ same (`dtk8stopology` removed) |
| Workload dims during `k8sattributes` warm-up | ⚠️ gap until the next change or 15 m pull | ⚠️ same (cache removed with `dtk8stopology`) |
| K8s Events → `KUBERNETES_EVENT` Davis records | ✅ `transform/k8sevents` | ✅ same |
| Event volume cap | ⚠️ `log_dedup` per key, no cluster cap | ✅ per entity + per cluster |
| OOM-kill events | ❌ (metric + DT-side alert possible) | ✅ (re-fires, see known issue) |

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

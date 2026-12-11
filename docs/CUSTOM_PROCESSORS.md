# Custom Processors

Two custom OTel processors ship with this collector, alongside one custom
connector (`alertingengine`, see the README). The stock-OTel pipelines still run
without the processors, but each processor adds data that no stock component
produces. This page lists what each one adds, what is lost without it, and the
stock alternatives checked so far.

---

## Summary

| Processor | Pipeline | Adds | Lost without it | Stock alternative |
|---|---|---|---|---|
| `dtk8stopology` | `logs/topology` | One CONTAINER record per container, with image | Container nodes, their image and their edges | Build container nodes from container metrics (covers all but init containers) |
| `dtk8seventsprocessor` | `logs/events` | Event throttle; OOM-kill events | Cap on K8s event volume; all OOM-kill events | `log_dedup` for events; OOM metric + DT-side alert |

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
| Container nodes with image and edges | ❌ (✅ if built from metrics, minus init containers) | ✅ `dtk8stopology` |
| Workload dims during `k8sattributes` warm-up | ⚠️ gap of about one pull cycle | ✅ cache |
| K8s Events → `KUBERNETES_EVENT` Davis records | ✅ `transform/k8sevents` | ✅ same |
| Event volume cap | ⚠️ `log_dedup` per key, no cluster cap | ✅ per entity + per cluster |
| OOM-kill events | ❌ (metric + DT-side alert possible) | ✅ (re-fires, see known issue) |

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

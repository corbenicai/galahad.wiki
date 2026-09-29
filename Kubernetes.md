<!-- Copyright (c) 2026 Corbenic AI - Sietse Schelpe. All rights reserved. -->
# Running on Kubernetes

**Probes, metrics, an off switch, and the storage choice that silently makes
every read about 17 times slower.**

| | |
|---|---|
| **What you set up** | a local disk volume for the store, the Galahad settings, three health probes, and a metrics scrape |
| **Needs** | a vLLM or SGLang image with the Galahad package installed, and a licence ([Install](Install)) |

***

## In plain words

On Kubernetes, things restart all the time: deploys, autoscaling, spot
reclaims, node drains. Several times a day, by design.

That makes lasting memory worth much more here than on a single server. On
Kubernetes, the platform restarts things **for** you.

### Example

A rollout replaces every pod at lunchtime. Without Galahad, every pod starts
empty and the next hour is slow for everyone. With Galahad, the new pods read
the same memory the old ones built.

***

## Storage: the choice that matters most

**Kubernetes' default storage is usually network storage. It is about 17 times
slower, and nothing tells you.**

| | |
|---|---|
| local disk, one large block | **44 ms** |
| network volume, same block | **780 ms** |

The pod is healthy, the cache works, everything looks correct, and every read
costs far more than it should. Galahad prints a storage warning at startup, and
the `merlin_storage_class` metric shows the class (see [Metrics](#metrics)).

Two more storage choices that lose the cache:

| Trap | What happens |
|---|---|
| `emptyDir` | **erases the cache on every restart**, which defeats the whole point |
| NVMe that lives only as long as the pod | fast, and looks local, but is **wiped on every restart** |

**What to do:** give the store a local disk that outlives the pod, for example a
Kubernetes local PersistentVolume on the node's NVMe:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: galahad-local-nvme
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: galahad-local-nvme-node1
spec:
  capacity:
    storage: 340Gi                 # must not be larger than the disk
  accessModes: [ReadWriteOnce]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: galahad-local-nvme
  local:
    path: /mnt/disks/galahad-nvme
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values: ["<your-node-name>"]
```

**Size the claim to the disk.** A claim larger than the local disk never binds:
the pod stays `Pending`, while the same size on network storage works at once.
That makes local disk look broken when it is not.

Mount the volume and point Galahad at it:

```yaml
env:
  - name: GALAHAD_CACHE_DIR
    value: /data/galahad
  - name: GALAHAD_TENANCY
    value: single                  # or multi, when pods serve different customers
  - name: GALAHAD_LICENCE_FILE
    value: /etc/galahad/licence.lic
volumeMounts:
  - name: galahad-store
    mountPath: /data/galahad
```

`GALAHAD_TENANCY` accepts only `single` or `multi`. Any other value is refused
with an error, so a typo cannot silently turn the cache off.

***

## The probes

With vLLM, the Galahad connector serves three health endpoints on port `8081`
(set `GALAHAD_HEALTH_PORT` to change it):

| Path | Use it for | What it checks |
|---|---|---|
| `/health/started` | `startupProbe` | startup has finished, including reading the store's index |
| `/health/ready` | `readinessProbe` | the server can serve. Stays ready with a degraded cache |
| `/health/live` | `livenessProbe` | the server process is alive. **Does not check the cache** |

```yaml
ports:
  - { name: health,  containerPort: 8081 }
  - { name: metrics, containerPort: 9090 }
startupProbe:
  httpGet: { path: /health/started, port: health }
  periodSeconds: 5
  failureThreshold: 60           # a large store takes longer to read at startup
readinessProbe:
  httpGet: { path: /health/ready, port: health }
  periodSeconds: 10
livenessProbe:
  httpGet: { path: /health/live, port: health }
  periodSeconds: 20
  failureThreshold: 3
```

**Liveness leaves the cache out on purpose.** If the cache is unavailable, the
pod is degraded, not dead. Killing it would turn a slow server into no server.

**Give the startup probe enough time.** A pod that holds a large store needs
longer to read its index at startup. If the startup probe gives up too early,
the pod is killed while it is still warming, and it looks like a crash loop.

***

## `GALAHAD_DISABLED=1`: the off switch

```yaml
env:
  - name: GALAHAD_DISABLED
    value: "1"
```

With this set, Galahad does not start, and the server serves normally without
memory. A bad storage class or a block folder it cannot write to **cannot put
your pod into a crash loop**. An empty value or `0` means Galahad is on.

**Why it exists:** an operator at 3 a.m. needs a way to turn Galahad off without
rebuilding an image.

***

## Shutdown

On shutdown, Galahad writes its last records to disk. This is fast: well under
one second, even at a million records. The Kubernetes default of
`terminationGracePeriodSeconds: 30` is plenty.

Saved memory is already on disk, so a pod that is killed hard does not lose it.

***

## Metrics

With vLLM, the Galahad connector serves Prometheus metrics at `/metrics` on port
`9090` (set `GALAHAD_METRICS_PORT` to change it). It needs no
`prometheus_client` library, so it adds nothing to your image.

Metric names start with `merlin_` for historical reasons. The ones to watch:

| Metric | What it tells you |
|---|---|
| `merlin_backend_attached` | `1` Galahad is attached. `0` it is installed but doing nothing |
| `merlin_storage_class` | the storage class of the block folder, as a `class` label. Anything but `local` is much slower |
| `merlin_store_durable` | `1` the store survived on this node. `0` it was **wiped** (pod-lifetime storage). `-1` unknown, for example a new volume or a pod on a new node |
| `merlin_hits_total` · `merlin_misses_total` | memory found and not found |
| `merlin_write_failures_total` | saves that failed |

**Alert on `merlin_store_durable == 0`, not on `!= 1`.** A pod on a new volume
correctly reports `-1`, so an alert on `!= 1` fires on normal rollouts.

To turn the health and metrics endpoints off, set `GALAHAD_OBSERVABILITY=0`.

***

## Not available in this release

| | |
|---|---|
| **Ray Serve support** | not available. vLLM and SGLang are the supported paths |
| **Autoscaling, including scale to zero** | not available |
| **Published multi-node rollout figures** | not published. Rollout behaviour depends on your storage, node count and model size. Measure it on your own cluster, or ask us for a measurement |

***

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| everything works but is slow | network storage | use a local disk volume; check the startup warning and `merlin_storage_class` |
| cache empty after every restart | `emptyDir`, or NVMe that lives only as long as the pod | both are wiped on restart; use a local PersistentVolume |
| volume claim stays `Pending` | the claim is larger than the local disk | make the claim smaller than the disk |
| pod crash loops at startup | bad storage class, or a block folder it cannot write to | set `GALAHAD_DISABLED=1` to keep serving, then fix storage |
| pod killed while warming up | startup probe gives up too early | raise the startup probe's `failureThreshold` |
| liveness flapping | you added the cache to the liveness probe | do not; degraded is not dead |

***

## Related

* [Install](Install) · [vLLM Connector](vLLM-Connector) · [SGLang Backend](SGLang-Backend)
* [Tenant Isolation](Tenant-Isolation): if pods serve different customers
* [Performance](Performance)

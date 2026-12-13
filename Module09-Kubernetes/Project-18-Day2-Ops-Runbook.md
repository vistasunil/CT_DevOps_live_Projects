<div align="center">
<img src=https://static.wixstatic.com/media/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png/v1/fit/w_2500,h_1330,al_c/1c706c_a5df0ad56f894928bf858a74ba744b32~mv2.png width="400" height="200">
 </div>

# <div align="center"> Project 18 — Day-2 Operations Runbook: Rolling Updates, Probes, Scaling, Incidents </p>

# <div align="center"> DevOps Instructor-led Training </div>

# <div align="right"> $`\textcolor{brown}{\text{Contact us: }}`$  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; </div>

<div align="right"> T O A C C E L E R A T E Y O U R C A R E E R G R O W T H </div>

### <div align="right"> For questions and more details: </div>

<div align="right"> <img src=https://w7.pngwing.com/pngs/759/922/png-transparent-telephone-logo-iphone-telephone-call-smartphone-phone-electronics-text-trademark-thumbnail.png width="20" height="20"> +91 98712 72900 </div>

<div align="right"> <img src=https://pbs.twimg.com/profile_images/1450734615946219520/jmBHQRRa_400x400.jpg width="20" height="20"> https://www.thecloudtrain.com </div>

<div align="right"> <img src=https://icons.iconarchive.com/icons/martz90/circle/512/email-icon.png width="20" height="20"> support@thecloudtrain.com </div>

<div align="right"> <img src=https://png.pngtree.com/png-vector/20221018/ourmid/pngtree-whatsapp-icon-png-image_6315990.png width="20" height="20"> +91 98712 72900 </div>

#
</br>

## $`\textcolor{red}{\text{NOTE: USE UBUNTU 26.04 LTS VIRTUAL MACHINES FOR ALL THE LABS}}`$

# Project 18 — Day-2 Operations Runbook: Rolling Updates, Probes, Scaling, Incidents

| | |
|---|---|
| **Module** | 9 — Kubernetes |
| **Level** | L3 — Senior |
| **Role you play** | Platform SRE responsible for the cluster after go-live |
| **Scope** | `2-Kubernetes-deployment.md`, `3-Kubernetes-services.md`, `5-Kubernetes-dashboard.md` + Project 17 cluster |

---

## 1. Business problem

The cluster is live (Project 17) and the first incidents have arrived:

* a deployment rolled out a broken image and took the service down for 20 minutes,
* traffic spikes cause timeouts because replica counts are set by hand,
* a pod that was "Running" was actually dead and kept receiving traffic,
* nobody knows what to check first at 2 am.

Produce the **Day-2 operations runbook**: safe rolling updates with instant rollback, correct
health probes, automated scaling, graceful shutdown, resource governance, and a documented
incident triage procedure — all proven by drills.

## 2. Objectives

1. Configure zero-downtime rolling updates and demonstrate `rollout undo`.
2. Add liveness, readiness and startup probes and prove each one's distinct job.
3. Install metrics-server and configure a HorizontalPodAutoscaler; prove it scales.
4. Protect availability with PodDisruptionBudgets and graceful termination.
5. Apply namespace quotas/limits.
6. Install the Kubernetes Dashboard for read-only visibility.
7. Write and rehearse an incident triage runbook.

## 3. Scope

**In scope:** `rollout status/history/undo/restart`, `strategy.rollingUpdate`
(`maxSurge`/`maxUnavailable`), `minReadySeconds`, `revisionHistoryLimit`, probes,
`terminationGracePeriodSeconds`, `preStop`, metrics-server v0.8.0, HPA (`autoscaling/v2`),
PDB, ResourceQuota, LimitRange, `kubectl top/describe/logs/events/exec/port-forward/debug`,
Dashboard 7.x.

**Out of scope:** Prometheus/Grafana alerting (Module 10), CI/CD triggering (Module 8),
cluster upgrades, StatefulSets/storage.

---

## 4. Standard Operating Procedure (SOP)

> **SOP ID:** SRE-SOP-018 · **Title:** Kubernetes day-2 operations and incident response

### 4.1 Change (rollout) procedure

| # | Step |
|---|---|
| 1 | Confirm the image tag exists and came from a green CI build |
| 2 | Record the current revision: `kubectl rollout history deploy/<name>` |
| 3 | Apply the change (`kubectl apply`, never `kubectl edit` in production) |
| 4 | Watch: `kubectl rollout status deploy/<name> --timeout=5m` |
| 5 | If the status times out or errors → `kubectl rollout undo` immediately |
| 6 | Verify endpoints and a real request path after the rollout |
| 7 | Record the outcome in the change ticket |

### 4.2 Probe design rules

| Probe | Question it answers | Failure action | Rule |
|---|---|---|---|
| **startup** | "Has the app finished booting?" | Restart the container | Use for slow starters; disables the others until it passes |
| **readiness** | "Can this pod serve traffic *right now*?" | Remove from Service endpoints | Must check **dependencies** (DB, cache) |
| **liveness** | "Is this process wedged beyond recovery?" | Restart the container | Must be **cheap and local**; never check dependencies |

> Putting a dependency check in liveness causes a cluster-wide restart storm when the dependency
> blips. This is the most common probe mistake in production.

### 4.3 Scaling policy

| Signal | Action |
|---|---|
| CPU sustained > 70 % | HPA scales out |
| CPU sustained < 70 % for the stabilisation window | HPA scales in (slowly) |
| Known event (sale, campaign) | Pre-scale `minReplicas` manually, in advance |
| Pods Pending after scale-out | Cluster is out of capacity → add a node |

Never let an HPA and a manual `kubectl scale` fight: once an HPA owns a Deployment, replicas are
managed by the HPA.

### 4.4 Incident triage order (the 2 am list)

```mermaid
flowchart TD
    A[Alert: service degraded] --> B{kubectl get pods -n ns}
    B -- "Pending" --> C[describe pod → scheduling/resources/taints]
    B -- "ImagePullBackOff" --> D[describe pod → tag / registry creds]
    B -- "CrashLoopBackOff" --> E["logs --previous → app error or bad probe"]
    B -- "Running but failing" --> F{Endpoints present?}
    F -- no --> G[Readiness failing or selector mismatch]
    F -- yes --> H{Ingress / Service path?}
    H -- "503" --> G
    H -- "ok" --> I[kubectl top → resource saturation]
    I --> J{Recent rollout?}
    J -- yes --> K[rollout undo - restore service FIRST]
    J -- no --> L[Node health: get nodes, describe node, events]
```

**Golden rule: restore service first, investigate second.** `rollout undo` is the fastest
mitigation for any post-deployment incident.

### 4.5 Evidence to capture before mitigating
`kubectl -n <ns> get pods -o wide`, `describe pod`, `logs --previous`,
`get events --sort-by=.lastTimestamp`, `kubectl top pods`. Capture, then fix.

---

## 5. Hands-on implementation

# Project 18: Kubernetes Day-2 Operations Runbook (Portable, No Ingress Controller)

**Module:** 9 - Kubernetes  
**Level:** L3 - Senior  
**Role:** Platform SRE  
**Platforms:** EKS, GKE, AKS, RKE2, kind, minikube, and conformant Kubernetes clusters  
**Prerequisites:** `kubectl` access with permissions to create namespace-scoped resources. Cluster-admin access is only needed for optional metrics-server installation.  
**Ingress controller:** Not required. **Cloud load balancer:** Not required.

> This is a portable, self-contained adaptation of the Project 18 exercise. It uses a ClusterIP Service and an in-cluster client instead of an ingress-nginx controller, public node IP, or NodePort. The workload image is NGINX as an ordinary application container; **it is not the NGINX Ingress Controller**. For production use, replace the demonstration image and probes with those of your application.

### 5.1. Learning objectives

1. Roll out and roll back a Deployment safely.
2. Understand startup, readiness, and liveness probes.
3. Measure client-visible failures during a rolling update, independently of any ingress controller.
4. Configure CPU-based HPA when metrics are available.
5. Configure a PodDisruptionBudget, graceful shutdown, quotas, and limits.
6. Triage common incidents using `kubectl`.
7. Clean up all exercise resources.

### 5.2. Architecture

```text
Operator terminal                  Kubernetes cluster (any provider)
      |                                        |
      | kubectl port-forward (optional)        |
      +------------------------------------> Service shop/api (ClusterIP:80)
                                               |
In-cluster curl Job/Pod ----------------------> | --> Deployment api (4 pods, port 80)
                                               |        readiness/startup/liveness
                                               |
                                    HPA --> Deployment (if metrics API works)
```

All validation traffic goes through the Kubernetes Service. No ingress, Gateway API controller, cloud load balancer, node public IP, DNS record, or provider-specific annotation is required.

### 5.3. Preflight

```bash
kubectl config current-context
kubectl get nodes
kubectl auth can-i create deployments -n default
kubectl get --raw /apis/metrics.k8s.io/v1beta1/nodes >/dev/null && echo 'Metrics API available' || echo 'Metrics API unavailable: HPA lab optional until installed'
mkdir -p ops
kubectl create namespace shop --dry-run=client -o yaml | kubectl apply -f -
```

> Ensure you are on a disposable/training cluster or have approval to create resources. `shop` is a dedicated exercise namespace. On clusters with restricted Pod Security Admission, use an approved image and adjust security settings as necessary.

### 5.4. Baseline application and ClusterIP Service

Create both manifests without shell variable expansion:

```bash
cat <<'EOF_MANIFEST' > ops/api.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: shop
  annotations:
    kubernetes.io/change-cause: "baseline nginx:1.29"
spec:
  replicas: 4
  revisionHistoryLimit: 10
  minReadySeconds: 10
  progressDeadlineSeconds: 300
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      terminationGracePeriodSeconds: 45
      containers:
      - name: api
        image: nginx:1.29
        ports:
        - name: http
          containerPort: 80
        startupProbe:
          httpGet:
            path: /
            port: http
          periodSeconds: 2
          failureThreshold: 30
        readinessProbe:
          httpGet:
            path: /
            port: http
          periodSeconds: 5
          timeoutSeconds: 2
          failureThreshold: 2
        livenessProbe:
          httpGet:
            path: /
            port: http
          periodSeconds: 10
          timeoutSeconds: 2
          failureThreshold: 3
        lifecycle:
          preStop:
            exec:
              command: ["/bin/sh", "-c", "sleep 10; nginx -s quit"]
        resources:
          requests:
            cpu: 100m
            memory: 64Mi
          limits:
            cpu: 300m
            memory: 192Mi
        securityContext:
          allowPrivilegeEscalation: false
---
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: shop
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
  - name: http
    port: 80
    targetPort: http
EOF_MANIFEST

kubectl apply -f ops/api.yaml
kubectl -n shop rollout status deployment/api --timeout=5m
kubectl -n shop get deployment,service,pods -o wide
kubectl -n shop get endpointslices -l kubernetes.io/service-name=api
```

**Probe roles:** startup protects slow initialization; readiness removes unhealthy pods from Service traffic; liveness restarts a wedged container. Avoid checking transient external dependencies in liveness. The simple `/` path is only a demo endpoint.

### 5.5. Drill A: rolling update with continuous Service traffic

**Terminal 1: create a persistent in-cluster test client.** The client needs outbound access to the `shop/api` Service and access to pull the public curl image. If a NetworkPolicy blocks it, allow the client-to-Service traffic first.

```bash
kubectl -n shop run traffic-client --image=curlimages/curl:8.12.1 --restart=Never \
  --command -- sh -c 'sleep 86400'
kubectl -n shop wait --for=condition=Ready pod/traffic-client --timeout=120s
```

Run the request loop **inside** the cluster, so the test is independent of your laptop, public IPs, ingress, and port-forward reconnects:

```bash
kubectl -n shop exec -it traffic-client -- sh -c '
  ok=0; fail=0
  while true; do
    code=$(curl -sS -o /dev/null -w "%{http_code}" --max-time 3 http://api.shop.svc.cluster.local/ 2>/dev/null) || code=000
    if [ "$code" = 200 ]; then ok=$((ok+1)); else fail=$((fail+1)); fi
    printf "OK=%s FAIL=%s last_http=%s\n" "$ok" "$fail" "$code"
    sleep 0.2
  done'
```

**Terminal 2: trigger a rolling update** (a Deployment template annotation changes the revision without relying on an additional image tag):

```bash
kubectl -n shop annotate deployment/api kubernetes.io/change-cause='drill A: rolling restart' --overwrite
kubectl -n shop rollout restart deployment/api
kubectl -n shop rollout status deployment/api --timeout=5m
kubectl -n shop rollout history deployment/api
kubectl -n shop get pods -l app=api -w
```

The goal is zero failed requests under normal cluster capacity and networking conditions, **not a guarantee**. `maxUnavailable: 0` does not protect against node loss, resource exhaustion, or broken applications. Stop the loop with Ctrl+C and record the observed failure count.

#### Optional: test from your local CloudShell/terminal

```bash
kubectl -n shop port-forward service/api 8080:80
```

In another terminal:

```bash
curl -i http://127.0.0.1:8080/
```

Port-forward is for interactive testing, not a production traffic path or reliable zero-downtime measurement: the connection can drop when the selected backend pod is replaced.

### 5.6. Drill B: broken image and rollback

```bash
kubectl -n shop set image deployment/api api=nginx:does-not-exist
kubectl -n shop rollout status deployment/api --timeout=90s || true
kubectl -n shop get pods
kubectl -n shop describe deployment api
kubectl -n shop rollout history deployment/api
kubectl -n shop rollout undo deployment/api
kubectl -n shop rollout status deployment/api --timeout=5m
kubectl -n shop get pods -l app=api
```

**Expected:** New pods show `ErrImagePull` or `ImagePullBackOff`; existing Ready replicas continue serving if capacity allows; rollback restores the previous pod template. Do not interpret a timed-out rollout as automatic rollback: the operator explicitly runs `rollout undo`.

### 5.7. Drill C: probe behavior

```bash
kubectl -n shop describe deployment api
kubectl -n shop get pods -l app=api -o wide
kubectl -n shop get endpointslices -l kubernetes.io/service-name=api -o yaml
kubectl -n shop get events --sort-by=.lastTimestamp
```

To safely demonstrate a failing readiness probe, temporarily change the readiness path to a nonexistent endpoint and restore it afterward:

```bash
kubectl -n shop patch deployment api --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/missing-readiness"}]'
kubectl -n shop rollout status deployment/api --timeout=60s || true
kubectl -n shop get pods -l app=api
kubectl -n shop get endpointslices -l kubernetes.io/service-name=api
kubectl -n shop patch deployment api --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/"}]'
kubectl -n shop rollout status deployment/api --timeout=5m
```

Readiness failures prevent newly created pods from joining Service endpoints; the old Ready replicas remain until the update can proceed. Do not use this drill on a production workload.

### 5.8. HPA and metrics

Check metrics first:

```bash
kubectl top nodes
kubectl -n shop top pods
```

If these fail, **do not blindly install another metrics-server**. EKS, GKE, AKS, and self-managed clusters may use different supported installation and security settings. Ask the cluster administrator to enable the Kubernetes resource metrics API (`metrics.k8s.io`) using the platform-supported method. The rest of this runbook works without HPA.

Once metrics work, apply the HPA:

```bash
cat <<'EOF_HPA' > ops/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
  namespace: shop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 4
  maxReplicas: 8
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
EOF_HPA
kubectl apply -f ops/hpa.yaml
kubectl -n shop get hpa -w
```

NGINX serving an empty page may not generate enough CPU to trigger scaling. To demonstrate HPA reliably, use a **separate CPU-intensive test workload** with appropriate CPU requests, or deploy a load-generating application. Do not promise that HTTP request volume alone will trigger this CPU-based HPA. HPA requires spare node capacity to schedule additional replicas. While HPA is active, do not manually manage the Deployment replica count.

### 5.9. PodDisruptionBudget and graceful termination

```bash
cat <<'EOF_PDB' > ops/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
  namespace: shop
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: api
EOF_PDB
kubectl apply -f ops/pdb.yaml
kubectl -n shop get pdb api
kubectl -n shop describe pdb api
```

A PDB limits **voluntary evictions** through the Eviction API; it does not prevent involuntary node failures or guarantee availability during every Deployment rollout. The `preStop` hook allows time for endpoint changes to propagate; keep `terminationGracePeriodSeconds` longer than the hook plus application shutdown time.

### 5.10. Namespace governance

Apply quota **after** the initial deployment and HPA/PDB exercises so it does not unexpectedly block the rollout surge. Size the quota to allow at least five pods during a four-replica rollout and up to eight replicas under HPA.

```bash
cat <<'EOF_GOV' > ops/governance.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shop-quota
  namespace: shop
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "5"
    limits.memory: 4Gi
    pods: "15"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: shop-limits
  namespace: shop
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 100m
      memory: 64Mi
    default:
      cpu: 300m
      memory: 192Mi
EOF_GOV
kubectl apply -f ops/governance.yaml
kubectl -n shop describe quota shop-quota
kubectl -n shop describe limitrange shop-limits
```

Quotas also apply to the `traffic-client` pod. If you adapt the replica count or container sizes, recalculate the quota before applying.

### 5.11. Incident response SOP

**Priority:** Restore service safely, then investigate. Preserve available evidence before destructive changes.

```bash
kubectl -n shop get deployment,replicasets,pods,service,hpa,pdb -o wide
kubectl -n shop get endpointslices -l kubernetes.io/service-name=api
kubectl -n shop describe deployment api
kubectl -n shop get events --sort-by=.lastTimestamp
kubectl -n shop logs deployment/api --all-containers=true --tail=100
kubectl -n shop top pods || true
kubectl get nodes
```

| Symptom | First checks | Typical response |
|---|---|---|
| `Pending` | `describe pod`, quota, CPU/memory, taints, node capacity | Fix scheduling or capacity |
| `ImagePullBackOff` | `describe pod`, image tag, registry auth | Restore known-good image |
| `CrashLoopBackOff` | `logs --previous`, events, liveness | Fix app or probe; roll back bad release |
| Running but no endpoints | Service selector, readiness, EndpointSlices | Fix selector or readiness failure |
| Service HTTP 5xx / timeout | In-cluster `curl`, app logs, endpoints, NetworkPolicy | Isolate Service vs application vs network |
| HPA not scaling | `describe hpa`, metrics API, CPU requests, node capacity | Fix metrics/requests or add capacity |
| Rollout stalled | `rollout status`, ReplicaSets, image, quota, surge capacity | `rollout undo` when new release is the cause |

A plain `curl` exit code is not sufficient for HTTP success: use `curl --fail` or explicitly check status code 200 as in the traffic loop. Never assume that a `Running` pod is Ready.

**Optional external access:** A `type: LoadBalancer` Service may be used when the platform provides an appropriate load-balancer implementation, but it is intentionally outside this portable exercise and may incur cloud charges.

---

## 6. Acceptance criteria

- [ ] Rolling update completes with **zero** failed requests (`maxUnavailable: 0`, `preStop`, `minReadySeconds`)
- [ ] A broken image never takes the service down; `rollout undo` restores it in under a minute
- [ ] `rollout history` shows meaningful `change-cause` annotations
- [ ] Readiness failure drains endpoints without restarting; liveness failure restarts — both demonstrated
- [ ] Liveness probe contains **no** dependency checks
- [ ] metrics-server working; `kubectl top` returns data
- [ ] HPA scales out under load and scales in after the stabilisation window, with evidence
- [ ] PDB prevents a drain from dropping below `minAvailable`
- [ ] ResourceQuota rejects an over-sized pod; LimitRange supplies defaults
- [ ] Dashboard installed with a **read-only** service account, accessed via port-forward only
- [ ] `triage.sh` produces an evidence bundle; all 4 blind faults diagnosed under 5 minutes

---

## 7. Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| `rollout status` hangs forever | No `progressDeadlineSeconds`, or pods never become Ready | Set the deadline; `describe pod` for the real reason |
| Requests fail during an update | `maxUnavailable > 0`, no readiness probe, abrupt SIGTERM | `maxUnavailable: 0`, readiness probe, `preStop` sleep, grace period |
| Pods restart constantly under load | Liveness too aggressive or memory limit too low | Relax thresholds; check `OOMKilled` in `describe pod` |
| `CrashLoopBackOff` with no app error | Liveness failing before the app boots | Add a `startupProbe` |
| Cluster-wide restarts during a DB outage | Liveness checks a dependency | Move the dependency check to readiness |
| `kubectl top` → "Metrics API not available" | metrics-server not ready / TLS to kubelet | Wait ~30 s; add `--kubelet-insecure-tls` in lab clusters |
| HPA shows `<unknown>/70%` | No resource **requests** on the container | HPA percentages are relative to requests — set them |
| HPA never scales in | Stabilisation window / load still present | Check `describe hpa` events; wait the window out |
| HPA and manual scale conflict | Both controlling replicas | Let the HPA own it; change `minReplicas` instead |
| `drain` hangs | PDB cannot be satisfied | Scale up first, or review `minAvailable` |
| Pods Pending after HPA scale-out | Cluster out of capacity or quota reached | Add nodes or raise the quota |
| Dashboard shows nothing | Token has no permissions | Use the `view` ClusterRole binding; recreate the token |

---

## 8. Cleanup

Stop the traffic loop first, then remove the entire dedicated training namespace:

```bash
kubectl -n shop delete -f ops/governance.yaml
kubectl -n shop delete -f ops/pdb.yaml
kubectl -n shop delete -f ops/hpa.yaml
kubectl -n shop delete -f api.yaml
kubectl delete ns shop
```

---

## 9. Deliverables

1. `ops/` directory: deployment with probes/strategy, HPA, guards, `dashboard-viewer.yaml`, `triage.sh`.
2. `SRE-SOP-018.md` — change procedure, probe rules, scaling policy, triage flow.
3. Drill evidence: zero-downtime OK/FAIL counters, rollback timing, probe behaviour comparison,
   HPA scale-out/in timeline, PDB-respecting drain log.
4. One triage evidence bundle (`triage-*.tar.gz`) plus a written diagnosis for each blind fault.
5. A one-page on-call card: the triage flowchart plus the top 10 commands.

---

## 10. Interview talking points

* *"Liveness vs readiness?"* — Readiness controls traffic; liveness controls restarts. Readiness
  may check dependencies; liveness must not, or a dependency blip restarts your entire fleet.
* *"How do you get a zero-downtime rollout?"* — `maxUnavailable: 0` with `maxSurge`, a real
  readiness probe, `minReadySeconds`, a `preStop` delay so endpoint removal propagates, and a
  grace period longer than the drain.
* *"Production is broken right after a deploy — what do you do?"* — Capture evidence, then
  `kubectl rollout undo` immediately. Restore service first, root-cause afterwards.
* *"Why is my HPA showing unknown?"* — No resource requests, or metrics-server isn't serving the
  metrics API. HPA utilisation is a percentage of requests.
* *"What stops one team taking down the cluster?"* — Namespace ResourceQuota, LimitRange defaults,
  per-container limits, and PDBs so maintenance can't drop availability.
* *"How do you isolate whether the problem is the pod, the Service, or the Ingress?"* —
  `port-forward` straight to the pod; if that works, check endpoints; if endpoints are fine,
  the problem is the Ingress rule or controller.
* *"What would you add next?"* — Prometheus/Grafana with alerting and SLOs (Module 10) so these
  incidents page you before customers notice.

**CV bullet:** *Authored and drilled the Kubernetes day-2 operations runbook — zero-downtime
rolling updates with verified sub-minute rollback, correctly scoped startup/readiness/liveness
probes, metrics-server-driven horizontal autoscaling, PodDisruptionBudget and quota governance,
and a scripted incident evidence-capture workflow that cut mean time to mitigation to under five
minutes.*


## Sources

- Original project: https://github.com/vistasunil/CT_DevOps_live_Projects/blob/main/Module09-Kubernetes/Project-18-Day2-Ops-Runbook.md
- Kubernetes documentation: https://kubernetes.io/docs/concepts/services-networking/service/
- Kubernetes documentation: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- Kubernetes documentation: https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

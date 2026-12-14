# Task 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

This task takes the Task 3 Helm chart to production:

- 🩺 **Probes**: Kubernetes knows when each Pod is *alive* and when it is *ready for traffic*.
- 🔁 **Zero-downtime releases**: a rolling update that never drops below the wanted replicas, and Pods that shut down gracefully.
- 🛡️ A **PodDisruptionBudget**, then a **node drain**.
- 🐙 **GitOps with Argo CD**: the chart lives in Git, Argo CD deploys it, a manual change is reverted, and `git revert` is the rollback.
- 🏷️ The release of **`webapp-api:task5`** through Git while a client keeps calling the app.

## 🔗 GitOps repository

**➡️ [github.com/ZeinabMahfouz/webapp-gitops](https://github.com/ZeinabMahfouz/webapp-gitops)**

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          the chart (Chart.yaml, values.yaml, templates/)
├── environments/
│   └── dev/
│       └── values.yaml        only what differs for dev (image tag, readiness path)
└── argocd/
    └── application.yaml       the Argo CD Application
```

The files changed or added for this task are copied into [gitops-files/](gitops-files/) in this folder.

![Architecture](images/architecture.png)

**Environment:** Windows 11, PowerShell, Docker Desktop, Minikube v1.39 (3 nodes, Kubernetes v1.37, Calico), Helm v4.3, Argo CD v3.6.6 (chart `argo/argo-cd` 10.20.10).

---

## 1–2. Prepare the cluster and build `task5`

The Task 3 release was still running. The new app image was built and loaded next to the old ones. `task3` is kept, because the release goes from `task3` to `task5` and the rollback goes back to `task3`.

```powershell
docker build -t webapp-api:task5 D:\course-repo\task-session-5\webapp
minikube image load webapp-api:task5
minikube image ls | Select-String "webapp"
```

![Images](screenshots/01-images.png)

| | `task3` | `task5` |
|---|---|---|
| `/health` | process alive | process alive (used for **liveness** and **startup**) |
| `/ready` | — | `200` only when **both** MySQL servers answer (used for **readiness**) |
| `/api/info` → `version` | `task3` | `task5` |

---

## 3. Probes

The Task 3 chart was copied into the new GitOps repo (so the graded `Task-3` folder stays unchanged) and extended.

### `webapp-api` ([06-webapp.yaml](gitops-files/charts/webapp-stack/templates/06-webapp.yaml))

| Probe | Question | If it fails | Check | Settings |
|---|---|---|---|---|
| `startupProbe` | Has the app finished booting? | keeps waiting | `/health` | every 2s, 30 tries |
| `livenessProbe` | Is the process alive? | **restart** the container | `/health` | every 10s, 3 failures |
| `readinessProbe` | Can it take traffic **now**? | **removed from the Service** (no restart) | `{{ .Values.app.readinessPath }}` | every 5s, 2 failures |

- **Liveness never checks the database.** If MySQL is slow for a minute, a database check in liveness would restart *every* app Pod at once, turning a slowdown into an outage. Readiness may check MySQL, because failing it only means "don't send me traffic for now".
- `readinessPath` is a **value**, because `task3` has no `/ready`: dev starts on `task3` with `/health`, and the release to `task5` switches to `/ready`.

### MySQL ([04-mysql-write.yaml](gitops-files/charts/webapp-stack/templates/04-mysql-write.yaml), [05-mysql-read.yaml](gitops-files/charts/webapp-stack/templates/05-mysql-read.yaml))

| Probe | Command (`exec`) | Settings |
|---|---|---|
| `startupProbe` | `mysqladmin ping -h 127.0.0.1 -uroot -p"$MYSQL_ROOT_PASSWORD"` | every 5s, 36 tries (3 min for the first start, which creates the database) |
| `livenessProbe` | `mysqladmin ping ...` | every 10s |
| `readinessProbe` | `mysql ... -e "SELECT 1"` (a real query) | every 5s |

All three use `sh -c` so `$MYSQL_ROOT_PASSWORD` is read from the environment, and `timeoutSeconds: 5`: the default of 1 second is too short to start a `mysql` client on a busy node.

---

## 4. Zero-downtime release settings

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # add one new Pod at a time
      maxUnavailable: 0    # never remove an old Pod before a new one is READY
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - env:
            - name: APP_VERSION                       # /api/info shows the deployed tag
              value: {{ .Values.app.image.tag | quote }}
          lifecycle:
            preStop:
              exec:
                command: ["sleep", "5"]
```

- **`maxSurge: 1` + `maxUnavailable: 0`**: the readiness probe decides what "ready" means, so an old Pod only leaves once a new one really answers `/ready`.
- **`preStop: sleep 5`**: when a Pod is deleted, it leaves the Service endpoints and gets `SIGTERM` at almost the same moment. The Ingress Controller may still send it requests for a second or two. The 5-second sleep keeps it answering during that gap.

## 5. PodDisruptionBudget ([pdb.yaml](gitops-files/charts/webapp-stack/templates/pdb.yaml))

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: webapp-api
spec:
  minAvailable: {{ .Values.app.pdb.minAvailable }}   # 1
  selector:
    matchLabels:
      app: webapp-api
```

A PDB limits **voluntary** disruptions (`kubectl drain`, node upgrades): the drain waits instead of evicting the last ready app Pod. It does **not** protect against a node crash or a node running out of resources (see the incident below).

### New values ([values.yaml](gitops-files/charts/webapp-stack/values.yaml))

```yaml
app:
  image:
    tag: task5
  readinessPath: /ready
  pdb:
    minAvailable: 1
```

```powershell
helm lint charts\webapp-stack
helm template webapp charts\webapp-stack -n webapp-stack -f environments\dev\values.yaml | Select-String "kind:|Probe|preStop|maxSurge|minAvailable|image:"
```

![Chart lint and template](screenshots/02-chart-lint-template.png)

---

## 6. The GitOps repository

[environments/dev/values.yaml](gitops-files/environments/dev/values.yaml) started on the **old** image, so the release in Step 10 is a real change:

```yaml
app:
  image:
    tag: task3
  readinessPath: /health      # task3 has no /ready
```

```powershell
git init -b main
git add .
git commit -m "webapp-stack chart, dev on task3"
git remote add origin https://github.com/ZeinabMahfouz/webapp-gitops.git
git push -u origin main
```

> ⚠️ The chart's Secret holds the course's test passwords, so they are public in this repo. That's acceptable for a local test cluster only; real projects use Sealed Secrets or External Secrets.

## 7. Remove the Task 3 Helm release

Argo CD creates the same objects, and two tools must not own one object. The release was removed, and the namespace and the MySQL data were kept:

```powershell
helm uninstall webapp -n webapp-stack
kubectl get all -n webapp-stack        # No resources found
kubectl get pv                         # No resources found
minikube ssh -n minikube-m02 -- sudo ls /data/webapp-mysql/write/webapp   # messages.ibd
```

Deleting the PV **object** doesn't delete the `hostPath` folder. `messages.ibd` (the messages table) is still on the node.

![Helm release removed, data kept](screenshots/03-helm-release-removed.png)

## 8. Install Argo CD

```powershell
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo/argo-cd --versions | Select-Object -First 5
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.20.10
```

`--version` **pins** the chart, so every cluster runs the same Argo CD.

![Argo CD Pods](screenshots/04-argocd-pods.png)

```powershell
# admin password (base64 -d doesn't exist in PowerShell)
$b64 = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($b64))

kubectl port-forward svc/argocd-server -n argocd 8443:443   # then https://localhost:8443, user admin
```

## 9. The Application ([application.yaml](gitops-files/argocd/application.yaml))

```yaml
spec:
  source:
    repoURL: https://github.com/ZeinabMahfouz/webapp-gitops.git
    targetRevision: main
    path: charts/webapp-stack
    helm:
      releaseName: webapp
      valueFiles:
        - ../../environments/dev/values.yaml   # relative to "path"
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-stack
  syncPolicy:
    automated:
      prune: true       # removed from Git -> removed from the cluster
      selfHeal: true    # changed in the cluster -> put back to Git's version
```

```powershell
kubectl apply -f argocd/application.yaml      # the LAST kubectl apply for the app
kubectl get application webapp -n argocd -w   # Synced / Healthy
```

**Synced** to commit `970da8b` and **Healthy**, with the whole object tree:

![Argo CD Synced and Healthy](screenshots/06-argocd-synced-healthy.png)

`helm list -n webapp-stack` is now **empty**: Argo CD renders the chart with `helm template` and applies the result itself, so Argo CD, not Helm, owns the objects.

The app answers `task3` and the **Task 3 messages are back**: Argo CD created the PV again, MySQL found its files, and the new read servers copied everything from the write server.

![App on task3, data kept](screenshots/07-app-task3-data-kept.png)

---

## 10. Release `task5` through Git, with zero downtime

A loop called the app twice a second (with the time and the Pod name added):

```powershell
while ($true) { try { $r = Invoke-RestMethod http://localhost:8080/api/info -TimeoutSec 2; "{0:HH:mm:ss}  {1}  {2}" -f (Get-Date), $r.version, $r.pod } catch { "{0:HH:mm:ss}  FAILED" -f (Get-Date) }; Start-Sleep -Milliseconds 500 }
```

The release is **one change in one file**: `tag: task5` and `readinessPath: /ready` in `environments/dev/values.yaml`.

```powershell
git commit -am "Release task5 to dev"
git push
kubectl annotate application webapp -n argocd argocd.argoproj.io/refresh=normal --overwrite
```

| Time | Loop | What happened |
|---|---|---|
| 11:22:06–08 | only `task3` | the old version |
| 11:22:09 | first `task5` (`p8grc`) | the new Pod passed `/ready` and **joined** the Service |
| 11:22:09–14 | `task5` / `task3` alternating | old Pod `bltcq` still served during its 5-second `preStop` |
| from 11:22:15 | only `task5` | rollout finished |

**No `FAILED` line.**

![Release loop](screenshots/08-release-loop-no-failed.png)

The old Pods ended `Completed` (clean exit after `SIGTERM`), not `Error`.

## 11. Self-heal: a manual change is reverted

```powershell
kubectl scale deploy webapp-api -n webapp-stack --replicas=5
```

The Deployment showed `2/5` right after the scale, and Argo CD put it back to `2/2` within seconds, because Git says `replicaCount: 2`.

![Self-heal](screenshots/09-self-heal.png)

> With `selfHeal: true`, `kubectl scale` and `kubectl edit` are not fixes any more: **change Git instead.**

Argo CD's history lists every deployment with its commit, its author, and "automated sync policy". Nobody ran `kubectl apply`:

![Argo CD history](screenshots/10-argocd-history.png)

## 12. Roll back with `git revert`

```powershell
git revert --no-edit HEAD
git push
```

The app answered `task3` again. The rollback reused the old ReplicaSet (`59dd4dc9cf`), which Kubernetes had kept at 0 replicas. The release and its rollback are both commits; nothing is erased:

![Rollback](screenshots/11-rollback-git-revert.png)

`task5` was then released again by reverting the revert (Git names it `Reapply "..."`):

```text
927b289 Reapply "Release task5 to dev"
2cf67c0 Revert "Release task5 to dev"
0848e98 Release task5 to dev
970da8b Argo CD Application for dev
e0f6c6f webapp-stack chart, dev on task3
```

![task5 again](screenshots/12-task5-again.png)

---

## 13. Drain a node

| Node | Runs | Drain it? |
|---|---|---|
| `minikube` | an app Pod + **the Ingress Controller** | ❌ would break the port-forward |
| `minikube-m02` | all 3 MySQL Pods (pinned by the PV) | ❌ never |
| **`minikube-m03`** | an app Pod | ✅ |

```powershell
kubectl get pdb webapp-api -n webapp-stack      # ALLOWED DISRUPTIONS 1
kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data
kubectl get pods -n webapp-stack -l app=webapp-api -o wide
kubectl get nodes                                # minikube-m03 Ready,SchedulingDisabled
kubectl uncordon minikube-m03
```

The drain cordoned the node, skipped the DaemonSet Pods (`calico-node`, `kube-proxy`), and evicted the rest. The PDB allowed one app Pod to go, and the other one (`42j48`) kept serving while a replacement started on `minikube-m02`.

The real output (copied from the terminal; no screenshot was taken at that moment):

```text
PS D:\webapp-gitops> kubectl drain minikube-m03 --ignore-daemonsets --delete-emptydir-data
node/minikube-m03 cordoned
Warning: ignoring DaemonSet-managed Pods: kube-system/calico-node-qst72, kube-system/kube-proxy-rlpc5
evicting pod argocd/argocd-application-controller-0
evicting pod default/nginx-app-594c6dfcf4-gh6xw
evicting pod argocd/argocd-notifications-controller-75745d4c66-jt4lp
evicting pod kubernetes-dashboard/dashboard-metrics-scraper-69cbd87b98-lk2lx
evicting pod webapp/web-deployment-845f86cc96-s5mp9
evicting pod argocd/argocd-server-558845db85-5g924
evicting pod webapp-stack/webapp-api-66b4ddc8f4-fwfpx
pod/dashboard-metrics-scraper-69cbd87b98-lk2lx evicted
pod/argocd-notifications-controller-75745d4c66-jt4lp evicted
pod/web-deployment-845f86cc96-s5mp9 evicted
pod/argocd-server-558845db85-5g924 evicted
pod/nginx-app-594c6dfcf4-gh6xw evicted
pod/argocd-application-controller-0 evicted
pod/webapp-api-66b4ddc8f4-fwfpx evicted
node/minikube-m03 drained

PS D:\webapp-gitops> kubectl get pods -n webapp-stack -l app=webapp-api -o wide
NAME                          READY   STATUS    RESTARTS   AGE    IP               NODE
webapp-api-66b4ddc8f4-42j48   1/1     Running   0          100m   10.244.120.99    minikube
webapp-api-66b4ddc8f4-4fbbk   0/1     Running   0          30s    10.244.205.247   minikube-m02

PS D:\webapp-gitops> kubectl get nodes
NAME           STATUS                     ROLES           AGE   VERSION
minikube       Ready                      control-plane   40d   v1.37.0
minikube-m02   Ready                      <none>          40d   v1.37.0
minikube-m03   Ready,SchedulingDisabled   <none>          40d   v1.37.0
```

`4fbbk` is `0/1` because it is still waiting for its readiness probe: until `/ready` answers, it gets no traffic, and `42j48` serves alone.

`cordon` stops new Pods, `drain` evicts Pods (respecting the PDB), and `uncordon` puts the node back. Pods don't move back by themselves.

---

## 🚨 Incident: The Drain Overloaded the Cluster

The drain itself worked, but about **2 minutes later the app started failing**, and it was **fully down for several minutes**.

### What the evidence showed

The evicted Pods (Argo CD, older practice apps, and the new app Pod) landed on the two remaining nodes. `minikube-m02`, which already ran all 3 MySQL servers, ran out of memory:

| Node | CPU | Memory |
|---|---|---|
| `minikube-m03` (drained) | 17% | 34% |
| **`minikube-m02`** | **204%** (both CPUs) | **93%** of 2.1 GiB |
| `minikube` | 56% | 83% |

Hundreds of GB of disk reads (`BLOCK I/O`) showed **thrashing**: with no free memory, the node kept re-reading files from disk, and everything on it became extremely slow.

![docker stats](screenshots/15-incident-docker-stats.png)

### The chain reaction

1. `m02` ran out of memory, so its **`calico-node` kept restarting** (10 restarts). Calico is the node's network, so Pods on `m02` couldn't reach anything.
2. The **MySQL probes failed**, and all 3 MySQL servers restarted (`0/1`).
3. MySQL was unreachable, so **`/ready` failed on both app Pods**. Both left the Service.
4. **No ready Pod**: the Ingress Controller answered `503` immediately, so the loop printed `FAILED` twice a second:

![Full outage](screenshots/19-incident-full-outage.png)

5. The new app Pod couldn't even boot in time: `Startup probe failed ... connection refused`, then `failed startup probe, will be restarted`.

### Why the scheduler chose the overloaded node

None of the Pods declare `resources.requests` (`QoS Class: BestEffort`). The scheduler places Pods by their **requests**, not by real memory use, so a Pod without requests looks free, and the scheduler couldn't see that `m02` was full.

### Recovery

```powershell
# stop what this task doesn't need (all reversible)
kubectl scale deploy nginx-app -n default --replicas=0
kubectl scale deploy web-deployment -n webapp --replicas=0
kubectl scale deploy --all -n kubernetes-dashboard --replicas=0
kubectl scale deploy argocd-dex-server argocd-notifications-controller argocd-applicationset-controller -n argocd --replicas=0

# move Pods off m02: cordon (doesn't evict), recreate, uncordon
kubectl cordon minikube-m02
kubectl delete pod webapp-api-66b4ddc8f4-4fbbk -n webapp-stack
kubectl rollout restart deployment -n argocd
kubectl rollout restart statefulset -n argocd
kubectl uncordon minikube-m02
```

A second, shorter wave followed: the restarted Argo CD Pods landed on `minikube`, the node that runs the **single Ingress Controller**. It stalled for about 6 seconds while **both app Pods were healthy**:

![Ingress stall](screenshots/18-incident-ingress-stall.png)

After that, CPU went back to 9–28% on all nodes, all `calico-node` Pods were `1/1`, and all 5 app Pods were `1/1`:

![Recovered](screenshots/16-incident-recovered.png)

### Lessons

1. **A PDB protects against evicting too much, not against running out of capacity.** Before a drain, check that the other nodes can hold the evicted Pods.
2. **Set `resources.requests`.** Without them, the scheduler is blind to real usage and piles Pods onto a full node.
3. **Every component on the request path needs redundancy.** The app had 2 replicas and a PDB, but the Ingress Controller is a single Pod, so it is a single point of failure.
4. **A readiness probe that checks a dependency is a trade-off.** It correctly stopped traffic to Pods that couldn't reach MySQL, but when MySQL was down everywhere, *every* app Pod left the Service at once.
5. **The terminal keeps a limited history.** The loop output from the exact moment of the drain (13:32) scrolled away, so only the failures from 13:34 onwards are captured. For a real test, write the loop to a file (`... | Tee-Object loop.log`).

The cluster runs on ~2.1 GiB per node (Docker Desktop has 7.6 GiB in total), which is small for Argo CD, 3 MySQL servers, the Ingress Controller and the control plane.

---

## 🔍 Verification (all 15 checks)

| # | Check | Command | Result |
|---|---|---|---|
| 1 | Argo CD | `kubectl get pods -n argocd` | ✅ all `Running` (4: server, repo-server, application-controller, redis; the 3 unused ones scaled to 0) |
| 2 | Application | `kubectl get application webapp -n argocd` | ✅ `Synced`, `Healthy` |
| 3 | No Helm release | `helm list -n webapp-stack` | ✅ empty |
| 4 | App probes | jsonpath of the readiness and liveness paths | ✅ `/ready /health` |
| 5 | MySQL probes | `kubectl describe deploy mysql-read` | ✅ Liveness, Readiness, Startup, all `exec` |
| 6 | Rollout settings | jsonpath `{.spec.strategy.rollingUpdate}` | ✅ `{"maxSurge":1,"maxUnavailable":0}` |
| 7 | preStop | jsonpath of `lifecycle.preStop.exec.command` | ✅ `["sleep","5"]` |
| 8 | Ready endpoint | `python ... urlopen('http://localhost:8000/ready')` | ✅ `{"status":"ready"}` |
| 9 | Version | `curl.exe http://localhost:8080/api/info` | ✅ `"version":"task5"` |
| 10 | Zero downtime | the loop during the release (Step 10) | ✅ no `FAILED` |
| 11 | Self-heal | `kubectl scale ... --replicas=5` | ✅ `2/5`, then back to `2/2` |
| 12 | Rollback in Git | `git log --oneline` | ✅ the release and its `Revert "..."` commit |
| 13 | PDB | `kubectl get pdb webapp-api` | ✅ `MIN AVAILABLE 1`, `ALLOWED DISRUPTIONS 1` |
| 14 | Drain | `kubectl get nodes` after the uncordon | ✅ all `Ready`, none `SchedulingDisabled` |
| 15 | Data kept | `curl.exe http://localhost:8080/api/messages` | ✅ the Task 3 messages are still there |

### Checks 1–4

![Checks 1-4](screenshots/17-checks-1-4.png)

### Checks 5–8

![Checks 5-8](screenshots/18-checks-5-8.png)

### Checks 9 and 15

![Checks 9 and 15](screenshots/21-checks-9-15.png)

Checks 10, 11 and 12 are shown in Steps 10, 11 and 12; checks 13 and 14 in Step 13.

---

## 📚 Key Takeaways

1. **Liveness** = alive (fail → restart). **Readiness** = can take traffic (fail → out of the Service). **Startup** = holds both back while booting. Never put a database check in liveness.
2. **`maxSurge: 1` + `maxUnavailable: 0` + a real readiness probe + `preStop`** = a release with no failed requests.
3. **GitOps:** Git is the single source of truth. A release is a commit, a rollback is `git revert`, and a manual change is reverted by `selfHeal`.
4. **Argo CD** renders the chart with `helm template` and applies it, so `helm list` is empty and Argo CD owns the objects.
5. **A PDB** protects against voluntary evictions, not against a lack of capacity.
6. **Resource requests matter**, and so does redundancy for every component in the request path.

## 🧹 Clean Up

The cluster and the GitOps repository stay for Session 6. To bring back what was scaled down during the incident:

```powershell
kubectl scale deploy argocd-dex-server argocd-notifications-controller argocd-applicationset-controller -n argocd --replicas=1
kubectl scale deploy --all -n kubernetes-dashboard --replicas=1
```

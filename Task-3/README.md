# Task 3: MySQL Read Replicas, RBAC, NetworkPolicy & Helm

This task grows the Task 2 stack (FastAPI app + MySQL on a 3-node Minikube cluster):

- ✍️📖 MySQL is split into **`mysql-write`** (1 replica, takes all writes) and **`mysql-read`** (2 replicas, serve reads). The read servers copy every change from the write server with **GTID replication**.
- 🏷️ New images tagged **`task3`**. The app sends writes and reads to different Services, so it uses a new ConfigMap.
- 👤 Everything is deployed by a new cluster user, **`dev-user`**, who only has rights inside `webapp-stack`.
- 🛡️ A **NetworkPolicy** allows MySQL traffic only from the app and between the MySQL servers.
- ⎈ The whole stack is packaged as **one Helm chart** and installed with one command.

![Architecture](images/architecture.png)

---

## 📁 Folder Structure

```text
Task-3/
├── README.md
├── certs/                     dev-user.csr, dev-user.crt  (the private key is NOT committed: .gitignore)
├── rbac/
│   ├── dev-user-csr.yaml      CertificateSigningRequest
│   ├── role.yaml              Role webapp-developer + RoleBinding
│   └── clusterrole.yaml       ClusterRole pv-manager + ClusterRoleBinding
├── manifests/                 plain YAML, tested with --dry-run=server (Steps 6–11)
│   ├── 01-secret.yaml
│   ├── 02-configmap.yaml
│   ├── 03-pv-pvc.yaml
│   ├── 04-mysql-write.yaml
│   ├── 05-mysql-read.yaml
│   ├── 06-webapp.yaml
│   ├── 07-networkpolicy.yaml
│   └── 08-ingress.yaml
├── webapp-stack/              the Helm chart (Chart.yaml, values.yaml, templates/)
├── webapp/                    task3 app image (from the course)
├── mysql/                     task3 MySQL image (from the course, with one Windows fix)
└── screenshots/
```

| Resource | Name |
|---|---|
| Namespace | `webapp-stack` |
| Images | `webapp-api:task3`, `webapp-mysql:task3` |
| User / group | `dev-user` / `webapp-devs` |
| Role / RoleBinding | `webapp-developer` / `webapp-developer-binding` |
| ClusterRole / ClusterRoleBinding | `pv-manager` / `pv-manager-binding` |
| kubeconfig cluster / context | `k8s-lab` / `dev-user@k8s-lab` |
| Deployments + Services | `mysql-write`, `mysql-read`, `webapp-api` |
| NetworkPolicy | `mysql-allow-app` |
| Helm chart / release | `webapp-stack` / `webapp` |

**Environment:** Windows 11, PowerShell, Docker Desktop, Minikube v1.39 (3 nodes, Kubernetes v1.37, Calico CNI), Helm v4.3.

---

## 1. Prepare the Cluster (admin)

Calico must run, because without a CNI that supports it, NetworkPolicies are silently ignored. The Ingress controller is reused from Task 2.

```powershell
minikube start
kubectl config use-context minikube
kubectl get pods -n kube-system -l k8s-app=calico-node
kubectl get pods -n ingress-nginx
```

![Calico and Ingress](screenshots/01-calico-ingress.png)

The Task 2 objects were removed, because Helm refuses to take over objects it didn't create. The old MySQL data was also removed, because the write server must start with an empty folder. The namespace was kept.

```powershell
kubectl delete -n webapp-stack ingress/webapp-ingress deploy/webapp-api deploy/mysql svc/webapp-api svc/mysql configmap/webapp-config secret/mysql-secret pvc/mysql-pvc
kubectl delete pv mysql-pv
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql
```

![Cleanup](screenshots/02-cleanup.png)

---

## 2. Build and Load the `task3` Images

```powershell
docker build -t webapp-api:task3 ./webapp
docker build -t webapp-mysql:task3 ./mysql
minikube image load webapp-api:task3
minikube image load webapp-mysql:task3
minikube image ls | Select-String "webapp"
```

The `task2` images are kept next to the `task3` ones. With one tag per release, it's always possible to go back.

![Images](screenshots/03-images.png)

---

## 3. Create the User `dev-user`

Kubernetes has **no user object**. A user is anyone who presents a certificate signed by the cluster CA: the **CN** is the user name and the **O** is the group.

```powershell
$env:MSYS_NO_PATHCONV = "1"          # stop Git's OpenSSL from turning "/CN=..." into a Windows path
$openssl = "C:\Program Files\Git\usr\bin\openssl.exe"

& $openssl genrsa -out certs\dev-user.key 2048
& $openssl req -new -key certs\dev-user.key -out certs\dev-user.csr -subj "/CN=dev-user/O=webapp-devs"
```

The CSR (as base64) goes into a `CertificateSigningRequest` ([rbac/dev-user-csr.yaml](rbac/dev-user-csr.yaml)) with `signerName: kubernetes.io/kube-apiserver-client` and usage `client auth`. The admin then approves it and saves the signed certificate:

```powershell
kubectl apply -f rbac\dev-user-csr.yaml
kubectl certificate approve dev-user
$crt = kubectl get csr dev-user -o jsonpath='{.status.certificate}'
[IO.File]::WriteAllBytes("$PWD\certs\dev-user.crt", [Convert]::FromBase64String($crt))
```

`issuer=CN=minikubeCA` proves the cluster itself signed the certificate:

![CSR approved](screenshots/04-csr-approved.png)

> 🔐 `dev-user.key` is the user's password. It is excluded with `.gitignore` (`*.key`) and never pushed to GitHub.

---

## 4. RBAC: Give `dev-user` Rights (admin)

**Role `webapp-developer`** ([rbac/role.yaml](rbac/role.yaml)) works only in `webapp-stack`:

| Resources | API group | Verbs |
|---|---|---|
| pods, services, configmaps, secrets, persistentvolumeclaims | `""` (core) | all |
| deployments, replicasets | `apps` | all |
| networkpolicies, ingresses | `networking.k8s.io` | all |
| pods/log | `""` | get |
| pods/exec, pods/attach, pods/portforward | `""` | get, create |
| events, endpoints | `""` | get, list, watch |

**ClusterRole `pv-manager`** ([rbac/clusterrole.yaml](rbac/clusterrole.yaml)) covers `persistentvolumes`. A PV has no namespace, so a Role can't cover it.

- `pods/log` and `pods/exec` are **sub-resources**: rights on `pods` alone don't include them.
- Helm stores every release as a **Secret**, so `dev-user` needs rights on Secrets.
- The API group of any object is shown by `kubectl api-resources` (the part before `/v1`). The `NAMESPACED` column shows whether a Role (`true`) or a ClusterRole (`false`) is needed.

```powershell
kubectl apply -f rbac\role.yaml -f rbac\clusterrole.yaml
kubectl auth can-i create deployments -n webapp-stack --as dev-user   # yes
kubectl auth can-i create persistentvolumes --as dev-user              # yes
kubectl auth can-i get nodes --as dev-user                             # no
kubectl auth can-i create deployments -n default --as dev-user         # no
```

![RBAC](screenshots/05-rbac.png)

---

## 5. Add `dev-user` to the kubeconfig

A **context** = cluster + user + default namespace. `--embed-certs=true` copies the certificates into the kubeconfig, so it doesn't depend on file paths.

```powershell
$server = kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'
kubectl config set-cluster k8s-lab --server=$server --certificate-authority="$env:USERPROFILE\.minikube\ca.crt" --embed-certs=true
kubectl config set-credentials dev-user --client-certificate=certs\dev-user.crt --client-key=certs\dev-user.key --embed-certs=true
kubectl config set-context dev-user@k8s-lab --cluster=k8s-lab --user=dev-user --namespace=webapp-stack
kubectl config use-context dev-user@k8s-lab
```

From here on, all work is done as `dev-user`. The `minikube` context is used only for admin steps.

![kubeconfig and whoami](screenshots/06-kubeconfig-whoami.png)

> 💡 With the Docker driver on Windows, the API server port can change after `minikube stop`/`start`. If `dev-user` then gets `connection refused`, re-run the `set-cluster` command with the new address.

---

## 6–11. The YAML Files

These were written in [manifests/](manifests/) but **not applied**: Helm installs them in Step 13. Each one was checked with a server-side dry run, which validates the YAML **and** dev-user's RBAC rights without creating anything:

```powershell
kubectl apply --dry-run=server -f manifests\
```

![Dry run](screenshots/07-dry-run.png)

### Secret and ConfigMap

- `mysql-secret`: new key `replication-password: repl123`.
- `webapp-config`: `MYSQL_HOST` removed, and `MYSQL_WRITE_HOST: mysql-write` + `MYSQL_READ_HOST: mysql-read` added. The `task3` app reads exactly these two keys (checked in `webapp/app/main.py`). The app Deployment uses `envFrom`, so it picks them up without any other change.

### PV and PVC

Same as Task 2: `mysql-pv` (2Gi, `hostPath: /data/webapp-mysql`, `nodeAffinity` to `minikube-m02`) and `mysql-pvc`. Because the PV is pinned to `minikube-m02`, **all 3 MySQL Pods are scheduled there**.

### `mysql-write` (1 replica)

- `strategy: Recreate`: never two servers on the same data folder.
- Labels `app: mysql, role: write`, also in the selectors.
- `MYSQL_ROLE=source`, `MYSQL_REPL_USER=repl`, `MYSQL_REPL_PASSWORD` from the Secret.
- Volume mounted with **`subPath: write`**: only the `write/` folder of the volume.

> ⚠️ The Service selector **must** include `role: write`. All 3 MySQL Pods have `app: mysql`, so `app: mysql` alone would also send INSERTs to the read-only servers.

### `mysql-read` (2 replicas)

- `MYSQL_ROLE=replica`, `MYSQL_SOURCE_HOST=mysql-write` (the write server's Service name).
- No `APP_DB_*`: replicas copy the database and users from the write server.
- `POD_NAME` and `POD_IP` from the **Downward API** (`fieldRef: metadata.name`, `status.podIP`). `POD_IP` gives each server a unique MySQL `server_id`.
- Volume mounted with **`subPathExpr: read/$(POD_NAME)`**.

> 💡 Two MySQL servers can't share one data folder, but all Pods of a Deployment share the same spec. `subPathExpr` is filled in **per Pod**, so each read Pod gets its own folder: `read/<pod-name>`.

### NetworkPolicy `mysql-allow-app`

```yaml
podSelector: { matchLabels: { app: mysql } }   # protects all MySQL Pods
policyTypes: [Ingress]                         # everything incoming is blocked...
ingress:
  - from:                                      # ...except (two items = OR):
      - podSelector: { matchLabels: { app: webapp-api } }  # the app
      - podSelector: { matchLabels: { app: mysql } }       # replication (read -> write)
    ports:
      - { protocol: TCP, port: 3306 }
```

### App and Ingress

`webapp-api` only changes its image to `webapp-api:task3`. The Service and `webapp-ingress` are the same as in Task 2.

---

## 12. The Helm Chart

```powershell
helm create webapp-stack                      # skeleton; sample templates deleted
```

The 8 manifests became templates in `webapp-stack/templates/`. Fixed values were replaced with variables from [values.yaml](webapp-stack/values.yaml):

```yaml
namespace: {{ .Release.Namespace }}
replicas: {{ .Values.app.replicaCount }}
image: "{{ .Values.app.image.repository }}:{{ .Values.app.image.tag }}"
storage: {{ .Values.storage.pv.size }}
root-password: {{ .Values.mysql.auth.rootPassword | quote }}
```

| Value | Default |
|---|---|
| `app.replicaCount` / `mysql.write.replicaCount` / `mysql.read.replicaCount` | 2 / 1 / 2 |
| `app.image` / `mysql.write.image` / `mysql.read.image` | `webapp-api:task3` / `webapp-mysql:task3` / `webapp-mysql:task3` |
| `storage.pv.size` / `storage.pvc.size` | 2Gi / 2Gi |

The chart has no Namespace template: the namespace comes from `helm install -n`. A `NOTES.txt` prints how to open the app after installing.

```powershell
helm lint webapp-stack
helm template webapp webapp-stack -n webapp-stack
helm template webapp webapp-stack -n webapp-stack --set app.replicaCount=5 | Select-String "replicas:"
```

![Helm lint and template](screenshots/08-helm-lint-template.png)

---

## 13. Install the Chart as `dev-user`

```powershell
kubectl config current-context                # dev-user@k8s-lab
helm install webapp ./webapp-stack -n webapp-stack
kubectl get pods -o wide -w
```

All MySQL Pods run on `minikube-m02` (the node the PV is pinned to):

![Pods running](screenshots/09-pods-running.png)

![Helm release](screenshots/10-helm-release.png)

---

## 🐞 Bug Found and Fixed: The MySQL Setup Script Never Ran

### Symptom

After the first install, every Pod was `1/1 Running`, but **all 3 MySQL Pods had restarted once**, including `mysql-write`. The task only expects a read replica to restart sometimes. The logs of the crashed container showed:

```powershell
kubectl logs mysql-write-76f468c5d7-gz7j4 --previous
```

```text
[Note] [Entrypoint]: /usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/01-setup.sh
/docker-entrypoint-initdb.d/01-setup.sh: line 12: mysql_note: command not found
/docker-entrypoint-initdb.d/01-setup.sh: line 13: docker_process_sql: command not found
/docker-entrypoint-initdb.d/01-setup.sh: line 20: docker_process_sql: command not found
```
The write server had no `webapp` database, only the system databases:

![No database](screenshots/bug-1-no-database.png)
### Root cause

The MySQL entrypoint handles a `.sh` file in `/docker-entrypoint-initdb.d/` in one of two ways:

- **not executable** → it is **sourced**, so it can use the entrypoint's helper functions (`mysql_note`, `docker_process_sql`). This is what `01-setup.sh` expects.
- **executable** → it runs as a **separate program**, so the helpers don't exist, giving `command not found`.

When an image is built on **Windows**, Docker marks every copied file as executable (`rwxr-xr-x`), because Windows has no Linux permissions to keep. So the script failed, and the container crashed. On the next start, MySQL saw a non-empty data folder and **skipped the setup forever**. The result was MySQL servers that ran and answered health checks, but had **no `webapp` database, no users, and no replication**.

### Fix

One line in `mysql/Dockerfile`:

```dockerfile
# --chmod=644: NOT executable, so the MySQL entrypoint SOURCES the script
# (needed on Windows, where Docker marks copied files as executable)
COPY --chmod=644 initdb/01-setup.sh /docker-entrypoint-initdb.d/01-setup.sh
```

```powershell
helm uninstall webapp -n webapp-stack
minikube ssh -n minikube-m02 -- sudo rm -rf /data/webapp-mysql     # setup only runs on an empty folder
docker build -t webapp-mysql:task3 ./mysql
docker run --rm --entrypoint ls webapp-mysql:task3 -l /docker-entrypoint-initdb.d   # -rw-r--r--
minikube image rm webapp-mysql:task3
minikube image load webapp-mysql:task3
helm install webapp ./webapp-stack -n webapp-stack
```

### Result

0 restarts, and the logs now show the setup **and** the replication:

```text
Role: source (write). Creating database 'webapp', users and tables
Role: replica (read). server_id=53697, source=mysql-write
Replica receiver thread for channel '': connected to source 'repl@mysql-write:3306' ... Starting GTID-based replication.
```

`server_id=53697` comes from the Pod IP `10.244.205.217`: `1000 + 205×256 + 217`.

![Fix verified](screenshots/bug-3-fix-verified.png)

**Lessons:** a Pod being `Ready` only means its probe passes. `mysqladmin ping` says the server *runs*, not that it was *set up correctly*. `kubectl logs --previous` shows why a container restarted.

---

## 🔍 Verification (all 15 checks)

All checks run as `dev-user`, except check 7, which needs node access (`minikube ssh`).

| # | Check | Command | Result |
|---|---|---|---|
| 1 | Identity | `kubectl auth whoami` | ✅ `dev-user`, group `webapp-devs` |
| 2 | Rights inside | `kubectl auth can-i create ingresses -n webapp-stack` / `... create persistentvolumes` | ✅ `yes`, `yes` |
| 3 | No rights outside | `kubectl get nodes` | ✅ `Forbidden` |
| 4 | Release | `helm list -n webapp-stack` | ✅ `webapp`, `deployed` |
| 5 | Objects | `kubectl get deploy,svc,pvc,secret,configmap,ingress,networkpolicy` | ✅ all present |
| 6 | Replicas and images | `kubectl get deploy -o wide` | ✅ `2/2`, `1/1`, `2/2`, tag `task3` |
| 7 | Folders | `minikube ssh -n minikube-m02 -- ls /data/webapp-mysql /data/webapp-mysql/read` | ✅ `read write`, one folder per read Pod |
| 8 | Replication | `SHOW REPLICA STATUS\G` on `mysql-read` | ✅ `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` |
| 9 | Read-only replica | `CREATE DATABASE test` on `mysql-read` | ✅ `ERROR 1290 ... --super-read-only` |
| 10 | App config | `kubectl exec deploy/webapp-api -- env` | ✅ `MYSQL_WRITE_HOST`, `MYSQL_READ_HOST`, no `MYSQL_HOST` |
| 11 | App info | `curl.exe http://localhost:8080/api/info` | ✅ `task3`, write `read_only:0`, read `read_only:1` |
| 12 | Write / read | POST then GET `/api/messages` | ✅ `written_to: mysql-write-...`, `served_by: mysql-read-...` |
| 13 | App reaches MySQL | `python -c "socket.create_connection(('mysql-write', 3306), 3)"` | ✅ `connected` |
| 14 | Others blocked | `kubectl run nettest ... nc -zv -w 3 mysql-write 3306` | ✅ `Connection timed out` |
| 15 | Helm values | `helm upgrade ... --set app.replicaCount=3`, then `helm rollback webapp 1` | ✅ `3/3`, then back to `2/2` |

### Checks 1–3: RBAC

![Checks 1-3](screenshots/11-checks-1-3-rbac.png)

### Checks 4–6: Release, objects, replicas and images

`sh.helm.release.v1.webapp.v1` is Helm's record of the release, stored as a Secret.

![Checks 4-6](screenshots/12-checks-4-6-objects.png)

### Check 7: One folder per server

`write/` comes from `subPath`, and `read/<pod-name>/` from `subPathExpr`. The folder names match the two read Pods.

![Check 7](screenshots/13-check-7-folders.png)

### Checks 8–10: Replication, read-only, app config

```powershell
kubectl exec deploy/mysql-read -- sh -c 'mysql -uroot -p$MYSQL_ROOT_PASSWORD -e ''SHOW REPLICA STATUS\G'' | grep -e Running -e Source_Host'
kubectl exec deploy/mysql-read -- sh -c 'mysql -uroot -p$MYSQL_ROOT_PASSWORD -e ''CREATE DATABASE test'''
kubectl exec deploy/webapp-api -- env | Select-String "MYSQL"
```

![Checks 8-10](screenshots/14-checks-8-10-mysql.png)

### Checks 11–12: The app through the Ingress

`dev-user` has no rights in `ingress-nginx`, so the port-forward uses the admin context (in a second terminal):

```powershell
kubectl --context minikube port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

```powershell
curl.exe http://localhost:8080/api/info
curl.exe -X POST http://localhost:8080/api/messages -H "Content-Type: application/json" -d '{\"author\":\"student\",\"content\":\"hello\"}'
curl.exe http://localhost:8080/api/messages
```

The message was **written to `mysql-write`** and **read back from `mysql-read`**, so replication copied it. `/api/info` used read Pod `cjdxz`, and `/api/messages` used `rtxnb`: the `mysql-read` Service balances reads across both replicas.

![Checks 11-12](screenshots/15-checks-11-12-app.png)

![Browser](screenshots/16-browser.png)

### Checks 13–14: The NetworkPolicy

The app connects; a test Pod without the `app: webapp-api` label times out (Calico drops the packets).

![Checks 13-14](screenshots/17-checks-13-14-networkpolicy.png)

### Check 15: Helm upgrade and rollback

A rollback doesn't erase history: it creates **revision 3** as a copy of revision 1.

![Check 15](screenshots/18-check-15-helm-upgrade-rollback.png)

---

## 📚 Key Takeaways

1. **Users are certificates.** CN = user, O = group, signed by the cluster CA through a CertificateSigningRequest.
2. **Role vs ClusterRole:** namespaced objects use a Role; cluster-wide objects (PVs, nodes) need a ClusterRole. Sub-resources like `pods/log` and `pods/exec` are granted separately.
3. **Server-side dry run** validates YAML and RBAC without creating anything.
4. **Replication:** one write server and many read servers, connected by GTIDs. Replicas run `super_read_only`, and the app splits writes and reads with two Services.
5. **`subPathExpr` + the Downward API** give every Pod of one Deployment its own data folder.
6. **NetworkPolicy:** once a Pod is selected, all incoming traffic is denied except what the rules allow. Two items under one `from:` mean OR.
7. **Helm:** one chart, one `values.yaml`, numbered revisions, and easy upgrade and rollback.
8. **Ready ≠ correct.** Check the logs, especially `--previous` after a restart.

---

## 🧹 Clean Up

The cluster, the images and the chart stay for Task 4 (which removes the release itself). To remove the release manually:

```powershell
helm uninstall webapp -n webapp-stack
```
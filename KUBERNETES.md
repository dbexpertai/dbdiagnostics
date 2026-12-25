# Running dbexpertAI in Kubernetes

Two workloads against a PostgreSQL you own: the **web UI** (N replicas) and the
**scheduler** (exactly one). An init **Job** does the schema work. The image runs the same build
as the Ubuntu install, without its bundled PostgreSQL server.

## Which way to install

There is one way, for every cluster: this chart, with the image published beside it. Nothing is
built on your side and no file has to be downloaded first; the cluster pulls
`ghcr.io/dbexpertai/dbexpertai` and the chart from `ghcr.io/dbexpertai/charts`.

| You have | Follow |
|---|---|
| A cluster and a PostgreSQL 19 of your own | [Quick start](#quick-start), first command |
| A cluster, and you want to try it before giving it a database | [Quick start](#quick-start), second command (embedded PostgreSQL) |
| One Linux server and no cluster | [One server with k3s](#one-server-with-k3s) |
| A cluster with no route to the internet | [Air-gapped clusters](#air-gapped-clusters) |

The Ubuntu, macOS and Windows installers are for a server or a workstation without Kubernetes.
They are not needed here, and an installer downloaded for one of them is not used by this chart.

## Quick start

**The cluster needs storage that creates volumes on request.** The install asks for one 10 GB
volume, and a second of 20 GB with the embedded PostgreSQL. `kubectl get storageclass` has to
list a class marked `(default)`, or you name one with `--set persistence.storageClass=<name>`
(and `--set postgresql.embedded.storageClass=<name>`). Managed clusters and k3s come with one. A
cluster built with kubeadm comes with none until a storage provisioner is installed; without it
`helm install` reports success and every pod stays `Pending`.

The chart is published with every release. Its version is
the release without the `v` and without leading zeros: release v1.2.02 is chart `1.2.2`. An older release with a fourth part
carries it after a dash, without a leading zero: v1.2.1.01 is chart `1.2.1-1`. **Always pass
`--version`**, so that you know which release you install. The commands below name the
release this guide was published with; the current one is listed at
<https://github.com/dbexpertai/dbdiagnostics/releases>.

```bash
CHART=oci://ghcr.io/dbexpertai/charts/dbexpertai
helm install dbexpertai $CHART --version 1.2.26 \
  --namespace dbexpertai --create-namespace \
  --set postgresql.external.host=pg.internal \
  --set postgresql.external.password='…' \
  --set auth.jwtSecret="$(openssl rand -base64 48)" \
  --set ingress.enabled=true \
  --set ingress.hosts[0].host=dbexpertai.example.com \
  --set ingress.hosts[0].paths[0].path=/ \
  --set ingress.hosts[0].paths[0].pathType=Prefix
```

Evaluating, with no PostgreSQL to hand:

```bash
helm install dbexpertai $CHART --version 1.2.26 \
  --namespace dbexpertai --create-namespace \
  --set postgresql.embedded.enabled=true \
  --set postgresql.embedded.password='…' \
  --set auth.jwtSecret="$(openssl rand -base64 48)"
```

The embedded database is one pod with one volume: no backups, no failover, no tuning for this
product's write pattern. Fine for an evaluation, not for production.

## One server with k3s

k3s is a complete Kubernetes in one service, and enough to run this on a single Linux server.

```bash
curl -sfL https://get.k3s.io | sh -
mkdir -p ~/.kube && sudo k3s kubectl config view --raw > ~/.kube/config && chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config     # k3s's kubectl ignores the copy without it; add to ~/.bashrc
kubectl get nodes
kubectl get storageclass
```

Wait for the node to be `Ready` and for a `(default)` StorageClass (`local-path`) to be listed.
On a server where k3s was installed seconds ago the node is ready before the StorageClass
exists; it appears within about a minute. Then install [Helm](https://helm.sh/docs/intro/install/)
and the chart, with the web UI on a port of the server itself:

```bash
CHART=oci://ghcr.io/dbexpertai/charts/dbexpertai
helm install dbexpertai $CHART --version 1.2.26 \
  --namespace dbexpertai --create-namespace \
  --set postgresql.embedded.enabled=true \
  --set postgresql.embedded.password='…' \
  --set auth.jwtSecret="$(openssl rand -base64 48)" \
  --set service.type=NodePort

kubectl -n dbexpertai get svc dbexpertai -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
```

Kubernetes picks the port. To choose it (30000–32767), add `--set service.nodePort=32443`; that
also keeps the address if the release is ever uninstalled and installed again. The air-gap
installer does this by itself: it keeps the port an install had and remembers it in its secrets
file (`--node-port` sets another).

Open `https://<the server's address>:<that port>`. The certificate is self-signed until you
supply one (see [TLS](#tls)), so the browser warns. If the server runs `ufw`, the port has to be
opened before another machine can reach it (`sudo ufw allow <port>/tcp`); the UI answering on the
server itself while a browser elsewhere times out is that, not a broken install.

The two volumes ask for 30 GB together (10 GB for the install, 20 GB for the embedded
PostgreSQL); leave room beside them for the images. The embedded PostgreSQL has no backups; for
anything you intend to keep, point the chart at a PostgreSQL you back up, as in the first Quick
start command.

## What the first few minutes look like

On a first install, with the embedded PostgreSQL:

```
NAME                                      READY   STATUS     RESTARTS
dbexpertai-init-1-680943aa-xxxxx            1/1     Running    0          <- restore + migrations
dbexpertai-postgresql-0                   1/1     Running    0
dbexpertai-scheduler-...                  0/1     Init:0/1   0          <- waiting for the Job
dbexpertai-web-...                        0/1     Init:0/1   0          <- waiting for the Job
```

The web and scheduler pods show `Init:0/1` until the init Job has prepared the database for this
release. That is the ordering, and it is the same on every upgrade: the Job writes a mark as its
last act and each pod's `wait-for-schema` init container waits for it. A pod's log says what it is
waiting for:

```bash
kubectl -n dbexpertai logs deploy/dbexpertai-web -c wait-for-schema
kubectl -n dbexpertai logs job/dbexpertai-init-1-680943aa   # the name is in the chart's NOTES
```

`--wait` works on install and on upgrade: the Job is an ordinary resource of the release, not a
hook, so Helm, Flux and Argo CD wait for pods that the Job unblocks while they wait. If the Job
fails, the pods keep waiting and the wait times out; `kubectl describe job` and the Job's log say
why. Add `--wait-for-jobs` to have Helm report the Job's failure itself.

## Check the connections

Most installs that "do not work" are installs that cannot reach something, and nothing says so at
install time: a blocked port shows up later as a monitored server that never collects. Ask the
install:

```bash
kubectl -n dbexpertai exec deploy/dbexpertai-web -- \
  /usr/local/bin/entrypoint.sh connection-check
```

The same check is in the console under **Settings → License & cloud → Connection check**, and on
a non-Kubernetes install as `dbexpertai --connection-check`. It tests the install's own
database, the name and the HTTPS answer of app.dbexpert.ai, the ServiceAccount token and the
cluster identity, and for every active monitored server that its name resolves and its port
answers. It does not sign in to a monitored server; the Test button of that server does. Each
failed line names the likely fix. What usually fails depends on where the install runs:

| The install runs | The database runs | What usually fails |
|---|---|---|
| in a cluster | in the same cluster | A NetworkPolicy or service mesh in the *database's* namespace that does not admit this namespace. This chart cannot fix that; the database's owner has to. Use the Service name (`db.namespace.svc.cluster.local`). |
| in a cluster | in another cluster, or on a VM | The cluster's DNS does not know the corporate name (ask for the zone to be forwarded, or use the IP). An egress firewall or NAT in front of the cluster. A database in another cluster has to be exposed there (LoadBalancer or NodePort) before anything outside can reach it. |
| on a VM or a Windows server | anywhere | The host firewall and the host's DNS. To diagnose a database that runs in Kubernetes it also needs that cluster's API address and a token (the Kubernetes attachment of the monitored server). |

With `networkPolicy.enabled`, two of this chart's own settings are the usual cause:

* `networkPolicy.databasePorts` must list the port of every monitored database. A SQL Server
  named instance without a fixed port cannot be listed at all: it needs UDP 1434 and a port SQL
  Server picks at start-up. Give the instance a fixed port.
* `networkPolicy.dns` names the resolvers the pods may ask. The defaults cover CoreDNS/kube-dns
  and OpenShift. NodeLocal DNSCache is a node address, not a pod, and has to be added:
  `--set 'networkPolicy.dns.extraPeers[0].ipBlock.cidr=169.254.20.10/32'`.

## Three things that will bite you if you skip them

**1. `taxonomy.key` is a one-way door.** It is generated on the first init, written once, and
never overwritten. Lose it and every encrypted detection step is permanently unreadable — a
database backup does **not** protect you. It lives on the persistent volume at `/data`, the PVC is
annotated `helm.sh/resource-policy: keep`, and the first thing to do after installing is:

```bash
kubectl -n dbexpertai exec deploy/dbexpertai-web -- cat /data/taxonomy.key
```

Store that where you store your other secrets — or skip the step entirely and supply the key
yourself, which is the better answer in production because it puts the key wherever your Secrets
are already backed up:

```bash
kubectl -n dbexpertai create secret generic tax-key   --from-literal=taxonomy.key="$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=')"
helm upgrade … --set taxonomyKey.existingSecret=tax-key
```

That mount is **read-only and authoritative**: the pods read the key from exactly that Secret,
so a pod can never borrow another install's key or generate a second one beside yours. The same
value is how you carry a key over from an Ubuntu install (`taxonomy.key` in its install folder, or in
`/etc/dbexpertai`; `/etc/dbdiagnostics` before the rename).

The init Job creates the key when none exists and then verifies that the detection content is
encrypted; it fails rather than finish an install without the key.

**2. The database and the role are yours to create.** The chart has no `CREATE DATABASE`
privilege and should not: a diagnostics tool holding that is a finding of its own. Run once as a
superuser:

```sql
CREATE ROLE dbexpert_adm LOGIN PASSWORD '…';
CREATE DATABASE dbanalytics OWNER dbexpert_adm;
```

**3. The scheduler is one replica, and the chart refuses to change it.** The Deployment
uses `strategy: Recreate`, so two schedulers cannot coexist. Two *would* collect every monitored database twice and race on
write-on-change state, where the onset timestamp is the data. There is no leader election to
arbitrate it, deliberately — the deployment shape **is** the guarantee.

## Licensing is per CLUSTER here, not per node

```bash
kubectl -n dbexpertai exec deploy/dbexpertai-web -- \
  /usr/local/bin/entrypoint.sh machine-code
```

The code is derived from the `kube-system` namespace UID: stable across reschedules, identical
from every replica, unique per cluster, and readable offline. The RBAC for it is one `get` on one
namespace.

An organization's licence reaches an install in one of two ways:

* **Online.** Activate the install with your community key (the activation screen). Then, signed
  in at app.dbexpert.ai, activate that install for your organization: an owner or admin of the
  organization approves, the install moves into the organization, and it runs on the
  organization's licence from its next licence check.
* **Offline.** Send the machine code above to your contact at dbexpert.ai and paste the
  organization licence key you receive on the activation screen or,
  later, under **Settings → License & cloud**. It is issued for that cluster and needs no
  connection.

A pod moves between nodes, so a node is not a usable licence identity. The pod reads the cluster
identity and **refuses to run licensed if it cannot**. `licensing.clusterIdentity=false` does
not make licensing node-locked; it leaves the identity unreadable.

## TLS

The pod serves HTTPS with a self-signed certificate, so logins and monitored-database credentials
are never in clear on the pod network. The Ingress therefore speaks HTTPS to the backend and
cannot verify that certificate (`proxy-ssl-verify: off` in the default annotations). To get a
verifiable hop, set `tls.existingSecret` to a Secret holding `tls.crt` and `tls.key` and drop that
annotation. Supply both halves: a certificate without its key is refused at startup, on purpose,
rather than silently self-signed over.

## Diagnosing databases in this cluster

With `platformDiagnostics.enabled` (the default), a Kubernetes-attached target can be diagnosed
with the pod's own ServiceAccount — nothing to mint, paste or rotate, and the credential cannot
expire into a silent 401 the way a stored token did. Attach a target with the namespace, workload
and label selector, and leave the token blank.

The role is read-only three times over: the code only issues `GET`, the spec validator refuses
anything outside a resource allowlist, and the ClusterRole grants no verb but `get`/`list` and no
access to Secrets at all. It is **not** the built-in `view` role, which also covers `pods/exec`
and `pods/portforward`.

## Upgrading

Back up first. An upgrade changes the database, and rolling back needs the database as it was
before:

```bash
# 1. The database. With your own PostgreSQL, use your normal backup, or:
pg_dump -h <your PostgreSQL host> -U dbexpert_adm -Fc -d dbanalytics -f dbanalytics-before-upgrade.dump

# 2. The key the detection content is encrypted with. A database backup does not include it.
kubectl -n dbexpertai exec deploy/dbexpertai-web -- cat /data/taxonomy.key > taxonomy.key
```

Keep both files together and off the cluster. The embedded database is for evaluation and has
no backup of its own. Then upgrade:

```bash
helm upgrade dbexpertai $CHART --version 1.2.26 --namespace dbexpertai --reset-then-reuse-values
```

`--reset-then-reuse-values` (Helm 3.14 or later), not `--reuse-values`: the plain form keeps the
*previous chart's* defaults too, so a setting a newer chart introduces does not exist and the
upgrade fails to render. Or pass your values file again with `-f`.

The order is enforced, not hoped for. The new init Job clears the "ready" mark, skips the dump
restore (the database is not empty), applies only migrations whose content hash changed,
re-encrypts and then marks the database ready for the new release. The new web and scheduler pods
wait for that mark, so the new release never runs on the old schema. Meanwhile:

* **Every `helm upgrade` restarts the pods**, also one that only changes a setting. Each upgrade
  has its own init Job, and the pods are tied to the Job rendered with them, so none of them can
  start on the mark the Job before it left.
* **Allow about ten minutes.** Also when no migration changed: the Job decrypts and
  re-encrypts the detection content every time. The old web pod keeps serving until the new one
  is ready.
* **On a cluster with more than one node the pods stay together.** The init Job, the web pod and
  the scheduler pod mount one `ReadWriteOnce` volume, which attaches to one node at a time, so
  the chart keeps the Job and the scheduler pod on the web pod's node (`persistence.sameNode`).
  When that node is drained they move to another node together and the volume follows; that
  took about five minutes on block storage. When a node dies and stays in the cluster as
  `NotReady`, the pods come back only once the dead node is deleted from the cluster
  (`kubectl delete node <name>`), because until then its volume and its web pod still count.
* **Charts up to `1.1.2-18` did not keep them together.** On a cluster with more than one node
  the scheduler pod could stay in `Init:0/1` after a first install while the UI worked, and an
  upgrade could hang with the init Job in `ContainerCreating`. Upgrading to a later chart is
  the fix for both. If an upgrade is already hanging, delete its init Job first
  (`kubectl -n <namespace> delete job -l app.kubernetes.io/component=init`).
* **The scheduler is down for the length of the migration.** Its Deployment is `Recreate`, so
  the old pod is gone and the new one is waiting. Collection resumes when the Job finishes.
* **The old web pods keep serving until the new ones are ready.** They are the previous release
  against a schema that is being migrated under them. Migrations are additive for that reason;
  expect a detection step to be unreadable for a moment while the taxonomy is re-encrypted.

Read the Job's log — the summary line is the only record of what the upgrade did to the schema:

```bash
kubectl -n dbexpertai get jobs
kubectl -n dbexpertai logs job/<the init job of this revision>
```

**Rolling back to an older image is not supported.** Migrations are not reversed, and a pod of
the older release would wait for a mark the newer database no longer carries. Restore the
database from the backup taken before the upgrade, then roll back.

Upgrading from a chart of v1.1.2.13 or earlier leaves that chart's hook Jobs
(`…-init-1`, `…-init-2`) behind, because Helm does not own hook resources. They are finished and
harmless; delete them with `kubectl delete job` when you no longer want their logs.

## Upgrading an install made before the rename

Before the rename this chart, its image and its scripts were called dbdiagnostics:
`oci://ghcr.io/dbexpertai/charts/dbdiagnostics`, `ghcr.io/dbexpertai/dbdiagnostics`,
`dbd-airgap-install.sh`, and in the examples namespace `dbdiagnostics` and release `dbd`.
An install made then keeps working, and keeps its names when it is upgraded:

* **Keep the namespace and the release name** it was installed with (`helm list -A` shows
  them, with chart `dbdiagnostics-…`).
* **Add `--set legacyName=dbdiagnostics`.** Every name the chart renders comes from its own
  name: the resources (`dbd-dbdiagnostics-web` …), the labels every selector matches, and the
  two volumes your database and `taxonomy.key` are on (`dbd-dbdiagnostics-data`,
  `pgdata-dbd-dbdiagnostics-postgresql-0`). With `legacyName` the chart renders all of them as
  before. Without it the upgrade would create new, empty volumes; the chart refuses it when it
  can see the old ones, and says which value to add. (`helm template` and a client-side dry run
  cannot see the cluster, so do not count on the refusal.)

  ```bash
  helm upgrade dbd oci://ghcr.io/dbexpertai/charts/dbexpertai --version 1.2.26 \
    --namespace dbdiagnostics --reset-then-reuse-values --set legacyName=dbdiagnostics \
    --set image.repository=ghcr.io/dbexpertai/dbexpertai --set image.tag=""
  ```

* **The image.** A values file that names `ghcr.io/dbexpertai/dbdiagnostics` must be changed: since
  v1.2.0 releases are published as `ghcr.io/dbexpertai/dbexpertai` only. A values file that pins `image.tag` to an
  older release must be changed, or the new chart runs the old program; `--set image.tag=""`
  takes the chart's own release.
* **Secrets and the key stay as they are.** `--reset-then-reuse-values` keeps the database
  password, the login-token secret and `taxonomyKey.existingSecret` of the release. Nothing is
  regenerated.
* **Air-gapped, installed with `dbd-airgap-install.sh`.** Run `dbexpertai-airgap-install.sh` from
  the new bundle, as for a new install. It finds the release (`helm list`, chart name), upgrades
  it in its own namespace under its own name with `legacyName=dbdiagnostics`, and takes the
  secrets from `dbd-secrets.env` (in the bundle folder, the folder above, an old bundle folder
  beside it, or `--secrets <file>`), or from the cluster when the file is gone. It never
  generates new secrets for an install that has some.

## What was tested

Every line below was run on a real cluster with the published chart and image. Nothing was built
on the cluster.

| Cluster | What ran |
|---|---|
| k3s on one Linux server | Install with the embedded PostgreSQL, activation with a community key, collection from a database pod. |
| Managed Kubernetes with two nodes, block storage and NetworkPolicy on (DigitalOcean) | Install; upgrades from `1.1.2-18` to `1.1.2-19` and to `1.1.2-20`, which kept the account, the activation and the monitored servers. |
| kubeadm with three nodes and Longhorn storage | Install. |
| k3s with all outbound traffic blocked | Install from an image and a chart carried in as files, activation with a pasted key. |

Monitored databases, running as pods in the same cluster: the connection test passed for
PostgreSQL, MySQL, MariaDB, SQL Server, MongoDB, ClickHouse, Oracle and IBM Db2. Collection was
confirmed for PostgreSQL and Db2. Under an Enterprise licence, a second monitored server and a
Kubernetes workload attachment that uses the pod's own ServiceAccount were added and read back.

Not tested: OpenShift, EKS, GKE and AKS, and Helm earlier than 3.14.

## What this image does not support

* **arm64.** The tarball is an x86_64 PyInstaller bundle. The macOS arm64 artifact is a different
  platform, not a substitute.

## The AI assistant

The assistant explains findings in plain words. It works with either of two things, and the image carries neither:

* **An AI of your own**: an Anthropic account, or any OpenAI-compatible service or server, also one
  in your network (a certificate from your company's own authority can be added, the key may be
  empty, and plain http works with a warning). With `networkPolicy.enabled` and a port other than
  443, add that port to `networkPolicy.extraEgress`. Connect it in Settings → AI. Nothing changes in the chart.
* **A small local model**, in a pod of its own. Allow it once, because it reserves 5 GB of memory:

  ```bash
  helm upgrade dbexpertai $CHART --version <the version you run> --namespace dbexpertai \
    --reset-then-reuse-values --set ai.localModel.enabled=true
  ```

  Then press Download in Settings → AI (3.4 GB from github.com, onto the data volume). Without
  internet, the same page lists the files and the `kubectl exec` command that copies them in.
  When no node has room for the pod it stays `Pending` and everything else goes on.

## What leaves the cluster

**No sensitive data ever reaches the internet.** Nothing read from the databases you monitor
leaves the cluster in readable form: no content, no query text, none of the names of databases,
hosts, users or applications found there, and none of their credentials. That holds with every
switch on. What the install does send is about the install itself, all of it over HTTPS to
app.dbexpert.ai:

| When | What is sent | Can it be avoided |
|---|---|---|
| The activation screen opens | One request for the app's health page, to see whether the emailed code can work from here. It carries nothing about the install. | Not needed: with no connection the screen offers the pasted key. |
| Activation with an emailed code | The email address you type, and the six-digit code. | Yes: get your community key at app.dbexpert.ai/activate on any device and paste it. Pasting sends nothing at this step; the pairing below follows when the install can reach the app. |
| Pairing with your dbexpert.ai account (after activation, or when an organization licence is installed online) | The community key or pairing token, the install's host name (in a pod, the pod name), its machine code, the operating system, and the release it runs with its build target and build date. | Yes: an offline licence key needs no connection at all. |
| The licence heartbeat (scheduler) | The install's own token for app.dbexpert.ai (issued at pairing), the release it runs with its build target and build date (so your account can show when a newer release exists) and, while the online monitor is on, the address of this console on your network if you entered one. No names; the count field it carries is always 0. | It stops by itself when the app cannot be reached; a paired licence then runs on its grace period, an offline key is unaffected. |
| The online monitor | **Off until an administrator turns it on.** Then: findings, with the names read from your systems replaced by stand-ins before they leave (`host-3f9q…`, `user-…`, `db-…`) and free text withheld. The table that maps stand-ins back to names never leaves the install. Sent as you typed it: the display name you gave a monitored server, unless it is a host name or an address. | It is off by default. Settings → License & cloud shows exactly what would be sent, and can download a report of it. |
| The assistant with a cloud AI provider | **Off until an administrator connects their own AI** (an Anthropic account, or any OpenAI-compatible service or server) in Settings → AI; the local model sends nothing. Then, when someone asks it to explain a finding: the published description of the check and its curated fix, the engine and its major version, the finding's status, severity and dates, and how many rows the check returned. No names of servers, databases, objects or users, no rows, no query text. The request goes from this install straight to your provider under your account; what happens to it there is your responsibility and your provider's, not dbexpertAI's. | Yes: leave it on the local model, or switch the assistant off. Settings → AI lists every request with exactly what was sent. |

A new install opens on the activation screen, so an install with no licence key does ask for the
connection once. A cluster that allows no egress at all still installs and runs.

## Air-gapped clusters

The cluster cannot pull from `ghcr.io`, so the chart and the images are carried in.

**The bundle (recommended).** Every release has one file with everything in it:
`dbexpertai-airgap-x64.tar.gz` on the release page
(<https://github.com/dbexpertai/dbdiagnostics/releases>), about 600 MB. It holds the chart, the
application image and the PostgreSQL image (linux/amd64, docker-archive), an SBOM of each image,
`SHA256SUMS`, a `README.txt`, and three scripts. Scan it, carry it in, and in the unpacked
folder:

```bash
bash dbexpertai-airgap-install.sh --registry <your registry>/<project>   # pushes both images there
# or, without a registry, after importing both .tar files on every node:
bash dbexpertai-airgap-install.sh --no-registry
```

The script checks the files, the cluster and its storage, creates and keeps the secrets
(`dbexpertai-secrets.env`, next to the files: keep it), installs with the embedded PostgreSQL and
waits until the console answers. `--dry-run` checks the files and renders the chart with your
settings, without touching the cluster or writing into the folder.
The same command upgrades an install made from an earlier bundle, keeping its names and
secrets (see [Upgrading an install made before the rename](#upgrading-an-install-made-before-the-rename)).
`bash dbexpertai-airgap-diagnose.sh` collects what support needs into one archive, reading no Secret.
`dbexpertai-airgap-download.sh` builds the same folder from the internet, for a team that prefers to
fetch it itself.

**By hand.** On a machine with internet access:

```bash
helm pull oci://ghcr.io/dbexpertai/charts/dbexpertai --version 1.2.26
TAG=$(helm show chart dbexpertai-*.tgz | awk '/^appVersion:/ {print $2}' | tr -d '"')
docker pull ghcr.io/dbexpertai/dbexpertai:$TAG
docker save ghcr.io/dbexpertai/dbexpertai:$TAG -o dbexpertai-image.tar
```

Carry `dbexpertai-*.tgz` and `dbexpertai-image.tar` to the cluster. Then make the image
available there, one of two ways:

* **A registry inside your network.** `docker load -i dbexpertai-image.tar`, tag and push it
  to that registry, and install with `--set image.repository=<your registry>/dbexpertai`
  (and `--set imagePullSecrets[0].name=<secret>` when the registry asks for a login).
* **k3s without a registry.** Import the file on every node:
  `sudo k3s ctr images import dbexpertai-image.tar`.

Install from the chart file instead of the address, with the same settings as in
[Quick start](#quick-start):

```bash
helm install dbexpertai ./dbexpertai-*.tgz \
  --namespace dbexpertai --create-namespace \
  --set postgresql.external.host=pg.internal \
  --set postgresql.external.password='…' \
  --set auth.jwtSecret="$(openssl rand -base64 48)"
```

The embedded PostgreSQL needs its image carried in the same way (`postgres:19-alpine`).

Activate by pasting a key: a community key from app.dbexpert.ai/activate, or an offline
organization licence issued for the machine code (`entrypoint.sh machine-code`), which works with
no connection by design. Leave the online monitor off. Nothing else is needed from the internet;
the connection check then shows app.dbexpert.ai as unreachable, which is the expected answer here.

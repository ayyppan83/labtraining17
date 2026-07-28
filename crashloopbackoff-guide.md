# CrashLoopBackOff: Triggering, Testing, and Production Scenarios

CrashLoopBackOff happens when a pod's container repeatedly crashes and Kubernetes keeps restarting it with exponential backoff. Here are several reliable ways to trigger it deliberately, useful for testing alerting, monitoring, or just learning how Kubernetes handles failures.

## Method 1: Container exits immediately (simplest)

Create a pod whose command exits right away with a non-zero code.

**Step 1** — Create the manifest:
```bash
cat <<EOF > crashloop-exit.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-exit
spec:
  containers:
  - name: crasher
    image: busybox
    command: ["sh", "-c", "echo Crashing now; exit 1"]
  restartPolicy: Always
EOF
```

**Step 2** — Apply it:
```bash
kubectl apply -f crashloop-exit.yaml
```

**Step 3** — Watch the status transition (Running → Error → CrashLoopBackOff):
```bash
kubectl get pod crashloop-exit -w
```

**Step 4** — Check the reason and backoff timing:
```bash
kubectl describe pod crashloop-exit
```
Look for `State: Waiting`, `Reason: CrashLoopBackOff`, and the `Last State: Terminated, Reason: Error`.

<img width="957" height="351" alt="image" src="https://github.com/user-attachments/assets/bcf23872-9d87-45aa-b336-dfc5f5d31a5a" />
# Understanding CrashLoopBackOff Behavior

This is exactly how **CrashLoopBackOff** behaves. The pod status changes as Kubernetes repeatedly tries to restart the failed container.

## What Happened

| Time | STATUS | Explanation |
|------|--------|-------------|
| Initial | `Error` | The container started, executed `exit 1`, and terminated immediately. |
| After repeated failures | `CrashLoopBackOff` | Kubernetes detected multiple consecutive failures and started applying exponential backoff before restarting the container again. |
| Next retry | `Running` | After waiting for the backoff period, Kubernetes attempted another restart. The container is running temporarily before crashing again. |

---

## Why This Happens

Your container is configured to run the following command:

```sh
sh -c "echo Crashing now; exit 1"
```

This command performs three actions:

1. Starts the container.
2. Prints **"Crashing now"**.
3. Exits with status code **1**, indicating failure.

Since the main process exits immediately, Kubernetes considers the container failed and restarts it according to the pod's restart policy (`Always` by default).

---

## Container Lifecycle

```text
Container starts
      │
      ▼
Prints "Crashing now"
      │
      ▼
exit 1
      │
      ▼
STATUS = Error
      │
      ▼
Kubernetes restarts it
      │
      ▼
Fails again
      │
      ▼
STATUS = CrashLoopBackOff
      │
      ▼
Waits (10s → 20s → 40s → 80s ...)
      │
      ▼
Attempts another restart
      │
      ▼
STATUS = Running (briefly)
      │
      ▼
Crashes again
```

---

## What You'll Observe

If you continuously watch the pod using:

```bash
kubectl get pod crashloop-exit -n test -w
```

you will typically see something similar to:

```text
NAME             READY   STATUS              RESTARTS
crashloop-exit   1/1     Running             0
crashloop-exit   0/1     Error               1
crashloop-exit   0/1     CrashLoopBackOff    2
crashloop-exit   1/1     Running             3
crashloop-exit   0/1     Error               4
crashloop-exit   0/1     CrashLoopBackOff    5
```

Notice that the **Restart Count** continues to increase with every failed restart.

---

## Understanding the Backoff

Kubernetes does **not** restart the container continuously without delay.

Instead, it waits progressively longer after each failure:

| Failure | Approximate Wait Time |
|----------|-----------------------|
| 1st | 10 seconds |
| 2nd | 20 seconds |
| 3rd | 40 seconds |
| 4th | 80 seconds |
| ... | Continues increasing (up to a maximum delay) |

This increasing delay is called **exponential backoff**, which is why the pod status becomes **CrashLoopBackOff**.

---

## Verify the Backoff Events

Run:

```bash
kubectl describe pod crashloop-exit -n test
```

Look for events similar to:

```text
Warning  BackOff  kubelet  Back-off restarting failed container crasher
```
<img width="1310" height="262" alt="image" src="https://github.com/user-attachments/assets/38fb94f9-8fe8-487a-9483-e263635bb3de" />

These events confirm that Kubernetes is delaying subsequent restart attempts because the container keeps failing.

---

## View the Container Logs

Since the container exits immediately, use:

```bash
kubectl logs crashloop-exit -n test --previous
```

Expected output:

```text
Crashing now
```

The `--previous` option retrieves logs from the most recently terminated container instance.

---

# Why the Pod Status Changes

Many users expect the pod to remain in **CrashLoopBackOff** continuously.

In reality, Kubernetes cycles through different states:

1. Waits for the backoff interval.
2. Starts the container again.
3. The pod briefly becomes **Running**.
4. The container exits with code `1`.
5. The pod becomes **Error**.
6. Kubernetes applies another backoff.
7. The pod returns to **CrashLoopBackOff**.

Therefore, while watching the pod, you'll observe transitions like:

```text
Running
   ↓
Error
   ↓
CrashLoopBackOff
   ↓
Running
   ↓
Error
   ↓
CrashLoopBackOff
```

This behavior is completely normal.

---

# Why This Is a Good Test Scenario

This simple pod is ideal for testing Kubernetes observability and automation because it consistently reproduces a CrashLoopBackOff condition.

It can be used to validate:

- Kubernetes restart behavior
- Monitoring platforms (e.g., IBM Instana)
- Alert generation based on restart count or pod status
- RCA (Root Cause Analysis) agents
- Automated remediation workflows

An RCA engine should identify:

- Container exited with **Exit Code: 1**
- Reason: **Application terminated**
- Kubernetes is repeatedly restarting the container
- Pod entered **CrashLoopBackOff**

Unlike an **OOMKilled** scenario, increasing CPU or memory limits will **not** resolve this issue because the application itself intentionally exits with a failure code. The application logic must be corrected to stop the CrashLoopBackOff.


******************************************************************************************************************
## Method 2: OOMKilled (memory limit crash)

Force the container to exceed its memory limit.

**Step 1**:
```bash
cat <<EOF > crashloop-oom.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-oom
spec:
  containers:
  - name: oom-crasher
    image: polinux/stress
    resources:
      limits:
        memory: "20Mi"
    command: ["stress", "--vm", "1", "--vm-bytes", "100M", "--vm-hang", "1"]
  restartPolicy: Always
EOF
```

**Step 2**:
```bash
kubectl apply -f crashloop-oom.yaml
```

**Step 3**:
```bash
kubectl get pod crashloop-oom -w
```
Look for `OOMKilled` in the `Reason` field once it starts looping.

<img width="396" height="250" alt="image" src="https://github.com/user-attachments/assets/581e60d4-1eed-4c3c-a9c2-f0bc79385da5" />

<img width="1310" height="223" alt="image" src="https://github.com/user-attachments/assets/6b87afa8-b932-4281-b934-da4eddb0b7d2" />

******************************************************************************************************************

## Method 3: Failing liveness probe

The app runs fine but the liveness probe fails, so kubelet kills and restarts it repeatedly.

**Step 1**:
```bash
cat <<EOF > crashloop-liveness.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-liveness
spec:
  containers:
  - name: bad-liveness
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    livenessProbe:
      exec:
        command: ["cat", "/nonexistent-file"]
      initialDelaySeconds: 2
      periodSeconds: 3
  restartPolicy: Always
EOF
```

**Step 2**:
```bash
kubectl apply -f crashloop-liveness.yaml
```

**Step 3**:
```bash
kubectl get pod crashloop-liveness -w
```
Liveness Probe

A liveness probe periodically checks whether the application is still healthy.
If it fails repeatedly:
Kubernetes assumes the application is unhealthy.
Kubernetes kills the container.
It starts a new one.
After multiple restarts, the pod enters CrashLoopBackOff.

Pod Lifecycle

## Pod Lifecycle

```mermaid
flowchart TD
    A[Running Container]
    B[Liveness Probe Executes]
    C[cat /nonexistent-file]
    D[Exit Code = 1]
    E[Probe Failed]
    F[Kubelet Kills Container]
    G[Container Restarted]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> B
```


******************************************************************************************************************
## Method 4: Bad image / missing dependency causing app crash

Use an image whose entrypoint depends on something that doesn't exist (e.g., wrong env var, missing config file).

**Step 1**:
```bash
cat <<EOF > crashloop-config.yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-config
spec:
  containers:
  - name: config-crasher
    image: nginx
    command: ["sh", "-c", "cat /etc/does-not-exist/config.conf"]
  restartPolicy: Always
EOF
```

**Step 2**:
```bash
kubectl apply -f crashloop-config.yaml
```

**Step 3**:
```bash
kubectl get pod crashloop-config -w
```

## General debugging commands (use on any of the above)

```bash
# See restart count and current state
kubectl get pod <pod-name>

# Full details including events and exit codes
kubectl describe pod <pod-name>

# Logs from the current crashing container
kubectl logs <pod-name>

# Logs from the PREVIOUS crashed instance (most useful)
kubectl logs <pod-name> --previous

# Watch events in real time
kubectl get events --field-selector involvedObject.name=<pod-name> --watch
```

## Cleanup after testing

```bash
kubectl delete pod crashloop-exit crashloop-oom crashloop-liveness crashloop-config
```

**Notes:**
- CrashLoopBackOff itself isn't an error state Kubernetes "throws" — it's the backoff behavior once a container fails repeatedly (exponential delay: 10s, 20s, 40s... up to 5 min).
- `restartPolicy: Always` (the default) is required for this loop to happen — `Never` or `OnFailure` behave differently.
- Method 1 is the fastest and most predictable for testing scripts/alerts; Method 3 is best if you want to simulate a "healthy app, bad probe config" scenario, which is a very common real-world cause.

---

# Production Scenarios That Cause CrashLoopBackOff

Here's a breakdown of realistic production scenarios that lead to CrashLoopBackOff, and what actually happens downstream when it occurs in a live environment.

## Common root causes in production

**1. Bad deployment / bad image push**
A new image version has a bug (missing dependency, broken startup script, wrong entrypoint) and gets rolled out via CI/CD. All new pods crash immediately after rollout.
*Real impact:* If `maxUnavailable` isn't configured carefully, the rollout can take down healthy pods before the bad ones are caught, causing a partial or full outage.

**2. Missing or changed ConfigMap/Secret**
An app expects a config file, env var, or secret (DB password, API key) that was deleted, renamed, or not yet propagated after a change.
*Real impact:* Sudden mass crash across all replicas of a service if the ConfigMap/Secret was shared cluster-wide or namespace-wide.

**3. Database or downstream dependency unreachable**
App has a hard dependency check on startup (DB connection, cache, message queue) and exits if it can't connect within a timeout.
*Real impact:* One failing dependency (e.g., RDS failover, network policy change, DNS issue) cascades into CrashLoopBackOff across every service that depends on it — looks like a full outage even though only one dependency failed.

**4. Resource limits too low → OOMKilled loop**
Memory limit set too conservatively, or a real memory leak in the app, causes the container to hit its limit under load and get OOMKilled repeatedly.
*Real impact:* Often only shows up during peak traffic or a specific batch job, so it "works in staging" and crashes in prod under real load.

**5. Liveness probe misconfiguration**
Probe timeout/threshold too aggressive for a slow-starting app (e.g., JVM apps with long GC pauses or big cache warm-up).
*Real impact:* App is actually healthy but kubelet kills it before it finishes starting — classic case of "prod pods keep restarting but logs look fine."

**6. Node-level resource pressure**
Node is under CPU/memory pressure from noisy-neighbor pods; kubelet starts throttling/evicting, and dependent pods can't get scheduled resources reliably.
*Real impact:* CrashLoopBackOff appears only on certain nodes, making it look pod-specific when it's actually a node/cluster capacity issue.

**7. Permission or security context issues**
New PodSecurityPolicy/PSA rule, a changed ServiceAccount, or missing RBAC permissions causes the app to fail auth calls or filesystem writes on startup.
*Real impact:* Usually appears right after a cluster upgrade or security policy rollout — every pod using that ServiceAccount fails simultaneously.

**8. Persistent Volume issues**
PVC fails to mount, is full, or has stale lock files from a previous crash; app can't start without writable storage.
*Real impact:* StatefulSets are especially vulnerable here — a single stuck volume can block the entire pod from ever starting, and restarts don't fix it because the underlying volume problem persists.

## What actually happens once it's in prod

- **Service degradation/outage** — if a Deployment loses too many healthy replicas at once, the Service has fewer (or zero) endpoints to route traffic to, causing 502/503s at the load balancer or ingress.
- **Cascading failures** — dependent microservices start timing out waiting on the crashing service, and retries/queues back up (thundering herd against the DB once pods finally recover).
- **HPA thrashing** — if CPU/memory metrics spike right before the crash, the Horizontal Pod Autoscaler may try to scale up, spinning up *more* crashing pods rather than helping.
- **Alert storms** — CrashLoopBackOff triggers cascading alerts (pod restarts, error rate, latency, node pressure) all at once, making root cause harder to isolate under pressure.
- **Rollback race conditions** — if a bad rollout is the cause, `kubectl rollout undo` needs to actually complete before the ReplicaSet stabilizes; if the previous ReplicaSet was scaled to 0 or garbage collected, rollback can fail too.
- **Increasing restart delay hides the real problem** — because of exponential backoff (up to 5 min), the pod may look "stuck" for a while even after the underlying issue (e.g., a bad secret) is fixed, confusing on-call engineers into thinking the fix didn't work.

## What to check first during an actual incident

```bash
# Get the exact reason and last exit code
kubectl describe pod <pod> | grep -A5 "Last State"

# Get logs from the crashed instance, not the new one
kubectl logs <pod> --previous

# Check if it's isolated to one node
kubectl get pods -o wide | grep CrashLoopBackOff

# Check recent changes to config/secrets that pod depends on
kubectl rollout history deployment/<name>
```

The single most useful habit in prod: **always check `--previous` logs first** — the current container may be too new to have logged anything useful, but the one that just died usually has the real error.

---

# Test Suite: Scripts for All 8 Production Scenarios

A full test suite was built covering all 8 scenarios: 8 YAML manifests plus a `run-tests.sh` runner script plus a README.

## Structure

```
crashloop-scenarios/
├── run-tests.sh              # main runner
├── manifests/
│   ├── 01-bad-image-rollout.yaml
│   ├── 02-missing-config-secret.yaml
│   ├── 03-dependency-unreachable.yaml
│   ├── 04-oomkilled.yaml
│   ├── 05-bad-liveness-probe.yaml
│   ├── 06-node-resource-pressure.yaml
│   ├── 07-permission-security-context.yaml
│   └── 08-pvc-issues.yaml
└── README.md
```

## Quick start (test cluster only — not prod)

```bash
chmod +x run-tests.sh
./run-tests.sh list
./run-tests.sh run 4        # e.g. run the OOMKilled scenario
./run-tests.sh clean 4      # tear it down
./run-tests.sh run all      # run everything sequentially
```

Each run creates resources in a `crashloop-test` namespace, waits ~45s for the crash loop to kick in, then automatically shows `kubectl get pods`, the `describe` state/reason, and `--previous` logs — the same diagnostic flow used on a real incident.

## Notes on running it

- **Scenario 4** (OOM) and **Scenario 6** (node pressure) genuinely consume CPU/memory — fine on a kind/minikube box, not something to point at a shared cluster.
- **Scenario 6** is the least deterministic one; it depends on your node size, so you may need to bump `--cpu`/`--vm-bytes` in that manifest if it doesn't trigger pressure on a bigger node.
- **Scenario 8** needs its `storageClassName` adjusted to whatever StorageClass actually exists in your cluster (`kubectl get sc`).

## Manifest 1: Bad image rollout

```yaml
# Scenario 1: Bad deployment / bad image push
# Simulates a CI/CD pipeline pushing an image whose entrypoint is broken.
# All new replicas crash right after rollout.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scenario1-bad-rollout
  labels:
    scenario: bad-image-rollout
spec:
  replicas: 3
  selector:
    matchLabels:
      app: scenario1
  template:
    metadata:
      labels:
        app: scenario1
    spec:
      containers:
      - name: app
        image: busybox
        # Simulates a broken entrypoint shipped in a bad release
        command: ["sh", "-c", "echo 'Starting app v2.1.0...'; echo 'FATAL: undefined symbol in libapp.so'; exit 127"]
      restartPolicy: Always
---
# To simulate the "previous good version" for a rollback test, apply this
# AFTER scenario1, then run: kubectl rollout undo deployment/scenario1-bad-rollout
```

## Manifest 2: Missing ConfigMap/Secret

```yaml
# Scenario 2: Missing or changed ConfigMap/Secret
# App expects a config file/env var that isn't there (deleted, renamed,
# not yet propagated). Simulates a config that gets deleted mid-flight.

# Step A: this ConfigMap exists first, pod starts healthy
apiVersion: v1
kind: ConfigMap
metadata:
  name: scenario2-app-config
data:
  APP_MODE: "production"
---
apiVersion: v1
kind: Pod
metadata:
  name: scenario2-missing-config
  labels:
    scenario: missing-config
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo Booting; echo APP_MODE=$APP_MODE; sleep 3600"]
    envFrom:
    - configMapRef:
        name: scenario2-app-config
  restartPolicy: Always

# Test flow (see run-tests.sh scenario2 function):
#   1. kubectl apply -f this file        -> pod runs fine
#   2. kubectl delete configmap scenario2-app-config
#   3. kubectl delete pod scenario2-missing-config   (force a restart to pick up missing config)
#   4. kubectl apply -f this file again WITHOUT the ConfigMap section
#      -> pod fails CreateContainerConfigError / crashes on missing env
```

## Manifest 3: Downstream dependency unreachable

```yaml
# Scenario 3: Database / downstream dependency unreachable
# App does a hard connection check on startup and exits if it can't connect.
# Points at a service that does not exist to simulate DB/queue being down.
apiVersion: v1
kind: Pod
metadata:
  name: scenario3-dep-unreachable
  labels:
    scenario: dependency-unreachable
spec:
  containers:
  - name: app
    image: busybox
    command:
    - sh
    - -c
    - |
      echo "Connecting to database at db.prod.svc.cluster.local:5432..."
      wget -q -T 3 -O- http://db-does-not-exist.default.svc.cluster.local:5432 || {
        echo "FATAL: could not connect to database after timeout";
        exit 1;
      }
  restartPolicy: Always
```

## Manifest 4: OOMKilled

```yaml
# Scenario 4: Resource limits too low -> OOMKilled loop
# Memory limit set too conservatively for the workload; container is
# killed by the kernel OOM killer once it exceeds the cgroup limit.
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scenario4-oomkilled
  labels:
    scenario: oomkilled
spec:
  replicas: 2
  selector:
    matchLabels:
      app: scenario4
  template:
    metadata:
      labels:
        app: scenario4
    spec:
      containers:
      - name: memory-hog
        image: polinux/stress
        resources:
          requests:
            memory: "10Mi"
          limits:
            memory: "20Mi"   # deliberately too low
        command: ["stress", "--vm", "1", "--vm-bytes", "100M", "--vm-hang", "1"]
      restartPolicy: Always
```

## Manifest 5: Bad liveness probe

```yaml
# Scenario 5: Liveness probe misconfiguration
# App is actually healthy but starts slowly (simulated with a sleep before
# the ready marker file is created). Probe fires before app is ready and
# kubelet kills a perfectly fine container, forever.
apiVersion: v1
kind: Pod
metadata:
  name: scenario5-bad-liveness
  labels:
    scenario: bad-liveness-probe
spec:
  containers:
  - name: slow-start-app
    image: busybox
    command:
    - sh
    - -c
    - |
      echo "Simulating slow JVM-style startup (warm-up = 30s)..."
      sleep 30
      touch /tmp/ready
      echo "App is now healthy, serving forever"
      sleep 3600
    livenessProbe:
      exec:
        command: ["cat", "/tmp/ready"]
      initialDelaySeconds: 5   # far too short for a 30s startup
      periodSeconds: 5
      failureThreshold: 1
  restartPolicy: Always
```

## Manifest 6: Node-level resource pressure

```yaml
# Scenario 6: Node-level resource pressure
# A noisy-neighbor deployment consumes most of a node's CPU/memory so that
# other pods scheduled there get starved/evicted. Requires a multi-pod
# node or a small kind/minikube node to see the effect clearly.
#
# Note: true node pressure is easiest to reproduce on a small cluster
# (e.g. kind/minikube with 1-2 CPUs). On large prod-sized nodes you may
# need to raise vm-bytes / cpu workers to actually trigger pressure.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: scenario6-noisy-neighbor
  labels:
    scenario: node-resource-pressure
spec:
  replicas: 1
  selector:
    matchLabels:
      app: scenario6-hog
  template:
    metadata:
      labels:
        app: scenario6-hog
    spec:
      containers:
      - name: resource-hog
        image: polinux/stress
        # No limits set on purpose -- consumes as much of the node as it can
        command: ["stress", "--cpu", "4", "--vm", "2", "--vm-bytes", "512M"]
---
# The victim pod: modest requests, gets starved/evicted when the node
# runs low on allocatable resources.
apiVersion: v1
kind: Pod
metadata:
  name: scenario6-victim
  labels:
    scenario: node-resource-pressure
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
    resources:
      requests:
        cpu: "250m"
        memory: "128Mi"
  restartPolicy: Always
```

## Manifest 7: Permission / security context issues

```yaml
# Scenario 7: Permission / security context issues
# Simulates a cluster-wide PodSecurity/PSP rule change: container is forced
# to run as non-root and with a read-only root filesystem, but the app
# tries to write to a path it no longer has permission for.
apiVersion: v1
kind: Pod
metadata:
  name: scenario7-permission-denied
  labels:
    scenario: permission-security-context
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
  containers:
  - name: app
    image: busybox
    command:
    - sh
    - -c
    - |
      echo "Starting app, writing PID file to /var/run/app.pid..."
      echo $$ > /var/run/app.pid || { echo "FATAL: permission denied writing to /var/run"; exit 1; }
      sleep 3600
    securityContext:
      readOnlyRootFilesystem: true
      allowPrivilegeEscalation: false
  restartPolicy: Always
```

## Manifest 8: Persistent Volume issues

```yaml
# Scenario 8: Persistent Volume issues
# Simulates an app that requires a writable volume, but the PVC is mounted
# read-only (e.g. misconfigured StorageClass / accessMode), so the app
# fails on startup trying to write its data/lock file.
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: scenario8-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Mi
  storageClassName: standard   # change to match your cluster's default SC
---
apiVersion: v1
kind: Pod
metadata:
  name: scenario8-pvc-issue
  labels:
    scenario: pvc-issues
spec:
  containers:
  - name: app
    image: busybox
    command:
    - sh
    - -c
    - |
      echo "Writing startup lock file to /data/app.lock..."
      echo locked > /data/app.lock || { echo "FATAL: cannot write to volume (read-only or full)"; exit 1; }
      sleep 3600
    volumeMounts:
    - name: data
      mountPath: /data
      readOnly: true   # deliberately mounted read-only -> write fails
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: scenario8-pvc
  restartPolicy: Always
```

## Runner script: run-tests.sh

```bash
#!/usr/bin/env bash
# ==============================================================================
# CrashLoopBackOff Scenario Test Suite
# ------------------------------------------------------------------------------
# Applies each of the 8 production CrashLoopBackOff scenarios one at a time,
# waits, shows you the pod state / describe / events, then lets you clean up.
#
# Usage:
#   ./run-tests.sh list                # show all scenarios
#   ./run-tests.sh run <1-8|all>       # run one scenario or all sequentially
#   ./run-tests.sh clean <1-8|all>     # delete resources for a scenario
#
# Requires: kubectl configured against a test cluster (kind/minikube/etc).
# DO NOT run against a real production cluster.
# ==============================================================================

set -euo pipefail
DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/manifests"
NAMESPACE="crashloop-test"

ensure_namespace() {
  kubectl get ns "$NAMESPACE" >/dev/null 2>&1 || kubectl create ns "$NAMESPACE"
}

wait_and_observe() {
  local label_selector=$1
  echo ">>> Waiting 45s for pods to start crash-looping..."
  sleep 45
  echo
  echo "=== kubectl get pods ==="
  kubectl -n "$NAMESPACE" get pods -l "$label_selector" -o wide
  echo
  echo "=== kubectl describe (first matching pod) ==="
  POD=$(kubectl -n "$NAMESPACE" get pods -l "$label_selector" -o jsonpath='{.items[0].metadata.name}' 2>/dev/null || true)
  if [ -n "${POD:-}" ]; then
    kubectl -n "$NAMESPACE" describe pod "$POD" | grep -A 10 -E "State:|Last State:|Reason:|Events:"
    echo
    echo "=== Previous container logs (kubectl logs --previous) ==="
    kubectl -n "$NAMESPACE" logs "$POD" --previous 2>/dev/null || echo "(no previous logs yet, container may still be on first attempt)"
  fi
}

scenario1() {
  echo "### Scenario 1: Bad deployment / bad image push ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/01-bad-image-rollout.yaml"
  wait_and_observe "app=scenario1"
  echo
  echo "Try a rollback with: kubectl -n $NAMESPACE rollout undo deployment/scenario1-bad-rollout"
}

scenario2() {
  echo "### Scenario 2: Missing/changed ConfigMap ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/02-missing-config-secret.yaml"
  echo ">>> Pod should be healthy now. Sleeping 10s..."
  sleep 10
  kubectl -n "$NAMESPACE" get pod scenario2-missing-config
  echo ">>> Deleting the ConfigMap to simulate it disappearing..."
  kubectl -n "$NAMESPACE" delete configmap scenario2-app-config
  echo ">>> Forcing a pod restart so it re-reads config on next start..."
  kubectl -n "$NAMESPACE" delete pod scenario2-missing-config --wait=false
  sleep 5
  kubectl -n "$NAMESPACE" run scenario2-missing-config --image=busybox --restart=Always \
    --command -- sh -c "echo Booting; echo APP_MODE=\$APP_MODE; sleep 3600" \
    --overrides='{"spec":{"containers":[{"name":"scenario2-missing-config","image":"busybox","command":["sh","-c","echo Booting; test -n \"$APP_MODE\" || (echo FATAL: APP_MODE not set && exit 1); sleep 3600"],"envFrom":[{"configMapRef":{"name":"scenario2-app-config"}}]}]}}' \
    --dry-run=client -o yaml | kubectl -n "$NAMESPACE" apply -f - || true
  wait_and_observe "run=scenario2-missing-config"
}

scenario3() {
  echo "### Scenario 3: Downstream dependency unreachable ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/03-dependency-unreachable.yaml"
  wait_and_observe "scenario=dependency-unreachable"
}

scenario4() {
  echo "### Scenario 4: Resource limits too low -> OOMKilled ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/04-oomkilled.yaml"
  wait_and_observe "app=scenario4"
}

scenario5() {
  echo "### Scenario 5: Liveness probe misconfiguration ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/05-bad-liveness-probe.yaml"
  wait_and_observe "scenario=bad-liveness-probe"
}

scenario6() {
  echo "### Scenario 6: Node-level resource pressure ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/06-node-resource-pressure.yaml"
  wait_and_observe "scenario=node-resource-pressure"
  echo "Check node conditions with: kubectl describe node <node-name> | grep -A5 Conditions"
}

scenario7() {
  echo "### Scenario 7: Permission / security context issues ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/07-permission-security-context.yaml"
  wait_and_observe "scenario=permission-security-context"
}

scenario8() {
  echo "### Scenario 8: Persistent Volume issues ###"
  kubectl -n "$NAMESPACE" apply -f "$DIR/08-pvc-issues.yaml"
  wait_and_observe "scenario=pvc-issues"
}

run_scenario() {
  case "$1" in
    1) scenario1 ;;
    2) scenario2 ;;
    3) scenario3 ;;
    4) scenario4 ;;
    5) scenario5 ;;
    6) scenario6 ;;
    7) scenario7 ;;
    8) scenario8 ;;
    all)
      for i in 1 2 3 4 5 6 7 8; do
        run_scenario "$i"
        echo -e "\n----------------------------------------\n"
      done
      ;;
    *) echo "Unknown scenario: $1"; exit 1 ;;
  esac
}

clean_scenario() {
  case "$1" in
    1) kubectl -n "$NAMESPACE" delete -f "$DIR/01-bad-image-rollout.yaml" --ignore-not-found ;;
    2) kubectl -n "$NAMESPACE" delete pod scenario2-missing-config --ignore-not-found
       kubectl -n "$NAMESPACE" delete configmap scenario2-app-config --ignore-not-found ;;
    3) kubectl -n "$NAMESPACE" delete -f "$DIR/03-dependency-unreachable.yaml" --ignore-not-found ;;
    4) kubectl -n "$NAMESPACE" delete -f "$DIR/04-oomkilled.yaml" --ignore-not-found ;;
    5) kubectl -n "$NAMESPACE" delete -f "$DIR/05-bad-liveness-probe.yaml" --ignore-not-found ;;
    6) kubectl -n "$NAMESPACE" delete -f "$DIR/06-node-resource-pressure.yaml" --ignore-not-found ;;
    7) kubectl -n "$NAMESPACE" delete -f "$DIR/07-permission-security-context.yaml" --ignore-not-found ;;
    8) kubectl -n "$NAMESPACE" delete -f "$DIR/08-pvc-issues.yaml" --ignore-not-found ;;
    all)
      for i in 1 2 3 4 5 6 7 8; do clean_scenario "$i"; done
      ;;
    *) echo "Unknown scenario: $1"; exit 1 ;;
  esac
}

list_scenarios() {
  cat <<EOF
1. Bad deployment / bad image push        (01-bad-image-rollout.yaml)
2. Missing/changed ConfigMap or Secret    (02-missing-config-secret.yaml)
3. Downstream dependency unreachable      (03-dependency-unreachable.yaml)
4. Resource limits too low (OOMKilled)    (04-oomkilled.yaml)
5. Liveness probe misconfiguration        (05-bad-liveness-probe.yaml)
6. Node-level resource pressure           (06-node-resource-pressure.yaml)
7. Permission / security context issues  (07-permission-security-context.yaml)
8. Persistent Volume issues               (08-pvc-issues.yaml)
EOF
}

main() {
  local cmd="${1:-}"
  case "$cmd" in
    list) list_scenarios ;;
    run)
      ensure_namespace
      run_scenario "${2:?Specify a scenario number (1-8) or 'all'}"
      ;;
    clean)
      clean_scenario "${2:?Specify a scenario number (1-8) or 'all'}"
      ;;
    *)
      echo "Usage: $0 {list|run <1-8|all>|clean <1-8|all>}"
      exit 1
      ;;
  esac
}


----------------------------------
# Production Scenarios That Cause CrashLoopBackOff

A pod enters **CrashLoopBackOff** when its container repeatedly crashes after starting, and Kubernetes keeps restarting it with an increasing delay (exponential backoff).

Below are the most common production scenarios that lead to CrashLoopBackOff.

---

# 1. Application Startup Failure (Most Common)

The application starts but encounters an unrecoverable error during initialization and exits.

### Examples

- Programming bug
- Unhandled exception
- Invalid startup arguments
- Missing configuration
- Failed initialization logic

Example logs:

```text
Starting Banking API...
Loading configuration...
Unhandled Exception: NullReferenceException
Application terminated
```

Result:

```text
Container exits with code 1
↓
Kubernetes restarts it
↓
CrashLoopBackOff
```

---

# 2. Database Connection Failure

Many applications require a database during startup.

If the database is unavailable or credentials are incorrect, the application exits.

### Examples

- PostgreSQL is down
- MySQL service unavailable
- Wrong hostname
- Wrong username/password
- Database port blocked

Example:

```text
Connecting to PostgreSQL...
Connection refused
Application exiting...
```

---

# 3. Missing or Incorrect Secrets

Applications often read passwords, API keys, and certificates from Kubernetes Secrets.

If the Secret is missing or contains incorrect values, the application may fail immediately.

Example:

```yaml
env:
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: postgres-secret
      key: password
```

If the Secret is deleted:

```text
Secret "postgres-secret" not found
```

Application exits.

---

# 4. Missing or Incorrect ConfigMap

Applications frequently load configuration from ConfigMaps.

Example:

```yaml
LOG_LEVEL=INFO
API_URL=https://payment-service
```

If a required configuration is missing:

```text
Missing property:
PAYMENT_API_URL
```

Application terminates.

---

# 5. Incorrect Environment Variables

An application expects certain environment variables during startup.

Example:

```text
JAVA_HOME not set
```

or

```text
Required variable:
REDIS_HOST missing
```

Application exits immediately.

---

# 6. OOMKilled (Out of Memory)

One of the most common production issues.

The container exceeds its memory limit.

Example:

```yaml
resources:
  limits:
    memory: 256Mi
```

Application requires:

```text
700Mi
```

Linux kills the process.

Pod status:

```text
Reason: OOMKilled
Exit Code: 137
```

Kubernetes restarts the container repeatedly.

---

# 7. Invalid Image or Application Version

A new deployment introduces a faulty image.

Examples

- Corrupted image
- Wrong image tag
- Incompatible application version
- Missing application files

Example:

```text
Starting application...
Required library not found
```

Application exits.

---

# 8. Application Bug After Deployment

A software defect introduced in a new release causes startup failure.

Example:

```text
Version 2.3 deployed
```

New code:

```java
config.get("database.url")
```

Configuration:

```text
database.url missing
```

Result:

```text
NullPointerException
```

Application crashes.

---

# 9. Failed Dependency

The application depends on another service.

Examples

- Kafka unavailable
- Redis unavailable
- RabbitMQ unavailable
- Elasticsearch unavailable
- External REST API unavailable

Logs:

```text
Connecting to Kafka...
Connection timeout
Exiting...
```

Application terminates.

---

# 10. Certificate or TLS Problems

Applications requiring TLS may fail if certificates are invalid.

Examples

- Expired certificate
- Missing certificate
- Wrong certificate path
- Invalid CA bundle

Example:

```text
TLS handshake failed
```

Application exits.

---

# 11. File or Volume Mount Problems

The application expects files that are not present.

Examples

- Missing configuration file
- Missing certificate
- Persistent Volume not mounted

Logs:

```text
Cannot find:
/etc/config/application.yaml
```

Application exits.

---

# 12. Permission Issues

The container does not have permission to access required files.

Examples

- Read-only filesystem
- Incorrect file ownership
- SecurityContext restrictions

Logs:

```text
Permission denied:
/var/log/application.log
```

Application exits.

---

# 13. Incorrect Liveness Probe

A very common Kubernetes configuration issue.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
```

Application startup time:

```text
60 seconds
```

Kubernetes checks after only 5 seconds.

Health check fails.

Kubernetes kills the container.

It restarts and repeats the cycle.

---

# 14. Startup Probe Misconfiguration

Startup probes prevent liveness checks until the application finishes initializing.

If configured incorrectly, Kubernetes kills the application before it becomes ready.

Example:

```yaml
startupProbe:
  failureThreshold: 3
  periodSeconds: 5
```

Application needs:

```text
45 seconds
```

Probe fails.

Container restarts continuously.

---

# 15. Wrong Command or Entrypoint

Deployment specifies an incorrect startup command.

Example:

```yaml
command:
- start-app
```

Actual executable:

```text
/start.sh
```

Logs:

```text
exec: start-app: not found
```

Container exits immediately.

---

# 16. License Validation Failure

Enterprise software may require a valid license.

Examples

- Expired license
- Invalid license
- Missing license server

Logs:

```text
License validation failed
```

Application exits.

---

# 17. Port Already in Use

The application cannot bind to the required port.

Example:

```text
Error:
Address already in use
```

Application terminates.

---

# 18. Storage Issues

Applications requiring persistent storage may fail.

Examples

- Disk full
- Persistent Volume unavailable
- Read-only filesystem

Logs:

```text
No space left on device
```

Application exits.

---

# 19. Security Policy Violations

Security restrictions prevent the application from starting.

Examples

- Pod Security Admission
- SELinux restrictions
- AppArmor profile
- Seccomp profile

Logs:

```text
Operation not permitted
```

Application exits.

---

# 20. Manual or Accidental Configuration Changes

Human errors frequently cause CrashLoopBackOff.

Examples

- Wrong ConfigMap
- Wrong Secret
- Wrong image tag
- Incorrect Helm values
- Incorrect resource limits

Application starts with invalid configuration and crashes repeatedly.

---

# Summary Table

| Scenario | Typical Exit Reason |
|----------|---------------------|
| Application bug | Exit Code 1 |
| Missing Secret | Configuration error |
| Missing ConfigMap | Configuration error |
| Database unavailable | Connection failure |
| Dependency unavailable | Connection timeout |
| OOMKilled | Exit Code 137 |
| Invalid image | Startup failure |
| Wrong command | Executable not found |
| Wrong environment variables | Initialization failure |
| Liveness probe failure | Container killed by Kubernetes |
| Startup probe failure | Container killed during startup |
| Permission issue | Permission denied |
| Volume mount failure | Missing files |
| TLS/Certificate issue | TLS handshake failure |
| License validation failure | License error |
| Storage full | No space left on device |
| Security policy violation | Operation not permitted |
| Port conflict | Address already in use |
| Manual configuration mistake | Various startup failures |

---

# Which Scenarios Can Be Automatically Remediated?

| Scenario | Can Automation Fix It? | Example Remediation |
|----------|------------------------|---------------------|
| OOMKilled | ✅ Yes | Increase memory limits |
| Wrong liveness probe | ✅ Yes | Increase initial delay or timeout |
| Wrong startup probe | ✅ Yes | Adjust probe configuration |
| Failed pod due to transient issue | ✅ Yes | Restart pod |
| Image pull issue (temporary) | ✅ Sometimes | Retry deployment |
| Storage temporarily unavailable | ✅ Sometimes | Restart after storage recovery |
| Missing Secret | ❌ Usually No | Requires creating or restoring the Secret |
| Missing ConfigMap | ❌ Usually No | Requires configuration changes |
| Database unavailable | ❌ No | Restore database connectivity |
| Application bug | ❌ No | Fix and redeploy the application |
| Wrong application code | ❌ No | New application release required |
| License expired | ❌ No | Renew or replace the license |
| Invalid certificate | ❌ No | Replace or renew the certificate |

---

## In Your IBM Instana + RCA Remediation Agent Setup

A typical automated workflow would look like this:

```text
Pod enters CrashLoopBackOff
        │
        ▼
Instana detects repeated restarts
        │
        ▼
RCA Agent gathers:
  • kubectl describe pod
  • kubectl logs --previous
  • kubectl get events
        │
        ▼
Determine root cause
        │
        ├── OOMKilled
        │      └── Increase memory → Restart Pod
        │
        ├── Probe Misconfiguration
        │      └── Update probe settings → Restart Pod
        │
        ├── Application Exit Code 1
        │      └── Recommend developer investigation
        │
        ├── Missing Secret/ConfigMap
        │      └── Recommend restoring configuration
        │
        └── Dependency Failure
               └── Recommend checking dependent services
```

In production, **OOMKilled**, **application startup failures**, **configuration issues (Secrets/ConfigMaps)**, **dependency failures**, and **probe misconfigurations** account for the vast majority of CrashLoopBackOff incidents.
```

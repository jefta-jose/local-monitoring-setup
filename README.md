
---

# 🐳 Setting up Prometheus, Grafana, and Loki on a Local Kubernetes (kind) Cluster using Helm

Running observability tools locally is one of the best ways to understand how real production Kubernetes systems are monitored. In this guide, we’ll deploy a full observability stack using:

* Prometheus (metrics)
* Grafana (visualization)
* Loki (logs)
* Promtail (log shipping)

on a local `kind` Kubernetes cluster.

This setup closely mirrors production environments used in DevOps and platform engineering teams.

---

# 🧠 Why Helm Charts?

Instead of manually writing dozens of Kubernetes YAML files, we use **Helm charts**, which are like package managers for Kubernetes.

Helm allows you to:

* Install complex applications with a single command
* Version and upgrade infrastructure easily
* Reuse community-maintained configurations

Think of it like:

```text
apt / npm / pip → but for Kubernetes
```

---

# 📦 1. Helm Components We Are Using

We use two main community-maintained charts:

* **Prometheus Stack → kube-prometheus-stack**

  * Includes Prometheus, Grafana, Alertmanager, node exporters, and kube-state-metrics

* **Loki Stack**

  * Includes Loki (log storage) and Promtail (log collector)

Grafana is already bundled inside the Prometheus stack, so we don’t install it separately.

---

# 🌐 2. Add Helm Repositories

A **Helm repository** is simply a remote storage location (like GitHub for charts) where Kubernetes applications are stored.

Before installing anything, we must tell Helm where to find these charts:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo add grafana https://grafana.github.io/helm-charts

helm repo update
```

### Why this step is required

Without adding these repositories:

* Helm does not know where `kube-prometheus-stack` or `loki-stack` live
* You will get a “chart not found” error

---

# 📁 3. Create a Monitoring Namespace

Namespaces isolate resources inside Kubernetes.

We create one for all observability tools:

```bash
kubectl create namespace monitoring
```

---

# 📊 4. Install Prometheus + Grafana Stack

```bash
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring
```

---

## ❓ Why does the release name not match the chart name?

This is a common confusion.

* `kube-prometheus-stack` → **chart name**
* `monitoring` → **release name (your choice)**

So you're basically saying:

> “Install this chart and call this deployment `monitoring`”

You can name it anything like:

* `obs-stack`
* `monitoring`
* `prod-monitoring`

---

## ⏳ Why installation takes time

This step is slow because Helm is:

* Pulling multiple Docker images (Prometheus, Grafana, etc.)
* Creating StatefulSets (Prometheus + Alertmanager)
* Creating Persistent Volumes
* Setting up service discovery across Kubernetes

So pods may stay in states like:

* `ContainerCreating`
* `Init:0/1`

This is normal during bootstrapping.

Check status:

```bash
kubectl get pods -n monitoring
```

---

# 📜 5. Install Loki + Promtail

Now we install logging components:

```bash
helm install loki grafana/loki-stack \
  -n monitoring
```

---

## ❓ Why is this different from helm repo add?

Because:

* `helm repo add` → defines *where charts come from*
* `helm install` → actually deploys the application

So they are two completely different phases:

1. Register sources
2. Install software

---

## 📦 What gets installed here?

* Loki → stores logs
* Promtail → collects logs from Kubernetes nodes
* Optional Fluent-bit (depending on configuration)

---

# 🚀 6. Access Grafana

Grafana runs inside the cluster, so we expose it locally using port-forwarding:

```bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

Then open:

```text
http://localhost:3000
```

---

## 🤖 Automating port-forward (IMPORTANT)

Instead of manually running port-forward every time, we can automate it.

### Step 1: Create script

At the root of your system:

```bash
touch port_forward_grafana.sh
```

Add:

```bash
kubectl port-forward svc/monitoring-grafana 4000:80 -n monitoring
```

---

### Step 2: Make it executable

```bash
chmod +x ./port_forward_grafana.sh
```

---

### Step 3: Auto-run on terminal startup

Add this to `.bashrc`:

```bash
# port forward grafana
~/port_forward_grafana.sh > /dev/null 2>&1 &
```

---

## ⚠️ Important note

This will automatically run every time you open a terminal.

So:

* If port 4000 is already in use → it will fail silently
* It may spawn duplicate processes if not controlled

In production setups, this is usually handled by:

* systemd services
* Kubernetes Ingress
* port forwarding tools like `kubefwd`

But for local DevOps learning, this is perfectly fine.

---

# 🔐 7. Get Grafana Login Credentials

Default username:

```text
admin
```

Get password:

```bash
kubectl get secret monitoring-grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

---

# 🔍 8. Verify Data Sources in Grafana

Inside Grafana:

* Go to **Connections → Data Sources**
* You should see:

  * Prometheus
  * Loki

---

## If Loki is missing

Manually add:

```text
http://loki:3100
```

---

# 📊 9. Test Logs in Loki

Create a test workload:

```bash
kubectl create deployment log-generator \
  --image=busybox \
  -- /bin/sh -c "while true; do echo hello-loki; sleep 2; done"
```

Then in Grafana:

* Go to **Explore**
* Select **Loki**
* Run query:

```logql
{namespace="default"}
```

You should now see logs streaming in.

---

# 🏗️ Architecture Overview

```text
Applications
     ↓
Promtail
     ↓
Loki  ←→ Grafana

Metrics
     ↓
Prometheus ←→ Grafana
```

---

# 🛠️ Useful Commands

### View all resources

```bash
kubectl get all -n monitoring
```

### View services

```bash
kubectl get svc -n monitoring
```

### Watch pods live

```bash
kubectl get pods -n monitoring -w
```

---

# 🧹 Cleanup

```bash
helm uninstall monitoring -n monitoring
helm uninstall loki -n monitoring
```

---

# 🎯 Why This Matters (DevOps Perspective)

This setup teaches real-world skills used in production:

* Kubernetes observability design
* Metrics vs logs separation
* Helm-based deployments
* Service discovery
* Namespace isolation
* Monitoring architecture

These are exactly the kinds of systems used in platform engineering teams.

---

### upgrade the kube-prometheus-stack
```
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
   -n monitoring \
   -f grafana-ingress-values.yaml
```
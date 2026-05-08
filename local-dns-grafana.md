
---

# Step 1. kube-prometheus-stack values file

Create:

```bash id="vzv3qq"
touch grafana-ingress-values.yaml
```

Overwride the below section:

```yaml id="5ocv9v"
grafana:
  ingress:

```

---

# Why this works

Inside the Helm chart, Grafana already has templates like:

```text id="rxgcz4"
templates/grafana/ingress.yaml
```

The chart conditionally creates the ingress if:

```yaml id="9zbyth"
grafana:
  ingress:
    enabled: true
```

---

# Step 2. Upgrade the existing Helm release

This is the important part.

You do NOT reinstall.

You update the existing release:

```bash id="74bb8q"
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f grafana-ingress-values.yaml
```

---

# Why `upgrade` instead of `install`

Because:

```text id="j9z6ow"
install  -> creates new release
upgrade  -> updates existing release
```

Helm compares:

* current release state
* new values

and applies only the differences.

Very similar to Terraform plan/apply behavior.

---

# Step 3. Verify ingress creation

Check:

```bash id="4ld1cm"
kubectl get ingress -n monitoring
```

You should see something like:

```text id="h3nmd3"
NAME                CLASS   HOSTS            ADDRESS
monitoring-grafana  nginx   grafana.local.com
```

---

# Step 4. Add local DNS mapping {IMPORTANT!}

Now map the hostname locally.

Edit:

```bash id="jgx63n"
sudo nano /etc/hosts
```

Add:

```text id="uxj90l"
127.0.0.1 grafana.local.com
```

---

# Step 5. Access Grafana

Now open:

```text id="92q2c0"
http://grafana.local.com
```

No port forwarding needed anymore.

---

# Why this mimics production properly

Production usually works like:

```text id="xtl5uv"
DNS
 ↓
Load Balancer
 ↓
Ingress Controller
 ↓
Service
 ↓
Pods
```

Your local kind setup now behaves similarly:

```text id="mq56iw"
/etc/hosts
 ↓
NGINX Ingress Controller
 ↓
Grafana Service
 ↓
Grafana Pod
```

This is an extremely strong local Kubernetes architecture setup for learning platform engineering.

---
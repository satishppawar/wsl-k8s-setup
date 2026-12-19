# Phase 3 Lab: Probes, Resource Quotas, HPA & Helm

Hands-on lab covering container health checks, CPU/memory limits, Horizontal Pod Autoscaling (HPA) under load, and multi-environment Helm deployments inside the `lab-phase3` namespace.

---

## 1. Prerequisites & Namespace Setup

Enable `metrics-server` in Minikube and isolate resources inside `lab-phase3`:

```bash
minikube addons enable metrics-server

kubectl create namespace lab-phase3 --dry-run=client -o yaml | tee 00-namespace.yaml | kubectl apply -f -
kubectl config set-context --current --namespace=lab-phase3
```

---

## 2. Probes, Resource Limits & Horizontal Pod Autoscaler

Apply `01-probes-hpa.yaml` to deploy `php-apache` with readiness/liveness probes, CPU/memory bounds, and an HPA targeting `50%` CPU utilization (`1` to `5` replicas):

```bash
kubectl apply -f 01-probes-hpa.yaml
kubectl get pods,hpa -n lab-phase3
```

### Trigger Live Load Scaling
1. **Monitor scaling in a second terminal tab:**
   ```bash
   kubectl get hpa,pods -n lab-phase3 -w
   ```
2. **Generate HTTP load in your primary terminal tab:**
   ```bash
   kubectl run load-generator --rm -it --restart=Never --image=busybox:1.36 -n lab-phase3 -- \
     /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache-svc; done"
   ```
3. Press `Ctrl + C` in the load generator tab once replicas scale up to `5` to watch HPA scale back down.

---

## 3. Custom Helm Chart Lifecycle

Scaffold a chart and manage `dev` vs. `prod` configurations using value override files:

```bash
# Scaffold chart
helm create custom-web

# Install with dev overrides (1 replica)
helm install my-web ./custom-web -f values-dev.yaml -n lab-phase3
helm list -n lab-phase3

# Upgrade to prod overrides (3 replicas)
helm upgrade my-web ./custom-web -f values-prod.yaml -n lab-phase3
kubectl get pods -l app.kubernetes.io/instance=my-web -n lab-phase3

# Inspect history and roll back to revision 1
helm history my-web -n lab-phase3
helm rollback my-web 1 -n lab-phase3
```

---

## 4. Cleanup

Remove the entire lab namespace and reset your default context:

```bash
kubectl delete namespace lab-phase3
kubectl config set-context --current --namespace=default
```

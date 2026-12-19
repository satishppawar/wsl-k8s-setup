# Kubernetes Study Notes & YAML Reference

## Phase 1: Core Architecture & Workloads
- **Control Plane:** `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`
- **Worker Node:** `kubelet`, `kube-proxy`, Container Runtime (`containerd`)
- **Pod:** Smallest deployable unit; ephemeral IP and storage.
- **Deployment:** Manages stateless Pods via a `ReplicaSet` (rolling updates & rollbacks).
- **Service:** Stable DNS & virtual IP (`ClusterIP`, `NodePort`, `LoadBalancer`) routing via Labels & Selectors.

### Phase 1 Commands
```bash
kubectl apply -f phase1-app.yaml
kubectl port-forward svc/web-svc 8080:80
kubectl set image deployment/web-app nginx=nginx:1.27-alpine
kubectl rollout status deployment/web-app
kubectl rollout undo deployment/web-app
```

---

## Phase 2: Configuration, Storage & Ingress
- **ConfigMap:** Non-confidential config data and environment variables.
- **Secret:** Sensitive credentials encoded in Base64 (`stringData` auto-encodes).
- **PV / PVC / StorageClass:** Persistent storage lifecycle surviving Pod restarts.
- **Ingress:** Layer-7 HTTP/HTTPS reverse proxy routing host/path rules to `ClusterIP` Services (requires `minikube addons enable ingress` and `minikube tunnel`).

---

## Phase 3: Health Probes, Scaling & Helm
- **Liveness Probe:** Restarts frozen containers on failure.
- **Readiness Probe:** Removes unready Pods from Service load-balancing until healthy.
- **Requests & Limits:** `requests` reserve minimum CPU/RAM; exceeding memory `limits` causes `OOMKilled`.
- **HPA:** `kubectl autoscale deployment web-app --cpu-percent=50 --min=2 --max=6`
- **Helm:** `helm create`, `helm install`, `helm upgrade`, `helm rollback`, `helm uninstall`

---

## Phase 4: Security & Troubleshooting Matrix

| Status | Cause | Fix |
| :--- | :--- | :--- |
| **`Pending`** | Insufficient CPU/RAM or unbound PVC | `kubectl describe pod <name>` (check Events) |
| **`ImagePullBackOff`** | Invalid image tag or private registry auth | `kubectl describe pod <name>` |
| **`CrashLoopBackOff`** | App crashes on startup | `kubectl logs <name> --previous` |
| **`OOMKilled`** | Container exceeded memory `limits` | Increase `resources.limits.memory` |

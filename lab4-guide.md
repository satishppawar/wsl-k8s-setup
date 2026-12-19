# Phase 4 Hands-On Lab covering RBAC (Role-Based Access Control), NetworkPolicies, and hands-on Pod failure troubleshooting,

isolated inside a dedicated lab-phase4 namespace under ~/wsl-k8s-setup/k8s-labs/phase4.

# Step 1: Create Lab Directory & lab-phase4 Namespace

```sh
bash
mkdir -p ~/wsl-k8s-setup/k8s-labs/phase4 && cd ~/wsl-k8s-setup/k8s-labs/phase4

kubectl create namespace lab-phase4 --dry-run=client -o yaml | tee 00-namespace.yaml | kubectl apply -f -
kubectl config set-context --current --namespace=lab-phase4
```

# Step 2: Configure RBAC (ServiceAccount, Role & RoleBinding)

Create a restricted ServiceAccount (pod-reader-sa) that can only read Pods (get, list, watch) inside lab-phase4—and test that Kubernetes blocks it from reading Secrets or modifying deployments:
```sh
cat << 'EOF' > 01-rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader-sa
  namespace: lab-phase4
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader-role
  namespace: lab-phase4
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: lab-phase4
subjects:
  - kind: ServiceAccount
    name: pod-reader-sa
    namespace: lab-phase4
roleRef:
  kind: Role
  name: pod-reader-role
  apiGroup: rbac.authorization.k8s.io
EOF
```
```
kubectl apply -f 01-rbac.yaml
```

Verify Permissions with kubectl auth can-i

Test what pod-reader-sa is allowed vs. denied to do:

```sh
# Should output: yes
kubectl auth can-i list pods --as=system:serviceaccount:lab-phase4:pod-reader-sa -n lab-phase4

```sh
# Should output: no
kubectl auth can-i get secrets --as=system:serviceaccount:lab-phase4:pod-reader-sa -n lab-phase4
```sh
kubectl auth can-i delete pods --as=system:serviceaccount:lab-phase4:pod-reader-sa -n lab-phase4
```
# Step 3: Restrict Pod Traffic with a NetworkPolicy

Deploy a protected backend Pod (role=backend) and a NetworkPolicy that only allows traffic from Pods labeled access=granted:
(Note: Minikube's default CNI (kindnet) does not enforce NetworkPolicies unless started with --cni=calico or --cni=cilium, so this lab validates the YAML structure and selector logic.)

```sh
cat << 'EOF' > 02-network-policy.yaml
apiVersion: v1
kind: Pod
metadata:
  name: backend-db
  namespace: lab-phase4
  labels:
    role: backend
spec:
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-db-svc
  namespace: lab-phase4
spec:
  selector:
    role: backend
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-allow-authorized
  namespace: lab-phase4
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: granted
      ports:
        - protocol: TCP
          port: 80
EOF
```
```sh
kubectl apply -f 02-network-policy.yaml
kubectl get networkpolicy,pods -n lab-phase4
```

## Step 4: Hands-On Failure Troubleshooting Lab

Deploy three intentionally broken Pods to practice diagnosing the most common Kubernetes production failures:
```sh
cat << 'EOF' > 03-broken-pods.yaml
# 1. ImagePullBackOff (non-existent image tag)
apiVersion: v1
kind: Pod
metadata:
  name: broken-image-pod
  namespace: lab-phase4
spec:
  containers:
    - name: web
      image: nginx:does-not-exist-999
---
# 2. CrashLoopBackOff (container exits immediately with error code 1)
apiVersion: v1
kind: Pod
metadata:
  name: broken-crash-pod
  namespace: lab-phase4
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["/bin/sh", "-c", "echo 'Fatal config error!' && exit 1"]
---
# 3. Pending (requests 64 CPU cores, exceeding node capacity)
apiVersion: v1
kind: Pod
metadata:
  name: broken-pending-pod
  namespace: lab-phase4
spec:
  containers:
    - name: heavy
      image: nginx:alpine
      resources:
        requests:
          cpu: "64"
EOF

```sh
kubectl apply -f 03-broken-pods.yaml
kubectl get pods -n lab-phase4
```

## Diagnose Each Failure

1. Diagnose broken-image-pod (ImagePullBackOff):bash
kubectl describe pod broken-image-pod -n lab-phase4 | tail -n 10
Use code with caution.
2. Diagnose broken-crash-pod (CrashLoopBackOff):bash
kubectl logs broken-crash-pod -n lab-phase4 --previous
Use code with caution.
3. Diagnose broken-pending-pod (Pending):bash
kubectl describe pod broken-pending-pod -n lab-phase4 | tail -n 10
Use code with caution.

Step 5: Save to GitHub & Clean Up

1. Commit Phase 4 lab files to your GitHub repository:bash
cd ~/wsl-k8s-setup
git add k8s-labs/phase4
git commit -m "Add Phase 4 lab manifests (RBAC, NetworkPolicy, Troubleshooting)"
git push
Use code with caution.
2. Tear down lab-phase4 and switch back to default:bash
kubectl delete namespace lab-phase4
kubectl config set-context --current --namespace=default
Use code with caution.
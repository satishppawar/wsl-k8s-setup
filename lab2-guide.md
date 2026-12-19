# Phase 2 lab (ConfigMaps, Secrets, PersistentVolumeClaims, and Ingress routing)

In this Phase 2 Hands-On Lab, you will build a stateful multi-tier application on Minikube using ConfigMaps, Secrets, a PersistentVolumeClaim (PVC), and NGINX Ingress routing.

## Prerequisites Check

Before starting, ensure your Minikube cluster is running with the ingress addon enabled:

```sh
minikube status
minikube addons enable ingress
```

## cleanup

```sh
cd ~/wsl-k8s-setup/k8s-labs/phase2
kubectl delete -f . --ignore-not-found
```


### Step 1: Create Lab Directory, ConfigMap & Secret

Create a dedicated workspace and define non-sensitive configuration (ConfigMap) alongside sensitive credentials (Secret):

```sh
mkdir -p ~/wsl-k8s-setup/k8s-labs/phase2 
cd ~/wsl-k8s-setup/k8s-labs/phase2

# 0. Namespace definition
cat << 'EOF' > 00-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: lab-phase2
EOF

# 1. ConfigMap & Secret
cat << 'EOF' > 01-config-secret.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: lab-phase2
data:
  WELCOME_MESSAGE: "Hello from Kubernetes Phase 2!"
  POSTGRES_DB: "appdb"
  POSTGRES_USER: "appuser"
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
  namespace: lab-phase2
type: Opaque
stringData:
  POSTGRES_PASSWORD: "SuperSecretPassword123!"
EOF

# 2. PostgreSQL with PersistentVolumeClaim
cat << 'EOF' > 02-postgres-storage.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: lab-phase2
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-db
  namespace: lab-phase2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          envFrom:
            - configMapRef:
                name: app-config
            - secretRef:
                name: app-secret
          volumeMounts:
            - name: pg-storage
              mountPath: /var/lib/postgresql/data
      volumes:
        - name: pg-storage
          persistentVolumeClaim:
            claimName: postgres-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: postgres-svc
  namespace: lab-phase2
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
EOF

# 3. Frontend, API & NGINX Ingress
cat << 'EOF' > 03-apps-ingress.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-app
  namespace: lab-phase2
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: hashicorp/http-echo:1.0
          args:
            - "-text=Frontend Service - Loaded from ConfigMap!"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
  namespace: lab-phase2
spec:
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-app
  namespace: lab-phase2
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: hashicorp/http-echo:1.0
          args:
            - "-text={\"status\": \"ok\", \"service\": \"backend-api\"}"
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
  namespace: lab-phase2
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 5678
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: lab-ingress
  namespace: lab-phase2
spec:
  ingressClassName: nginx
  rules:
    - host: lab.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
EOF
```
```sh
# 1. Apply namespace and all Phase 2 manifests

kubectl apply -f 00-namespace.yaml
kubectl apply -f .


# 2. Switch your active default namespace to lab-phase2
kns lab-phase2

# 3. Verify all resources inside lab-phase2
kubectl get pvc,pods,svc,ingress
```

### Step 2: Test Ingress Routing in WSL & Windows

Test Persistence & Ingress Routing

```sh
# 1. Insert data into PostgreSQL, delete the Pod, and verify data survives
kubectl wait --for=condition=ready pod -l app=postgres --timeout=60s
kubectl exec -it deploy/postgres-db -- psql -U appuser -d appdb -c "CREATE TABLE notes (id SERIAL, info TEXT); INSERT INTO notes (info) VALUES ('Persisted via PVC');"
kubectl delete pod -l app=postgres
kubectl wait --for=condition=ready pod -l app=postgres --timeout=60s
kubectl exec -it deploy/postgres-db -- psql -U appuser -d appdb -c "SELECT * FROM notes;"

# 2. Test Ingress routing (requires 'minikube tunnel' running in a second terminal tab)
minikube tunnel
kubectl get ingress -n lab-phase2
# Test both routes again:
LOCAL_IP="127.0.0.1"
curl -H "Host: lab.local" "http://${LOCAL_IP}/"
curl -H "Host: lab.local" "http://${LOCAL_IP}/api"
```
----

### Step 3: Clean Up Lab Resources (When Done)

```sh
kubectl delete -f 03-apps-ingress.yaml
kubectl delete -f 02-postgres-storage.yaml
kubectl delete -f 01-config-secret.yaml
```

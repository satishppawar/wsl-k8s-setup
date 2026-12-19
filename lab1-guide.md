#Hands-On Phase 1 Lab: Deploy, Expose, Update & Rollback

Run this lab on your active Minikube cluster to practice the core Deployment and Service lifecycle:

```sh
mkdir -p ~/wsl-k8s-setup/k8s-labs/phase1 && cd ~/wsl-k8s-setup/k8s-labs/phase1
```

```sh
cat << 'EOF' > phase1-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.26-alpine
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
EOF
```


```sh
kubectl apply -f phase1-app.yaml
kubectl get pods -l app=web -o wide
```



## Step 2: Test Access & Verify Load Balancing

Forward local port 8080 to your internal ClusterIP service (press Ctrl + C when finished testing):
```sh 
kubectl port-forward svc/web-svc 8080:80
```


(Open http://localhost:8080 in your Windows browser—you should see the "Welcome to nginx!" page.)

## Step 3: Perform a Rolling Update & Rollback

```sh
# 1. Update the container image to nginx 1.27-alpine
kubectl set image deployment/web-app nginx=nginx:1.27-alpine
```
```sh
# 2. Watch the zero-downtime rolling update
kubectl rollout status deployment/web-app
```
```sh
# 3. Check rollout history and roll back to the previous revision
kubectl rollout history deployment/web-app
kubectl rollout undo deployment/web-app
```


## Step 4: Clean Up Lab Resources (When Done)

```sh
kubectl delete -f phase1-app.yaml
```
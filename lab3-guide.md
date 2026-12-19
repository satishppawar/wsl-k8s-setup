# Phase 3 Lab: Probes, Resource Quotas, HPA & Helm

In this Phase 3 Hands-On Lab, you will configure Liveness/Readiness probes, set CPU/Memory resource quotas, trigger live Horizontal Pod Autoscaler (HPA) scaling under load, and package a custom application using Helm—all isolated inside a dedicated lab-phase3 namespace under ~/wsl-k8s-setup/k8s-labs/phase3.

---

## 1. Prerequisites & Namespace Setup

Ensure metrics-server is enabled in Minikube (required for kubectl top and HPA autoscaling):


Step 1: Create Lab Directory & lab-phase3 Namespace

```bash
minikube addons enable metrics-server
mkdir -p ~/wsl-k8s-setup/k8s-labs/phase3 && cd ~/wsl-k8s-setup/k8s-labs/phase3

kubectl create namespace lab-phase3 --dry-run=client -o yaml | tee 00-namespace.yaml | kubectl apply -f -
kns lab-phase3
kubectl config set-context --current --namespace=lab-phase3
```

---

## 2. Step 2: Deploy App with Probes, Resource Limits & HPA

Create a CPU-intensive PHP/Apache demo app (registry.k8s.io/hpa-example) configured with Liveness/Readiness probes, Resource Requests/Limits, and an HPA that scales from 1 to 5 Pods whenever CPU exceeds 50%:

```sh
cat << 'EOF' > 01-probes-hpa.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
  namespace: lab-phase3
spec:
  replicas: 1
  selector:
    matchLabels:
      app: php-apache
  template:
    metadata:
      labels:
        app: php-apache
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: php-apache-svc
  namespace: lab-phase3
spec:
  selector:
    app: php-apache
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa
  namespace: lab-phase3
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
EOF
```

Apply `01-probes-hpa.yaml` to deploy `php-apache` with readiness/liveness probes, CPU/memory bounds, and an HPA targeting `50%` CPU utilization (`1` to `5` replicas):

```bash
kubectl apply -f 01-probes-hpa.yaml
kubectl get pods,hpa -n lab-phase3
```


### Step 3: Trigger Live Autoscaling with a Load Generator
1. **Monitor scaling in a second terminal tab:**
Open a second Ubuntu WSL terminal tab and watch the HPA and Pods scale in real time
   ```bash
   kubectl get hpa,pods -n lab-phase3 -w
   ```
2. **Generate HTTP load in your primary terminal tab:**
In your first terminal tab, spin up a temporary busybox Pod that continuously sends HTTP requests to php-apache-svc:

   ```bash
   kubectl run load-generator --rm -it --restart=Never --image=busybox:1.36 -n lab-phase3 -- \
     /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache-svc; done"
   ```

   
3. Observe the scaling behavior in your second terminal tab:
	* CPU utilization climbs past 50% (often reaching 150%–240%).
	* REPLICAS automatically scales up from 1 -> 3 -> 5.

4. Stop the load generator by pressing Ctrl + C in your first terminal tab (the load-generator Pod deletes itself automatically). Within ~2–5 minutes, HPA will scale php-apache back down to 1 replica.


3. Press `Ctrl + C` in the load generator tab once replicas scale up to `5` to watch HPA scale back down.

---


### Step 4: Scaffold, Customize & Deploy a Custom Helm Chart

Scaffold a chart and manage `dev` vs. `prod` configurations using value override files:

```bash
cd ~/wsl-k8s-setup/k8s-labs/phase3

# 1. Scaffold a new Helm chart
helm create custom-web

# 2. Create environment-specific override files
cat << 'EOF' > values-dev.yaml
replicaCount: 1
image:
  repository: nginx
  tag: "1.27-alpine"
resources:
  requests:
    cpu: 50m
    memory: 64Mi
EOF

cat << 'EOF' > values-prod.yaml
replicaCount: 3
image:
  repository: nginx
  tag: "1.27-alpine"
resources:
  requests:
    cpu: 100m
    memory: 128Mi
EOF

```

```sh
# 3. Install the chart using dev values inside lab-phase3
helm install my-web ./custom-web -f values-dev.yaml -n lab-phase3
helm list -n lab-phase3
kubectl get pods -l app.kubernetes.io/instance=my-web -n lab-phase3
```

```sh
# 4. Upgrade the release to prod values (scales to 3 replicas seamlessly)
helm upgrade my-web ./custom-web -f values-prod.yaml -n lab-phase3
kubectl get pods -l app.kubernetes.io/instance=my-web -n lab-phase3
```
```sh
# 5. View release history and roll back to revision 1 (dev values)
helm history my-web -n lab-phase3
helm rollback my-web 1 -n lab-phase3

```

---

You can customize how aggressively Kubernetes scales Pods up or down—and combine multiple metrics like CPU and memory—using the behavior and metrics fields in the autoscaling/v2 HorizontalPodAutoscaler API.

1. Controlling Scale-Up & Scale-Down Speed (spec.behavior)

By default, HPA waits 5 minutes (300 seconds) after traffic drops before scaling Pods down (to prevent "flapping" when traffic fluctuates) and scales up conservatively. You can override this with stabilizationWindowSeconds and policies:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa
  namespace: lab-phase3
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 5
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0       # Scale up immediately without waiting
      policies:
        - type: Pods
          value: 2                         # Add at most 2 Pods...
          periodSeconds: 15                # ...every 15 seconds
        - type: Percent
          value: 100                       # Or double current Pods (100%)
          periodSeconds: 15
      selectPolicy: Max                    # Use whichever policy allows faster scale-up
    scaleDown:
      stabilizationWindowSeconds: 30      # Wait 30s (instead of default 300s) before scaling down
      policies:
        - type: Pods
          value: 1                         # Remove at most 1 Pod...
          periodSeconds: 15                # ...every 15 seconds
      selectPolicy: Min                    # Use the most cautious policy
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 75           # Scale if memory exceeds 75% of requests.memory
```

2. Key Customization Options Explained

* stabilizationWindowSeconds: Looks back over the specified number of seconds and picks the highest replica count needed during that window. Setting scaleDown.stabilizationWindowSeconds: 30 is great for local testing so you don't wait 5 minutes to see Pods terminate.
* policies (Pods vs. Percent): Caps how many Pods can be added or removed per periodSeconds interval so sudden traffic spikes don't overwhelm your cluster.
* selectPolicy (Max, Min, or Disabled): Decides which rule wins when multiple policies are listed. Setting scaleDown.selectPolicy: Disabled prevents automatic scale-down completely (useful for stateful batch workers).
* Multi-Metric Scaling (cpu + memory): When multiple metrics are listed under metrics, HPA calculates the desired replica count for each metric independently and chooses the largest number.

3. Test Fast Scale-Down on Your Lab

* Update `~/wsl-k8s-setup/k8s-labs/phase3/01-probes-hpa-2.yaml` with the behavior block above
* apply it 
```sh
kubectl apply -f 01-probes-hpa-2.yaml
```
and run 
```sh
kubectl describe hpa php-apache-hpa -n lab-phase3
```
to see the active scaling policies and events.


## 4. Cleanup

Remove the entire lab namespace and reset your default context:

```bash
kubectl delete namespace lab-phase3
kubectl config set-context --current --namespace=default
```


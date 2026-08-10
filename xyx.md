# DevOps Engineer Infrastructure Challenge - Full Video Script

Use this script for an 8 to 12 minute recording. Keep the browser, terminal, Kubernetes resources, and GitHub Actions page ready before starting.

## Introduction - 20 Seconds

Say:

> Hello, I am demonstrating a production-style Doctor Appointment System deployed to Kubernetes. The stack contains a React frontend, a FastAPI backend, and a MySQL database. I will show the working deployment, the CI/CD pipeline, one reliability improvement, an intentional failure, my debugging process, and the recovery.

## 1. Live Demo - 3 to 4 Minutes

Open the frontend in the browser. In a terminal, run:

```powershell
kubectl get all -n docbook
```

Say:

> This application is running inside a Kubernetes namespace named `docbook`. I use a namespace to isolate all application resources from other workloads in the cluster.
>
> The frontend is a React application. The backend is a FastAPI REST API. The MySQL database stores application data.
>
> The frontend is exposed with a NodePort service, so users can access it from outside the cluster. The backend and database are ClusterIP services, so they are reachable only from inside Kubernetes.

Show the terminal output and say:

> Here we can see the three deployments: frontend, backend, and MySQL. The frontend and backend each have two replicas. This gives basic availability because Kubernetes can continue routing traffic when one frontend or backend pod fails.
>
> MySQL has one replica because it is a stateful database. Running multiple MySQL pods requires a proper replication architecture, so for this challenge I keep it as one controlled instance.

Show persistent storage:

```powershell
kubectl get pvc -n docbook
```

Say:

> This is the PersistentVolumeClaim used by MySQL. It ensures that the database data survives a pod restart. Without this volume, restarting the MySQL container would lose all stored appointment data.

Show services:

```powershell
kubectl get services -n docbook
```

Say:

> The frontend service is exposed externally. The backend service is internal on port 8000, and the MySQL service is internal on port 3306. The backend does not connect to a pod IP. Instead, it connects using Kubernetes DNS through the service name `mysql-service.docbook.svc.cluster.local`. This is important because pod IP addresses can change after restarts, while a Kubernetes Service provides a stable endpoint.

Show the frontend running in the browser and say:

> The frontend is reachable and the application is loading successfully. This proves that the frontend deployment and service are working.

Expose and test the backend API. In one terminal:

```powershell
kubectl port-forward service/backend-service 8000:8000 -n docbook
```

In a second terminal:

```powershell
curl http://localhost:8000/api/health
```

Say:

> This is the FastAPI backend health endpoint. It returns a healthy response. Kubernetes uses this endpoint to determine whether backend pods are ready to receive traffic and whether they should be restarted if they become unhealthy.

Expected response:

```json
{"status":"healthy"}
```

## 2. Architecture Walkthrough - 2 to 3 Minutes

Show the architecture diagram from `DEVOPS_CHALLENGE_README.md`.

Say:

> The user accesses the React frontend through the frontend service. The frontend sends API requests to the FastAPI backend service. The backend connects to the MySQL service through internal Kubernetes DNS.
>
> The application runs in the `docbook` namespace. This keeps related Kubernetes resources grouped together and makes cleanup easier. For example, deleting the namespace deletes the application resources together.

Show the namespace:

```powershell
kubectl get namespace docbook
```

Say:

> I use a Secret for sensitive configuration. This includes the MySQL password, JWT signing key, and database connection URL. I use a ConfigMap for non-sensitive configuration, such as debug configuration and frontend URL.

Show configuration resources:

```powershell
kubectl get secret docbook-secrets -n docbook
kubectl get configmap docbook-config -n docbook
```

Say:

> Secrets and ConfigMaps allow configuration to change without rebuilding container images. The container image stays reusable across environments, while Kubernetes injects environment-specific values at runtime.

Show the backend deployment:

```powershell
kubectl get deployment backend -n docbook -o yaml
```

Say:

> The backend deployment has two replicas. Kubernetes manages these pods through the Deployment controller. If a backend pod crashes, Kubernetes automatically creates a replacement pod to maintain the desired replica count.
>
> There is also an init container. The init container waits until MySQL is reachable before starting the FastAPI container. This prevents the backend from attempting startup before the database network service is available.

Show the MySQL volume:

```powershell
kubectl describe pvc mysql-pvc -n docbook
```

Say:

> The MySQL deployment uses a PersistentVolumeClaim mounted at `/var/lib/mysql`. This is where MySQL stores its data files. The PVC provides persistence across container restarts.

## 3. CI/CD Pipeline - 1 to 2 Minutes

Open the successful GitHub Actions workflow run in a browser.

Say:

> The CI/CD pipeline is implemented using GitHub Actions. Because this Kubernetes cluster runs locally in Kind on my Windows machine, I use a self-hosted GitHub Actions runner.
>
> A GitHub-hosted runner cannot access a local Kind cluster. The self-hosted runner runs on this machine, so it can use Docker, Kind, and kubectl directly.

Show `.github/workflows/deploy-kind.yml` and say:

> The pipeline starts when code is pushed to the `main` branch. First, it checks out the source code. Then it builds separate Docker images for the backend and frontend.
>
> Each image is tagged with the Git commit SHA. This is better than deploying only `latest` because it makes every running image traceable to an exact source-code version.

Say:

> Next, the workflow loads both Docker images into the Kind cluster. It applies the Kubernetes manifests, then updates the backend and frontend deployments to use the new commit-tagged images.
>
> Finally, it waits for the rollout status. If Kubernetes cannot create healthy replacement pods, the workflow fails instead of reporting a successful deployment.

Show deployment history:

```powershell
kubectl rollout history deployment/backend -n docbook
```

Say:

> Kubernetes maintains deployment revision history. This supports rollback if a newly deployed version fails.

## 4. Reliability Improvement - 1 Minute

Show the health probe settings:

```powershell
kubectl describe deployment backend -n docbook
```

Say:

> The reliability improvement I selected is readiness and liveness probes.
>
> A container process can be running but still not be usable. For example, the API may still be starting, it may not be connected to its dependency, or it may be stuck.
>
> The readiness probe calls `/api/health`. Until the health endpoint succeeds, Kubernetes does not include that pod as a service endpoint. This prevents user traffic from reaching a pod that is not ready.
>
> The liveness probe also calls the health endpoint. If the application becomes unhealthy for repeated checks, Kubernetes restarts the container automatically.

Explain the tradeoff:

> The tradeoff is that probes must be tuned carefully. If the timeout is too short or the initial delay is too aggressive, Kubernetes may restart a slow but healthy application. In a production environment, I would tune these values using real application startup times and monitoring data.

Add:

> MySQL persistence is an additional reliability choice. The PVC protects data during pod restarts. However, a single MySQL instance is not highly available, so production would need backups, replication, and failover planning.

## 5. Intentional Failure and Debugging - 2 to 3 Minutes

Before recording, confirm the healthy stack is running. Then temporarily change the `DATABASE_URL` in `k8s/secrets.yaml` to:

```yaml
DATABASE_URL: "mysql+pymysql://root:root123@mysql-service-wrong:3306/doctor_appointment_db"
```

Say:

> I will now intentionally create a failure by configuring an invalid MySQL hostname in the backend database URL. The correct Kubernetes service name is `mysql-service`. I changed it to `mysql-service-wrong`.

Apply the failure:

```powershell
kubectl apply -f .\k8s\secrets.yaml
kubectl rollout restart deployment/backend -n docbook
kubectl get pods -n docbook -w
```

Say:

> I applied the changed Secret and restarted the backend deployment because environment variables from a Secret are loaded when the container starts.
>
> The backend pods are now failing to start or failing to become ready. I will debug this systematically instead of guessing.

Run:

```powershell
kubectl get pods -n docbook
```

Say:

> First, I check the pod status. This confirms that the failure is limited to the backend pods. The database and frontend are still running, so the issue is not a complete cluster failure.

Run:

```powershell
kubectl describe pod <backend-pod-name> -n docbook
```

Say:

> Next, I use `kubectl describe pod`. This shows the container status, restart count, readiness information, and Kubernetes events. Events are useful because Kubernetes records scheduling errors, image pull failures, probe failures, and container restarts here.

Run:

```powershell
kubectl logs <backend-pod-name> -n docbook --previous
```

Say:

> The current container may already be restarting, so I use `--previous` to inspect the logs from the failed container instance.
>
> The logs show a database connection or DNS resolution failure. At this point, I know the API is failing because it cannot reach MySQL.

Inspect the injected configuration:

```powershell
$encodedUrl = kubectl get secret docbook-secrets -n docbook -o jsonpath='{.data.DATABASE_URL}'
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($encodedUrl))
```

Say:

> I now inspect the exact database URL injected into the backend. This confirms that the hostname is incorrect: `mysql-service-wrong`.
>
> My first assumption could have been that MySQL was down, but MySQL is healthy. The evidence points to configuration, specifically an incorrect service hostname.

Restore the correct value in `k8s/secrets.yaml`:

```yaml
DATABASE_URL: "mysql+pymysql://root:root123@mysql-service.docbook.svc.cluster.local:3306/doctor_appointment_db"
```

Apply the fix:

```powershell
kubectl apply -f .\k8s\secrets.yaml
kubectl rollout restart deployment/backend -n docbook
kubectl rollout status deployment/backend -n docbook --timeout=180s
kubectl get pods -n docbook
```

Say:

> I restored the valid Kubernetes DNS hostname, applied the corrected Secret, and restarted the deployment.
>
> The rollout now succeeds, the backend pods become ready, and Kubernetes adds them back into the backend service endpoints.

Prove recovery:

```powershell
curl http://localhost:8000/api/health
```

Say:

> The health endpoint is healthy again. This confirms the root cause was the invalid database hostname, and the deployment has recovered successfully.

## 6. Tradeoffs and Production Improvements - 1 to 2 Minutes

Say:

> This implementation is production-style, but intentionally simplified for a 90-minute challenge.
>
> First, Kind is a local, single-machine Kubernetes environment. It is excellent for repeatable demonstrations, but it does not provide production-grade multi-node or multi-zone availability.
>
> Second, MySQL runs as a single replica. The PersistentVolumeClaim protects data from pod restarts, but it does not provide high availability, replication, point-in-time recovery, or automated backups.
>
> Third, the Secret manifest is suitable only for a demonstration. In production, I would not commit real passwords or JWT keys to Git. I would use an external secret manager such as AWS Secrets Manager, Azure Key Vault, HashiCorp Vault, or External Secrets Operator.
>
> I would also add TLS ingress, network policies, resource requests and limits, centralized logs, metrics with Prometheus and Grafana, alerting, database backups, and a safer deployment strategy such as canary or blue-green deployment.
>
> The main focus of this implementation is to demonstrate containerization, Kubernetes deployment, automated CI/CD, health-based reliability, and a structured debugging workflow.

## Closing - 15 Seconds

Say:

> To summarize, I deployed a React, FastAPI, and MySQL stack to Kubernetes, automated the deployment through GitHub Actions, implemented health probes and persistent database storage, and demonstrated a database connectivity failure from symptom to root cause and recovery.

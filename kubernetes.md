
# Kubernetes — Sprint 2

## Deployment

We deployed Harvest Share on Minikube using Kubernetes and Kustomize.

The deployment repository uses base directories for common configurations and development overlays for environment-specific configurations.

To start the system:

```bash
tilt up
```

To check the deployments:

```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

PostgreSQL, Redis, RabbitMQ, Keycloak, and Reporting Service were verified to be running on Kubernetes.

## 1. Rolling Update

Scale Donation Service to two replicas:

```bash
kubectl scale deployment/donation-service --replicas=2
kubectl rollout status deployment/donation-service
```

Generate requests from inside the cluster using a valid test user token:

```bash
kubectl run load --rm -it --restart=Never \
  --image=williamyeh/hey -- \
  -z 60s -c 20 \
  -H "Authorization: Bearer $TOKEN" \
  http://donation-service/offers
```

While the requests are running:

```bash
kubectl rollout restart deployment/donation-service
kubectl rollout status deployment/donation-service
```

Repeat the test without the preStop hook and compare the number of failed requests. Restore the hook afterward.

Rolling updates replace pods gradually, while readiness probes and graceful shutdown help keep the service available.

## 2. Self-Healing

```bash
kubectl get pods
kubectl delete pod <pod-name>
kubectl get pods -w
```

Repeat for two different application services and check that requests through Edge Service continue working.

Kubernetes automatically creates replacement pods to maintain the desired number of replicas.

## 3. Degradation and Recovery

Reporting Service makes a synchronous call to Delivery Service to retrieve completed donations.

Scale Delivery Service down:

```bash
kubectl scale deployment/delivery-service --replicas=0
```

With Reporting Service port-forwarded to port 9006, send repeated authenticated requests:

```bash
curl -i \
  -H "Authorization: Bearer $DONOR_TOKEN" \
  "http://localhost:9006/reports/monthly?year=2026&month=12"
```

Check the logs:

```bash
kubectl logs deployment/reporting-service
```

Restore Delivery Service:

```bash
kubectl scale deployment/delivery-service --replicas=1
kubectl rollout status deployment/delivery-service
```

Repeat the reporting request after the circuit breaker waiting period to check recovery without restarting Reporting Service.

During earlier testing, Reporting Service returned HTTP 503 with the message "Delivery Service is temporarily unavailable" when Delivery Service was unavailable.

The circuit breaker helps prevent repeated calls to an unavailable service and allows calls to resume when the service recovers.

### 5. Deployment Verification

The deployment can be verified using standard Kubernetes commands.

**Check running pods:**

```bash
kubectl get pods
```

Expected output:

```text
NAME                            READY   STATUS    RESTARTS
postgres-xxxxx                  1/1     Running   0
redis-xxxxx                     1/1     Running   0
rabbitmq-xxxxx                  1/1     Running   0
keycloak-xxxxx                  1/1     Running   0
mailpit-xxxxx                   1/1     Running   0
edge-service-xxxxx              1/1     Running   0
```

**Check deployments:**

```bash
kubectl get deployments
```

Expected output:

```text
NAME            READY   UP-TO-DATE   AVAILABLE
postgres        1/1     1            1
redis           1/1     1            1
rabbitmq        1/1     1            1
keycloak        1/1     1            1
mailpit         1/1     1            1
edge-service    1/1     1            1
```

**Check Kubernetes services:**

```bash
kubectl get services
```

The services should be registered inside the Kubernetes cluster, allowing the application components to communicate with each other.

A successful deployment should show all required pods in the `Running` state, all deployments fully available, and the corresponding Kubernetes Services created.

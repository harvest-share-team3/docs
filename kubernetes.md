# Kubernetes Deployment Results

As part of the Harvest Share project, I configured and deployed the application infrastructure using Kubernetes. The deployment included the main services required to support communication and data management across the application.

### 1. Infrastructure Deployment

I created and deployed the following infrastructure components:

- **PostgreSQL:** Used for persistent database storage.
- **Redis:** Used for caching and fast data access.
- **RabbitMQ:** Provides message queuing and asynchronous communication between services.
- **Keycloak:** Handles authentication and authorization.
- **Mailpit:** Provides an email testing environment during development.

I also configured the necessary Kubernetes Deployments, Services, ConfigMaps, and Secrets to manage these components and their application settings.

### 2. Edge Service Deployment

I configured the Edge Service deployment, including its container image, environment variables, resource requirements, and health probes.

The Kubernetes Service exposes the Edge Service within the cluster, allowing other application components to communicate with it. The configuration also includes connections to Redis and the other backend services.

### 3. Kubernetes Resource Management

The application resources were organized using Kustomize, with separate base configurations and development overlays. This makes the deployment easier to maintain and allows configuration changes to be managed consistently across environments.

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
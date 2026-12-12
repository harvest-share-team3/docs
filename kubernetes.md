# Kubernetes Deployment Results

For this project, I set up a local Kubernetes environment and deployed the infrastructure components required by Harvest Share.

### 1. Infrastructure Deployment

I successfully applied the Kubernetes configuration for the platform services. The following resources were created:

- PostgreSQL
- Redis
- RabbitMQ
- Keycloak
- Mailpit
- Required ConfigMaps and Secrets

PostgreSQL, Redis, RabbitMQ, and Mailpit started successfully and reached the Running state. Keycloak initially started but later encountered an error during its startup process.

### 2. Edge Service Deployment

I also deployed the Edge Service using its Kubernetes configuration. The Service and Deployment resources were created successfully, and Kubernetes was able to locate the Docker image.

However, the Edge Service pod did not start successfully. It entered a `CrashLoopBackOff` state with the following error:

```text
exec /cnb/process/web: exec format error
```

I verified that the Docker image and Kubernetes node both use the AMD64 architecture, so the issue requires further investigation.

### 3. Issues Identified

During testing, I identified two issues:

- **Keycloak:** The realm configuration contains two entries for the `notification-service` client. This causes a duplicate resource error during Keycloak initialization.
- **Edge Service:** The container encounters an execution error when attempting to start the application.

These issues prevented both services from reaching a fully operational state.

### 4. Overall Result

The Kubernetes environment was successfully configured, and the main infrastructure resources were deployed. PostgreSQL, Redis, RabbitMQ, and Mailpit were running successfully.

The Edge Service and Keycloak still require troubleshooting before the entire application can run as expected. Although the deployment commands completed successfully, the application-level issues show that additional configuration and testing are necessary.

Overall, this was a useful step in understanding how to deploy services, manage configurations, and troubleshoot application issues in Kubernetes.
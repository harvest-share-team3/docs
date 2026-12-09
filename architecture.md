
# Harvest Share - System Architecture

## 1. System Overview

Harvest Share is a microservices-based application that connects food donors, volunteer drivers, and food banks to reduce food waste.

The system allows restaurants to post available food donations, matches donations with eligible food banks, allows food banks to accept donations, and assigns volunteer drivers to pick up and deliver food.

Restaurants can also generate monthly reports of their completed food donations.

Sprint 2 extends the existing Sprint 1 functionality by adding business workflows, service communication, resilience, notifications, reporting, and Kubernetes deployment.

## 2. Proposed Architecture

```mermaid
flowchart LR
    Angular[Angular] --> Edge[Edge Service]

    Edge <--> Keycloak
    Edge <--> Redis

    Edge --> Donation[Donation Service]
    Edge --> Matching[Matching Service]
    Edge --> Reporting[Reporting Service]
    Edge --> Delivery[Delivery Service]

    Edge -.-> Receiver[Receiver Service]
    Edge -.-> Donor[Donor Service]
    Edge -.-> Driver[Driver Service]

    Donation -->|New donation event| MQ1[RabbitMQ]
    MQ1 --> Matching

    Donation -->|Accepted donation event| MQ2[RabbitMQ]
    MQ2 --> Delivery

    Matching -->|Notify eligible food banks| Notification[Notification Service]

    Delivery -->|Delivery events| MQ3[RabbitMQ]
    MQ3 --> Notification

    Reporting -->|Synchronous REST API| Delivery

    Donation --> DB1[(Donation DB)]
    Matching --> DB2[(Matching DB)]
    Delivery --> DB3[(Delivery DB)]
    Notification --> DB4[(Notification DB)]
```

This diagram represents the target Sprint 2 architecture based on the updated team discussion.

The RabbitMQ nodes represent logical messaging flows within the shared RabbitMQ infrastructure.

Dashed connections represent proposed extensions whose implementation scope requires final confirmation.

The existing Route Service will remain available until the team confirms whether it will be extended or replaced by Delivery Service.

Reporting Service has been implemented and tested independently. Live integration with Delivery Service and Edge Service is pending.

## 3. Service Responsibilities

| Service | Responsibility |
| --- | --- |
| Angular | User interface for restaurants, food banks, and volunteer drivers |
| Edge Service | API gateway, authentication, token relay, routing, and security |
| Donation Service | Create, view, manage, and update food donation offers and shelter acceptance |
| Matching Service | Match food offers with eligible food banks based on their restrictions |
| Delivery Service | Assign volunteer drivers, manage pickup and delivery, and store completed donation records |
| Notification Service | Notify eligible food banks and process delivery notifications and delayed reminders |
| Receiver Service | Manage food bank information and restrictions |
| Donor Service | Manage donor and restaurant information |
| Driver Service | Manage volunteer driver information |
| Reporting Service | Generate monthly reports of completed donations for authenticated restaurants |

Receiver, Donor, and Driver Services are proposed architecture extensions whose implementation scope requires final confirmation.

Reporting Service is implemented as an independent Spring Boot microservice.

## 4. Shared Infrastructure

| Component | Purpose |
| --- | --- |
| PostgreSQL | Persistent storage for business services |
| Redis | Session storage and rate limiting |
| RabbitMQ | Asynchronous communication and delayed events |
| Keycloak | Authentication and role-based access control |
| Kubernetes | Deployment and management of application services |
| Kustomize | Environment-specific Kubernetes configuration |
| Tilt | Local Kubernetes development workflow |
| GitHub Actions | Automated testing, image publishing, and manifest validation |

## 5. Business Workflow

### Donation and Delivery Workflow

1. A restaurant logs in through Keycloak.
2. The restaurant creates a food donation offer through Edge Service.
3. Donation Service stores the offer and publishes a new donation event through RabbitMQ.
4. Matching Service consumes the event and identifies eligible food banks based on operating hours, storage capabilities, and food restrictions.
5. Matching Service requests Notification Service to notify eligible food banks.
6. An eligible food bank accepts the donation.
7. Donation Service updates the donation status and publishes an accepted donation event.
8. Delivery Service consumes the event and assigns an eligible volunteer driver.
9. The assigned volunteer confirms food pickup.
10. The volunteer delivers the food and confirms delivery.
11. Delivery Service stores the completed donation record.
12. Notification Service processes relevant delivery events and reminders.

### Monthly Reporting Workflow

1. A restaurant logs in through Keycloak.
2. The restaurant selects a month and year for its donation report.
3. Edge Service forwards the authenticated request to Reporting Service.
4. Reporting Service validates the request and the donor role.
5. Reporting Service makes a synchronous REST API request to Delivery Service and forwards the original JWT.
6. Delivery Service retrieves completed donations belonging to the authenticated restaurant for the selected month and year.
7. Reporting Service calculates the total completed donations and total food quantity.
8. Reporting Service returns the monthly report and individual donation details.

The monthly reporting workflow is implemented within Reporting Service. End-to-end integration with Delivery Service and Edge Service remains pending.

## 6. Service Communication

### Synchronous Communication

REST APIs are used when a service requires an immediate response from another service.

The updated architecture includes the following synchronous interactions:

- Reporting Service to Delivery Service for monthly completed donation records.
- Matching Service to Notification Service for notifying eligible food banks.

Reporting Service implements:

- Authentication token relay.
- Connection timeout of 2 seconds.
- Read timeout of 3 seconds.
- Circuit breaker protection using Resilience4j.
- Fallback behavior when Delivery Service is unavailable.
- Structured HTTP error responses.

Reporting Service returns HTTP 503 when Delivery Service is unavailable.

Limited retries with backoff remain a resilience requirement to be verified where applicable.

### Asynchronous Communication

RabbitMQ is used for communication that does not require an immediate response.

The updated architecture includes:

- Donation Service publishes new donation events for Matching Service.
- Donation Service publishes accepted donation events for Delivery Service.
- Delivery Service publishes delivery-related events for Notification Service.

Existing and proposed events include:

- OfferClaimed
- OfferMatched
- FoodPickedUp
- FoodDelivered
- PickupOverdue

The final names and payloads of new donation and shelter acceptance events will be documented in contracts.md after team confirmation.

Consumers should use durable queues and idempotent event processing to prevent duplicate actions.

Delayed notifications use RabbitMQ TTL and dead-letter exchanges.

The detailed API and event contracts are documented in contracts.md.

## 7. Database Design

Each stateful business service owns its data and manages its own database schema.

PostgreSQL provides persistent storage for the services.

- Services do not directly access another service's database.
- Database schema changes are managed through Flyway migrations.
- Services exchange information through REST APIs or RabbitMQ events.
- Event consumers store processed event IDs to prevent duplicate processing.
- Delivery Service owns completed donation and delivery records.
- Reporting Service does not require its own database because reports are generated on demand using information retrieved from Delivery Service.

## 8. Security

- Keycloak manages authentication and user roles.
- Edge Service acts as the external entry point for business API requests.
- Authentication tokens are relayed to business services.
- Business services validate JWTs and enforce authorization.
- Reporting Service requires the donor role to access monthly reports.
- Reporting Service obtains the restaurant identity from the authenticated JWT.
- Delivery Service must restrict completed donation records to the authenticated restaurant.
- CSRF protection is required for browser-based write operations through Edge Service.
- Sensitive configuration is managed through Kubernetes Secrets.
- Real credentials must not be committed to GitHub.

## 9. Kubernetes Deployment

The target Sprint 2 deployment includes:

- PostgreSQL
- Redis
- RabbitMQ
- Keycloak
- Edge Service
- Donation Service
- Matching Service
- Delivery or Route Service
- Notification Service
- Reporting Service

Additional services will be included based on the final agreed architecture.

Kubernetes configuration includes:

- Deployments and Services.
- ConfigMaps and Secrets.
- Persistent storage where required.
- Resource requests and limits.
- Readiness and liveness probes.
- Horizontal Pod Autoscaling for the selected service.
- Environment-specific configuration using Kustomize.

Internal communication uses Kubernetes Service names rather than localhost.

### Reporting Service Deployment

Reporting Service has been successfully deployed and tested in the local Kubernetes cluster.

- Deployment name: reporting-service
- Kubernetes Service: reporting-service
- Service type: ClusterIP
- Application port: 9006
- Kubernetes Service port: 80
- Development image: reporting-service:dev
- Readiness endpoint: /actuator/health/readiness
- Liveness endpoint: /actuator/health/liveness

Environment variables configure the Keycloak issuer URL and Delivery Service base URL.

Reporting Service uses a locally built development image. Integration with the shared Tilt and CI image publishing workflow remains pending.

## 10. Testing and Resilience

The Sprint 2 system testing scope includes:

- Authentication and authorization.
- Donation creation and acceptance.
- Food bank matching.
- Volunteer driver assignment.
- Pickup and delivery confirmation.
- Asynchronous event processing.
- Duplicate event handling.
- Delayed notifications.
- Monthly donation reporting.
- JWT token relay.
- Retry and fallback behavior.
- Kubernetes deployment and service health.

### Reporting Service Verification

The following Reporting Service tests have been completed:

- Successful Gradle build.
- Eight passing automated tests.
- Docker image build and container execution.
- Successful Kubernetes deployment.
- Healthy Kubernetes pod with zero restarts during verification.
- Authentication using a real Keycloak donor token.
- HTTP 401 for unauthenticated requests.
- HTTP 403 for insufficient permissions in automated tests.
- HTTP 400 for invalid month values.
- HTTP 503 when Delivery Service is unavailable.
- Monthly report generation using mocked completed donation records.
- Empty report generation using mocked data.
- HTTP communication and JWT token relay using a simulated downstream service.

Live monthly report generation using actual Delivery Service data remains pending.

## 11. Known Limitations

- The dual-write problem remains unless a transactional outbox is implemented.
- The relationship between Route Service and Delivery Service requires final confirmation.
- Additional services may be introduced based on the final architecture.
- New event names and payloads require team confirmation.
- The Reporting Service downstream endpoint and response format require final confirmation from Delivery Service.
- Reporting Service integration with Edge Service remains pending.
- Live restaurant-specific filtering must be verified with Delivery Service.
- Circuit breaker activation after repeated failures and retry behavior require additional verification.
- Full end-to-end integration testing remains pending.

## 12. Related Documentation

- [Service Contracts](contracts.md)
- [Demo Instructions](demo.md)
- [Sprint 1 Documentation](sprint-1.md)
- [Reporting Service Repository](https://github.com/harvest-share-team3/reporting-service)
- [Deployment Repository](https://github.com/harvest-share-team3/harvest-share-deployment)

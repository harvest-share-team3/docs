# Harvest Share - System Architecture

## 1. System Overview

Harvest Share is a microservices-based application that connects food donors, volunteer drivers, and food banks to reduce food waste.

The system allows donors to post available food, matches donations with eligible food banks, and allows volunteers to claim, pick up, and deliver donations.

Sprint 2 extends the existing Sprint 1 functionality by adding business flows, service communication, resilience, notifications, and Kubernetes deployment.

## 2. Proposed Architecture

```mermaid
flowchart LR
    Angular[Angular] --> Edge[Edge Service]

    Edge <--> Keycloak
    Edge <--> Redis

    Edge --> Donation[Donation Service]
    Edge --> Matching[Matching Service]
    Edge --> Delivery[Delivery Service]

    Donation --> Matching
    Donation --> RabbitMQ
    Matching --> RabbitMQ
    Delivery --> RabbitMQ

    RabbitMQ --> Delivery
    RabbitMQ --> Notification[Notification Service]

    Matching -.-> Receiver[Receiver Service]
    Donation -.-> Donor[Donor Service]
    Delivery -.-> Driver[Driver Service]
    Delivery -.-> Reporting[Reporting Service]

    Donation --> DB1[(Donation DB)]
    Matching --> DB2[(Matching DB)]
    Delivery --> DB3[(Delivery DB)]
    Notification --> DB4[(Notification DB)]
```

This diagram represents the proposed Sprint 2 architecture. Dashed connections represent proposed extensions that are pending team confirmation.

The existing Route Service will remain available until the team confirms whether it will be extended or replaced by Delivery Service.

## 3. Service Responsibilities

| Service | Responsibility |
| --- | --- |
| Angular | User interface for donors and volunteers |
| Edge Service | API gateway, authentication, token relay, routing, and security |
| Donation Service | Create, view, manage, and claim food donation offers |
| Matching Service | Match food offers with eligible food banks |
| Delivery Service | Manage pickup, delivery, and delivery confirmation |
| Notification Service | Process notifications and delayed reminders |
| Receiver Service | Manage food bank information and restrictions |
| Donor Service | Manage donor and restaurant information |
| Driver Service | Manage volunteer driver information |
| Reporting Service | Provide information about completed donations and deliveries |

Receiver, Donor, Driver, and Reporting Services are proposed architecture extensions. Their implementation scope will be confirmed by the team.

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

1. A donor logs in through Keycloak.
2. The donor creates a food donation offer.
3. Matching Service identifies eligible food banks based on their operating hours, storage capabilities, and food restrictions.
4. A volunteer views and claims an available offer.
5. The claim event is published through RabbitMQ.
6. The assigned volunteer confirms food pickup.
7. The volunteer delivers the food and confirms delivery.
8. Notification Service processes relevant events and reminders.

## 6. Service Communication

### Synchronous Communication

REST APIs are used when a service requires an immediate response from another service.

The proposed synchronous interaction is between Donation Service and Matching Service.

Synchronous communication includes:

- Authentication token relay.
- Connection and read timeouts.
- Limited retries with backoff.
- Circuit breaker protection.
- Fallback behavior when a service is unavailable.

### Asynchronous Communication

RabbitMQ is used for communication that does not require an immediate response.

Examples include:

- OfferClaimed
- OfferMatched
- FoodPickedUp
- FoodDelivered
- PickupOverdue

Consumers use durable consumer groups and idempotent event processing to prevent duplicate actions.

Delayed notifications use RabbitMQ TTL and dead-letter exchanges.

The detailed API and event contracts are documented in contracts.md.

## 7. Database Design

Each business service owns its data and manages its own database schema.

PostgreSQL provides persistent storage for the services.

- Services do not directly access another service's database.
- Database schema changes are managed through Flyway migrations.
- Services exchange information through REST APIs or RabbitMQ events.
- Event consumers store processed event IDs to prevent duplicate processing.

## 8. Security

- Keycloak manages authentication and user roles.
- Edge Service acts as the external entry point for business API requests.
- Authentication tokens are relayed to business services.
- Business services validate JWTs and enforce authorization.
- CSRF protection is enabled for browser-based write operations through Edge Service.
- Sensitive configuration is managed through Kubernetes Secrets.
- Real credentials are not committed to GitHub.

## 9. Kubernetes Deployment

The application and shared infrastructure are deployed on Kubernetes.

Each application service has its own deployment and Kubernetes Service.

The deployment includes:

- PostgreSQL
- Redis
- RabbitMQ
- Keycloak
- Edge Service
- Donation Service
- Matching Service
- Delivery or Route Service
- Notification Service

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

## 10. Testing and Resilience

The system is tested to verify:

- Authentication and authorization.
- Donation creation and claiming.
- Food bank matching.
- Pickup and delivery confirmation.
- Asynchronous event processing.
- Duplicate event handling.
- Delayed notifications.
- Retry and fallback behavior.
- Kubernetes deployment and service health.

## 11. Known Limitations

- The dual-write problem remains unless a transactional outbox is implemented.
- The relationship between Route Service and Delivery Service requires final confirmation.
- Additional services may be introduced based on the final architecture.
- Proposed service interactions and API contracts require team approval.

## 12. Related Documentation

- [Service Contracts](contracts.md)
- [Demo Instructions](demo.md)
- [Sprint 1 Documentation](sprint-1.md)

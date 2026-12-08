# Harvest Share - Service Contracts

## B.1 Roles and Users

Harvest Share uses two roles: donor and volunteer.

| Role | Test Username | Password | Permissions |
| --- | --- | --- | --- |
| donor | david | password | Post food donation offers and view available offers |
| volunteer | vera | password | View available offers and claim an offer |

These test credentials are for local development only.

User identity and roles are obtained from the authentication token, not from the request body.

## B.2 API Endpoints

All external business API requests go through the Edge Service.

| Method | Path | Required Role | Request Body | Responses |
| --- | --- | --- | --- | --- |
| GET | /donation/offers | Any authenticated user | None | 200: Open offers, most urgent first |
| POST | /donation/offers | donor | title, quantity, category, goodUntil | 201: Offer created; 400: Invalid input; 403: Forbidden |
| POST | /donation/offers/{id}/claim | volunteer | None | 200: Offer claimed; 404: Offer not found; 409: Already claimed or expired; 403: Forbidden |

Unauthenticated requests return 401 Unauthorized.

### Example Donation Request

```json
{
  "title": "Leftover pasta",
  "quantity": 6,
  "category": "Cooked food",
  "goodUntil": "2026-12-20T21:00:00Z"
}
```

### Validation and Business Rules

- Title and category must not be empty.
- Quantity must be greater than zero.
- goodUntil must be a future date and time.
- Only open and unexpired offers can be claimed.
- An offer cannot be claimed by more than one volunteer.
- Available offers are ordered by goodUntil, with the most urgent first.
- Errors use application/problem+json following RFC 9457.

## B.3 Event Contract

- Event: OfferClaimed
- RabbitMQ destination: offer-claimed
- Destination type: Exchange
- Producer: donation-service
- Consumer: route-service
- Consumer group: route-service

### Event JSON

```json
{
  "eventId": "6f1c2a52-3c1b-4b8e-9f43-0d1e9a7d5c11",
  "offerId": 42,
  "volunteer": "vera",
  "goodUntil": "2026-12-20T21:00:00Z"
}
```

### Event Rules

- The event is published after the claim transaction commits successfully.
- Each event has a unique eventId.
- Route Service records processed event IDs in its own database to prevent duplicate processing.
- Each service maintains its own Java event class.
- Services do not share an event class library. JSON is the contract.

### Known Limitation

Donation Service sends the event to RabbitMQ after the database transaction commits, not inside it. If the service crashes between the commit and the send, the offer is claimed in the database, but the event is never published. This is known as the dual-write problem.

A transactional outbox can resolve this issue but is not required for the proposed Sprint 2 implementation.

---

## Sprint 2 - Service Contract Extensions

The following contracts are proposed for Sprint 2 and are subject to team review before implementation. Existing Sprint 1 contracts remain unchanged unless otherwise agreed.

## B.4 Service Responsibilities

| Service | Responsibility |
| --- | --- |
| Donation Service | Create, manage, and claim food donation offers |
| Matching Service | Match food offers with eligible food banks |
| Delivery Service | Manage pickup, transportation, and delivery confirmation |
| Notification Service | Consume notification requests from Matching Service and Delivery Service |
| Receiver Service | Store food bank information and restrictions |
| Donor Service | Store donor and restaurant information |
| Driver Service | Store volunteer driver information |
| Edge Service | Authentication, authorization, routing, and CSRF protection |

The existing Route Service will remain in place until the team confirms its relationship with Delivery Service.

Receiver, Donor, and Driver Services are proposed architecture extensions.

## B.5 Sprint 2 API Endpoints

| Method | Path | Required Role | Request Body | Responses |
| --- | --- | --- | --- | --- |
| GET | /matching/offers/{offerId} | Authenticated user | None | 200: Eligible food banks; 404: Offer not found |
| POST | /delivery/{offerId}/pickup | volunteer | None | 200: Pickup confirmed; 404: Not found; 409: Invalid status; 403: Forbidden |
| POST | /delivery/{offerId}/complete | volunteer | None | 200: Delivery confirmed; 404: Not found; 409: Invalid status; 403: Forbidden |
| GET | /delivery/{offerId} | Authenticated user | None | 200: Delivery status; 404: Not found |

These endpoints are proposed and must be confirmed by the service owners.

Unauthenticated requests return 401 Unauthorized. Authenticated users without the required permissions receive 403 Forbidden.

## B.6 Business Rules

- Food banks must be eligible to receive the offered food.
- Matching considers operating hours, storage capabilities, food restrictions, and donation expiration.
- Expired food offers cannot be matched or claimed.
- Only the volunteer assigned to a donation can confirm its pickup and delivery.
- A donation must be picked up before it can be marked as delivered.
- Duplicate pickup or delivery requests must not create duplicate records.
- Business rules are enforced by the service that owns the data.
- Database changes are managed through Flyway migrations.
- User identity is obtained from the authentication token.

## B.7 Sprint 2 Event Contracts

| Event | RabbitMQ Destination | Producer | Consumer | Consumer Group |
| --- | --- | --- | --- | --- |
| OfferClaimed | offer-claimed | Donation Service | Route Service | route-service |
| OfferMatched | offer-matched | Matching Service | Notification Service | notification-service |
| FoodPickedUp | food-picked-up | Delivery Service | Notification Service | notification-service |
| FoodDelivered | food-delivered | Delivery Service | Notification Service | notification-service |
| PickupOverdue | pickup-overdue | Delivery Service | Notification Service | notification-service |

The new event names, producers, consumers, and consumer groups are proposed for team review.

### OfferMatched Event

```json
{
  "eventId": "unique-event-id",
  "offerId": 42,
  "receiverId": 10
}
```

### FoodPickedUp Event

```json
{
  "eventId": "unique-event-id",
  "offerId": 42,
  "volunteer": "vera",
  "pickedUpAt": "2026-12-10T18:00:00Z"
}
```

### FoodDelivered Event

```json
{
  "eventId": "unique-event-id",
  "offerId": 42,
  "receiverId": 10,
  "volunteer": "vera",
  "deliveredAt": "2026-12-10T19:00:00Z"
}
```

### PickupOverdue Event

```json
{
  "eventId": "unique-event-id",
  "offerId": 42,
  "volunteer": "vera",
  "pickupDeadline": "2026-12-10T18:00:00Z"
}
```

### Event Processing Rules

- Events related to database changes are published after the database transaction commits successfully.
- Every event has a unique eventId.
- Each consumer uses a durable consumer group.
- Consumers record processed event IDs in their own database.
- Duplicate events must not cause duplicate actions.
- Each service maintains its own Java event classes.
- JSON is the contract between services.

### NotificationRequested Event

Matching Service and Delivery Service publish notification requests to the same RabbitMQ exchange.

- **Event:** `NotificationRequested`
- **Destination:** `notification-requested`
- **Destination type:** RabbitMQ exchange
- **Producers:** Matching Service and Delivery Service
- **Consumer:** Notification Service
- **Consumer group:** `notification-service`
- **Consumer queue:** `notification-requested.notification-service`
- **Content type:** `application/json`

#### Event JSON

```json
{
  "eventId": "a1f8c8a2-452d-4d2a-9b12-9e2b3c6d4180",
  "recipient": "keycloak-user-id",
  "type": "DONATION_RECEIVED",
  "message": "Your shelter has received a donation.",
  "createdAt": "2026-12-08T20:00:00Z"
}
```

#### Field Definitions

| Field | Type | Description |
|---|---|---|
| eventId | UUID | Unique identifier for duplicate detection |
| recipient | String | Keycloak user ID (`sub`) identifying the recipient |
| type | String | Notification category |
| message | String | Human-readable notification content |
| createdAt | ISO-8601 timestamp | Time the notification was requested |

All five fields are required.

#### Notification Types

| Type | Producer | Recipient | Trigger |
|---|---|---|---|
| `DONATION_RECEIVED` | Matching Service | Shelter account | Donation is received |
| `DRIVER_ASSIGNED` | Delivery Service | Restaurant and shelter accounts | A driver is assigned |

For `DRIVER_ASSIGNED`, Delivery Service publishes one notification per recipient, with a distinct `eventId` for each.

#### Processing Rules

- Producers publish to the `notification-requested` exchange, not directly to the consumer queue.
- Each notification has a unique UUID. Retries of the same notification retain the original `eventId`.
- Recipients are identified by their Keycloak user ID (`sub`), not an email address.
- Notification Service stores each new notification in its own PostgreSQL database with status `PENDING`.
- The `eventId` column has a unique constraint. Duplicate events do not create additional notifications.
- Database errors must not be silently treated as successful processing.
- Events associated with database transactions are published after the transaction commits successfully.
- Each service maintains its own Java event record. JSON is the shared contract.

#### Future Email Delivery

Notification Service will eventually resolve the recipient's Keycloak user ID to an email address using an authorized account lookup mechanism.

Notifications may transition from `PENDING` to `SENT` or `FAILED` when delivery is implemented.

Actual email delivery is not included in the current implementation.

## B.8 Delayed Events

RabbitMQ is used to handle delayed pickup reminders.

- Delayed messages are sent to a queue with a time-to-live (TTL).
- The delay queue uses x-message-ttl and x-dead-letter-exchange.
- When the TTL expires, RabbitMQ forwards the message to the appropriate exchange.
- The consumer checks the current pickup status before sending a reminder.
- If the donation has already been picked up or delivered, no reminder is sent.
- Duplicate messages must not create duplicate notifications.

## B.9 Synchronous Service Communication

The proposed synchronous call is from Donation Service to Matching Service to retrieve matching information when a user needs an immediate response.

- The calling service relays the user's authentication token.
- The receiving service validates the token.
- Connection and read timeouts are configured.
- Temporary connection failures, timeouts, and server errors can be retried with backoff.
- Client errors such as 403 and 404 are not retried.
- Retries are limited to safe or idempotent operations.
- A circuit breaker prevents repeated calls to an unavailable service.
- If Matching Service is unavailable, the matching status is returned as pending.
- The fallback must not incorrectly mark an offer as matched.

Tests must cover:

- Successful synchronous requests.
- Temporary failure followed by a successful retry.
- Permanent failure with fallback behavior.

The exact synchronous endpoint, retry limits, and timeout settings will be confirmed by the service owners.

## B.10 Edge Service Security

- Users authenticate through Keycloak.
- External business API requests go through Edge Service.
- Edge Service relays the authentication token to the appropriate service.
- Business services validate JWTs and enforce role-based permissions.
- CSRF protection remains enabled in Edge Service.
- State-changing browser requests include the X-XSRF-TOKEN header using the value from the XSRF-TOKEN cookie.
- Requests without the required CSRF token return 403 Forbidden.
- Business services enforce authorization rules even when requests originate from another service.

## B.11 Kubernetes Communication

- All platform and business services run in the same Kubernetes cluster.
- Services communicate using Kubernetes Service names instead of localhost.
- Only Edge Service and Keycloak are accessible from outside the cluster.
- PostgreSQL, Redis, and RabbitMQ remain internal.
- Each business service owns its database.
- Environment-specific configuration is provided through environment variables, ConfigMaps, and Secrets.
- Sensitive credentials are stored in Kubernetes Secrets.
- Real credentials must not be committed to GitHub.
- Services provide readiness and liveness probes.
- Kubernetes configuration is maintained in the deployment repository.

## B.12 Known Limitations

- The dual-write problem from Sprint 1 remains unless a transactional outbox is implemented.
- Notification delivery and matching behavior are limited to the requirements of Sprint 2.
- Additional services and features may be implemented in future development.
- The relationship between Route Service and Delivery Service is pending final architecture confirmation.
- Proposed API endpoints and event contracts may change following team review.

## Contract Changes

Changes to these contracts must be made through a pull request and approved by all team members.

All affected services must follow the agreed contracts. Any changes to API endpoints, event structures, business rules, or service communication must be documented before implementation.


# Harvest Share - Service Contracts

## B.1 Roles and Users

Harvest Share currently uses two established roles: donor and volunteer.

| Role | Test Username | Permissions |
| --- | --- | --- |
| donor | david | Post food donation offers, view available offers, and generate monthly donation reports |
| volunteer | vera | View available offers, claim offers, and confirm assigned pickups and deliveries |

Test account passwords are configured separately for local development.

User identity and roles are obtained from the authentication token, not from the request body.

A shelter role is proposed for the updated Sprint 2 donation acceptance workflow. The exact role name and permissions require team confirmation.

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

The following contracts extend the existing Sprint 1 functionality.

Existing Sprint 1 contracts remain unchanged unless otherwise agreed by the team.

Implemented contracts and proposed integrations are identified throughout this document.

## B.4 Service Responsibilities

| Service | Responsibility |
| --- | --- |
| Donation Service | Create, manage, and claim food donation offers, and manage shelter acceptance |
| Matching Service | Match food offers with eligible food banks |
| Delivery Service | Assign volunteer drivers, manage pickup and delivery, and store completed donation records |
| Notification Service | Consume notification requests from Matching Service and Delivery Service |
| Receiver Service | Store food bank information and restrictions |
| Donor Service | Store donor and restaurant information |
| Driver Service | Store volunteer driver information |
| Edge Service | Authentication, authorization, routing, and CSRF protection |
| Reporting Service | Generate monthly reports of completed donations for authenticated restaurants |

The existing Route Service will remain in place until the team confirms its relationship with Delivery Service.

Receiver, Donor, and Driver Services are proposed architecture extensions.

Reporting Service has been implemented as an independent Spring Boot microservice. Live integration with Delivery Service and Edge Service remains pending.

## B.5 Sprint 2 API Endpoints

| Method | Path | Required Role | Request Body | Responses |
| --- | --- | --- | --- | --- |
| GET | /matching/offers/{offerId} | Authenticated user | None | 200: Offer and the food banks it was matched with; 404: Offer not seen by Matching Service |
| POST | /delivery/{offerId}/pickup | volunteer | None | 200: Pickup confirmed; 404: Not found; 409: Invalid status; 403: Forbidden |
| POST | /delivery/{offerId}/complete | volunteer | None | 200: Delivery confirmed; 404: Not found; 409: Invalid status; 403: Forbidden |
| GET | /delivery/{offerId} | Authenticated user | None | 200: Delivery status; 404: Not found |
| GET | /reporting/reports/monthly?year=2026&month=12 | donor | None | 200: Monthly report; 400: Invalid parameters; 401: Unauthorized; 403: Forbidden; 502: Invalid downstream response; 503: Delivery Service unavailable |

These external endpoints must be confirmed by the respective service owners.

Reporting Service internally exposes:

GET /reports/monthly?year=2026&month=12

The proposed external Edge Service path is:

GET /reporting/reports/monthly?year=2026&month=12

The internal Reporting Service endpoint has been implemented and tested. External routing through Edge Service remains pending.

The shelter acceptance endpoint and automatic driver assignment workflow require final confirmation from the respective service owners.

Unauthenticated requests return 401 Unauthorized. Authenticated users without the required permissions receive 403 Forbidden.

### Matching Response

```json
{
  "offerId": 6,
  "title": "Bread",
  "quantity": 12,
  "category": "bakery",
  "goodUntil": "2026-12-20T21:00:00Z",
  "shelters": [
    { "id": 2, "name": "Downtown Kitchen" }
  ]
}
```

An offer with no eligible food bank returns 200 with an empty shelters list.

## B.6 Business Rules

### Donation and Matching

- Food banks must be eligible to receive the offered food.
- Matching considers operating hours, storage capabilities, food restrictions, and donation expiration.
- A food bank is eligible when it is open at the time of matching, its capacity is at least the offered quantity, it can store the food category (ambient, chilled or frozen), and it has not excluded the category.
- Which eligible food banks are notified depends on the Matching Service strategy: best-fit (one food bank, the least spare capacity) or broadcast (all eligible). Default is best-fit.
- Each match publishes one OfferMatched and one NotificationRequested of type DONATION_RECEIVED.
- Expired food offers cannot be matched or claimed.
- An eligible food bank can accept an available donation.
- A donation cannot be accepted by multiple food banks.
- An accepted donation triggers the volunteer driver assignment workflow.

### Pickup and Delivery

- Only the volunteer assigned to a donation can confirm its pickup and delivery.
- A donation must be picked up before it can be marked as delivered.
- Duplicate pickup or delivery requests must not create duplicate records.
- Delivery Service stores completed donation records.
- Completed donation records must retain the original restaurant identity for reporting.

### Monthly Reporting

- Only authenticated users with the donor role can generate monthly donation reports.
- Monthly reports include only completed donations belonging to the authenticated restaurant.
- Restaurant identity is obtained from the authentication token.
- The selected month must be between 1 and 12.
- The selected year must be between 2000 and 9999.
- A restaurant with no completed donations for the selected month receives an empty report.
- The report includes the total number of completed donations, total quantity, and individual donation details.
- Reporting Service generates reports on demand without maintaining its own database.
- Delivery Service is responsible for filtering completed donations by restaurant identity and reporting period.

### General Rules

- Business rules are enforced by the service that owns the data.
- Database changes are managed through Flyway migrations where applicable.
- User identity is obtained from the authentication token.

The shelter acceptance and automatic driver assignment rules represent the target Sprint 2 workflow and require final integration verification.

## B.7 Sprint 2 Event Contracts

| Event | RabbitMQ Destination | Producer | Consumer | Consumer Group |
| --- | --- | --- | --- | --- |
| OfferClaimed | offer-claimed | Donation Service | Route Service | route-service |
| OfferPosted | offer-posted | Donation Service | Matching Service | matching-service |
| OfferMatched | offer-matched | Matching Service | Notification Service | notification-service |
| FoodPickedUp | food-picked-up | Delivery Service | Notification Service | notification-service |
| FoodDelivered | food-delivered | Delivery Service | Notification Service | notification-service |
| PickupOverdue | pickup-overdue | Delivery Service | Notification Service | notification-service |
| NotificationRequested | notification-requested | Matching Service and Delivery Service | Notification Service | notification-service |

Existing and proposed event contracts are retained until the team confirms any replacements.

### Updated Donation Event Workflow

The updated Sprint 2 architecture includes the following proposed asynchronous workflows:

| Business Event | Producer | Consumer | Purpose |
| --- | --- | --- | --- |
| New donation created | Donation Service | Matching Service | Identify eligible food banks (implemented as OfferPosted) |
| Donation accepted | Donation Service | Delivery Service | Begin volunteer driver assignment |

The final event names, RabbitMQ destinations, consumer groups, and JSON payloads must be confirmed by the respective service owners.

### OfferPosted Event

- Event: OfferPosted
- RabbitMQ destination: offer-posted
- Destination type: Exchange
- Producer: Donation Service
- Consumer: Matching Service
- Consumer group: matching-service

```json
{
  "eventId": "0e8cbe06-5d45-4109-9be9-d114c64cd5f9",
  "offerId": 6,
  "title": "Bread",
  "quantity": 12,
  "category": "bakery",
  "goodUntil": "2026-12-20T21:00:00Z",
  "donor": "david"
}
```

- Published after the offer is saved and the transaction commits.
- Matching Service records the eventId in its processed_event table. A redelivered event is ignored.
- Expired offers are recorded but not matched.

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
  "recipient": "downtown",
  "type": "DONATION_RECEIVED",
  "message": "Your shelter has received a donation: Bread",
  "createdAt": "2026-12-08T20:00:00Z"
}
```

#### Field Definitions

| Field | Type | Description |
| --- | --- | --- |
| eventId | UUID | Unique identifier for duplicate detection |
| recipient | String | Keycloak username (`preferred_username`) of the recipient |
| type | String | Notification category |
| message | String | Human-readable notification content |
| createdAt | ISO-8601 timestamp | Time the notification was requested |

All five fields are required.

#### Notification Types

| Type | Producer | Recipient | Trigger |
| --- | --- | --- | --- |
| `DONATION_RECEIVED` | Matching Service | Shelter account | Donation is received |
| `DRIVER_ASSIGNED` | Delivery Service | Restaurant and shelter accounts | A driver is assigned |

For `DRIVER_ASSIGNED`, Delivery Service publishes one notification per recipient, with a distinct `eventId` for each.

#### Processing Rules

- Producers publish to the `notification-requested` exchange, not directly to the consumer queue.
- Each notification has a unique UUID. Retries of the same notification retain the original `eventId`.
- Recipients are identified by their Keycloak username, not an email address. Shelter accounts (`northside`, `downtown`, `campus`, `riverside`) exist as Keycloak users with the `shelter` role so the lookup works for them too.
- Notification Service stores each new notification in its own PostgreSQL database with status `PENDING`.
- The `eventId` column has a unique constraint. Duplicate events do not create additional notifications.
- Database errors must not be silently treated as successful processing.
- Events associated with database transactions are published after the transaction commits successfully.
- Each service maintains its own Java event record. JSON is the shared contract.

#### Email Delivery

Notification Service resolves the recipient username to an email address through the Keycloak admin API (`GET /admin/realms/HarvestShare/users?username={recipient}&exact=true`), using the `notification-service` client's service account (`view-users` role). The email is sent through Mailpit and the notification moves from `PENDING` to `SENT`.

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

Reporting Service makes a synchronous REST API call to Delivery Service to retrieve completed donation records for monthly reports.

Donation Service makes a synchronous REST API call to Matching Service when a shelter accepts an offer, to check that the shelter can take the food category.

### Shelter Eligibility Endpoint

GET /shelters/{shelter}/eligibility?category=bakery

Internal, Matching Service only. The caller relays the user's token. 200 with the result, 404 if the shelter account is unknown.

```json
{
  "shelter": "downtown",
  "category": "bakery",
  "eligible": true
}
```

A shelter is eligible for a category when it can store it (ambient, chilled or frozen) and has not excluded it. Opening hours and capacity are checked by the asynchronous matching, not here. Donation Service retries with backoff, opens a circuit after repeated failures, and answers 503 when Matching Service cannot be reached.

### Communication Rules

- The calling service relays the user's authentication token.
- The receiving service validates the token.
- Connection and read timeouts are configured.
- Temporary connection failures, timeouts, and server errors may be retried with limited backoff.
- Client errors such as 403 and 404 are not retried.
- Retries are limited to safe or idempotent operations.
- A circuit breaker prevents repeated calls to an unavailable service.
- Fallback responses must not return misleading business data.

### Reporting Service Resilience

Reporting Service uses Spring Cloud Circuit Breaker with Resilience4j.

| Configuration | Value |
| --- | --- |
| Connection timeout | 2 seconds |
| Read timeout | 3 seconds |
| Time limiter | 6 seconds |
| Circuit breaker sliding window | 10 calls |
| Minimum number of calls | 5 |
| Failure rate threshold | 50% |
| Open state duration | 10 seconds |
| Permitted calls in half-open state | 3 |

Reporting Service returns HTTP 503 Service Unavailable when Delivery Service cannot be reached.

The fallback does not return an empty report because an unavailable service does not mean that the restaurant has no completed donations.

HTTP client errors are configured to be excluded from circuit breaker failure counting. Their propagation requires additional verification.

### Testing Requirements

Tests must cover:

- Successful synchronous requests.
- JWT token relay.
- Connection and read timeouts.
- Temporary failure followed by a successful retry.
- Permanent failure with fallback behavior.
- Circuit breaker activation after repeated failures.

Reporting Service HTTP communication, JWT relay, and unavailable-service fallback have been tested.

Retry implementation, circuit breaker activation testing, and live Delivery Service integration remain pending.

## B.10 Edge Service Security

- Users authenticate through Keycloak.
- External business API requests go through Edge Service.
- Edge Service relays the authentication token to the appropriate service.
- Business services validate JWTs and enforce role-based permissions.
- CSRF protection remains enabled in Edge Service.
- State-changing browser requests include the X-XSRF-TOKEN header using the value from the XSRF-TOKEN cookie.
- Requests without the required CSRF token return 403 Forbidden.
- Business services enforce authorization rules even when requests originate from another service.
- Reporting Service requires the donor role for monthly report requests.
- Restaurant identity is obtained from the JWT rather than a user-provided request parameter.
- Delivery Service must enforce restaurant-specific ownership when returning completed donation records.

## B.11 Kubernetes Communication

- All platform and business services are intended to run in the same Kubernetes cluster.
- Services communicate using Kubernetes Service names instead of localhost.
- Only Edge Service and Keycloak are intended to be accessible from outside the cluster.
- PostgreSQL, Redis, and RabbitMQ remain internal.
- Stateful business services own their respective databases.
- Reporting Service does not require its own database.
- Environment-specific configuration is provided through environment variables, ConfigMaps, and Secrets.
- Sensitive credentials are stored in Kubernetes Secrets.
- Real credentials must not be committed to GitHub.
- Services provide readiness and liveness probes.
- Kubernetes configuration is maintained in the deployment repository.
- Port forwarding may be used for local development and independent service testing.

## B.12 Known Limitations

- The dual-write problem from Sprint 1 remains unless a transactional outbox is implemented.
- Notification delivery and matching behavior are limited to the requirements of Sprint 2.
- Additional services and features may be implemented in future development.
- The relationship between Route Service and Delivery Service is pending final architecture confirmation.
- Proposed API endpoints and event contracts may change following team review.
- Shelter acceptance and automatic driver assignment contracts require final confirmation.
- Reporting Service integration with live Delivery Service data remains pending.
- Reporting Service routing through Edge Service remains pending.
- Restaurant-specific filtering must be verified with Delivery Service.
- Retry behavior and circuit breaker activation require additional verification.
- Reporting Service currently uses a locally built development Docker image.
- Shared Tilt and CI image publishing integration remains pending.

## B.13 Reporting Service Contract

### Service Information

| Property | Value |
| --- | --- |
| Service name | reporting-service |
| Application port | 9006 |
| Kubernetes Service port | 80 |
| Required role | donor |
| Database | Not required |
| Communication | Synchronous REST API |
| Downstream dependency | Delivery Service |

### Monthly Report Endpoint

Internal endpoint:

GET /reports/monthly?year=2026&month=12

This endpoint is implemented in Reporting Service.

Proposed external Edge Service endpoint:

GET /reporting/reports/monthly?year=2026&month=12

The external endpoint requires confirmation from the Edge Service owner.

### Request Parameters

| Parameter | Type | Required | Validation |
| --- | --- | --- | --- |
| year | Integer | Yes | Between 2000 and 9999 |
| month | Integer | Yes | Between 1 and 12 |

The request must include a valid JWT with the donor role.

The restaurant username is obtained from the JWT `preferred_username` claim rather than a request parameter.

The original JWT is forwarded to Delivery Service so that Delivery Service can identify the authenticated restaurant and enforce ownership.

### Example Monthly Report Response

HTTP 200 OK

```json
{
  "restaurant": "david",
  "year": 2026,
  "month": 12,
  "totalDonations": 2,
  "totalQuantity": 35,
  "donations": [
    {
      "donationId": 42,
      "title": "Bread",
      "quantity": 20,
      "category": "Bakery",
      "shelter": "Community Food Bank",
      "completedAt": "2026-12-08T19:00:00Z"
    },
    {
      "donationId": 43,
      "title": "Vegetables",
      "quantity": 15,
      "category": "Produce",
      "shelter": "Community Food Bank",
      "completedAt": "2026-12-09T18:00:00Z"
    }
  ]
}
```

The example represents sample completed donation data.

### Response Fields

| Field | Type | Description |
| --- | --- | --- |
| restaurant | String | Authenticated restaurant username |
| year | Integer | Selected report year |
| month | Integer | Selected report month |
| totalDonations | Integer | Number of completed donations |
| totalQuantity | Long | Sum of completed donation quantities |
| donations | Array | Individual completed donation records |

### Empty Report Response

If Delivery Service confirms that no completed donations exist for the selected period, Reporting Service returns HTTP 200 with an empty donations array.

```json
{
  "restaurant": "david",
  "year": 2026,
  "month": 12,
  "totalDonations": 0,
  "totalQuantity": 0,
  "donations": []
}
```

### Delivery Service Integration

- Caller: Reporting Service
- Receiver: Delivery Service
- Communication type: Synchronous REST API
- HTTP method: GET
- Authentication: Original user JWT is forwarded

Proposed downstream endpoint:

GET /deliveries/completed?year=2026&month=12

Delivery Service must validate the JWT and return only completed donations belonging to the authenticated restaurant for the requested month and year.

Reporting Service does not directly access the Delivery Service database.

### Proposed Delivery Service Response

```json
[
  {
    "donationId": 42,
    "title": "Bread",
    "quantity": 20,
    "category": "Bakery",
    "shelter": "Community Food Bank",
    "completedAt": "2026-12-08T19:00:00Z"
  }
]
```

### Downstream Response Fields

| Field | Type | Description |
| --- | --- | --- |
| donationId | Long | Unique donation identifier |
| title | String | Donation title |
| quantity | Integer | Quantity of donated food |
| category | String | Food category |
| shelter | String | Receiving food bank or shelter |
| completedAt | ISO-8601 timestamp | Time the delivery was completed |

If no completed donations exist, Delivery Service returns an empty JSON array.

The downstream endpoint, response format, restaurant ownership filtering, and reporting period boundaries require confirmation from the Delivery Service owner.

### Error Responses

| Status | Description |
| --- | --- |
| 400 | Missing or invalid year or month |
| 401 | Missing or invalid authentication |
| 403 | User does not have the donor role |
| 502 | Missing downstream response body |
| 503 | Delivery Service is temporarily unavailable |

Errors use application/problem+json.

### Example Error Response

```json
{
  "type": "about:blank",
  "title": "Service Unavailable",
  "status": 503,
  "detail": "Delivery Service is temporarily unavailable",
  "instance": "/reports/monthly"
}
```

### Kubernetes Configuration

| Property | Value |
| --- | --- |
| Deployment | reporting-service |
| Service | reporting-service |
| Service type | ClusterIP |
| Container port | 9006 |
| Service port | 80 |
| Development image | reporting-service:dev |
| CPU request | 100m |
| CPU limit | 500m |
| Memory request | 256Mi |
| Memory limit | 512Mi |

Environment variables:

- `KEYCLOAK_ISSUER_URI`: Keycloak realm issuer URL.
- `DELIVERY_SERVICE_URL`: Delivery Service base URL.

The development Kubernetes configuration uses the internal Delivery Service name.

Health endpoints:

- `/actuator/health`
- `/actuator/health/readiness`
- `/actuator/health/liveness`

Deployment manifests are maintained in the harvest-share-deployment repository using Kustomize base and development overlay configurations.

### Implementation and Testing Status

The following Reporting Service implementation and verification tasks have been completed:

- Spring Boot microservice implementation.
- Monthly reporting API and response models.
- Synchronous HTTP client for Delivery Service.
- JWT token relay.
- Donor role authorization.
- Request parameter validation.
- Monthly report calculations.
- Empty report handling.
- Connection and read timeout configuration.
- Circuit breaker configuration.
- Unavailable-service fallback.
- Successful Gradle build.
- Eight passing automated tests.
- Docker image build and container execution.
- Successful Kubernetes deployment.
- Kubernetes health probe verification.
- Real Keycloak donor authentication.
- HTTP 401 response for unauthenticated requests.
- HTTP 403 response for insufficient permissions in automated tests.
- HTTP 400 response for invalid month values.
- HTTP 503 response when Delivery Service is unavailable.
- Monthly report generation using mocked completed donation records.
- HTTP communication and JWT relay using a simulated downstream service.

The following integration and verification tasks remain pending:

- Confirm Delivery Service endpoint and response format.
- Verify monthly reports using live completed donation records.
- Verify restaurant-specific ownership filtering.
- Verify volunteer rejection using a real Keycloak token.
- Verify circuit breaker activation after repeated failures.
- Implement and verify limited retries with backoff.
- Integrate Reporting Service with Edge Service.
- Integrate Reporting Service with the shared Tilt and CI workflow.

### Related Repositories

- [Reporting Service](https://github.com/harvest-share-team3/reporting-service)
- [Harvest Share Deployment](https://github.com/harvest-share-team3/harvest-share-deployment)

---

## Contract Changes

Changes to these contracts must be made through a pull request and approved by all team members.

All affected services must follow the agreed contracts. Any changes to API endpoints, event structures, business rules, or service communication must be documented before implementation.

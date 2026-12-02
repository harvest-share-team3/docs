
# Harvest Share - Service Contracts

## B.1 Roles and Users

Harvest Share uses two roles for Sprint 1: donor and volunteer.

| Role | Test Username | Password | Permissions |
| --- | --- | --- | --- |
| donor | david | password | Post food donation offers and view available offers |
| volunteer | vera | password | View available offers and claim an offer |

These test credentials are for local development only.

User identity and roles are obtained from the authentication token, not from the request body.

## B.2 API Endpoints

All requests go through the Edge Service.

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
  "goodUntil": "2026-12-02T21:00:00Z"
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
  "goodUntil": "2026-12-02T21:00:00Z"
}
```

### Event Rules

- The event is published after the claim transaction commits successfully.
- Each event has a unique eventId.
- Route Service records processed event IDs in its own database to prevent duplicate processing.
- Each service maintains its own Java event class.
- Services do not share an event class library. JSON is the contract.

### Known Limitation

donation service sends the event to rabbitmq after the transaction commits, not inside it. if the service crashes between the commit and the send, the offer is claimed in the database but the event never goes out. this is the dual write problem. a transactional outbox fixes it and that comes in a later sprint.

## Contract Changes

Changes to these contracts must be made through a pull request and approved by all team members.

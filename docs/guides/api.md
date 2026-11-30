# EventFlow API

The REST contracts of Catalog, Booking and Notification, the internal Payment flow, and the
reservation lifecycle behind them. Design rationale lives in the ADRs linked from each section.

[Project README](../../README.md) · [Running EventFlow](run.md) · [Repository layout](repository.md)

Swagger UI and the OpenAPI JSON are served by Catalog, Booking and Notification on
`/swagger-ui.html` and `/v3/api-docs` (`:8081`, `:8082`, `:8083`). Payment exposes no REST API.

## Common conventions

- `X-User-Id` carries the demo user; it is **not** authentication. `userId` travels in the query
  string only for Notification's mailbox.
- `Idempotency-Key` makes a retried reservation creation return the original response instead of
  holding twice.
- Errors use `application/problem+json` (RFC 9457) with `code` and `traceId` extensions.
- `X-Request-Id` is echoed back and used as `traceId` when present.

## Catalog

| Method | Path                              | Description                                  |
| ------ | --------------------------------- | -------------------------------------------- |
| POST   | `/api/venues`                     | Create a venue                               |
| GET    | `/api/venues`                     | List venues                                  |
| POST   | `/api/events`                     | Create an event in `DRAFT` with ticket types  |
| GET    | `/api/events?from=&to=&page=&size=` | Paginated list of `PUBLISHED` events       |
| GET    | `/api/events/{eventId}`           | Event detail with ticket types               |
| POST   | `/api/events/{eventId}/publish`   | Publish a `DRAFT` event                      |

`GET /api/events` returns only `PUBLISHED` events. Publishing is `DRAFT -> PUBLISHED`, and a second
call answers `409` (ADR 0002). The publication rules — capacity, price and unique ticket-type
names — live in the `Event` aggregate.

<details>
<summary>Create a venue, create an event in <code>DRAFT</code>, publish it</summary>

```bash
curl -s -X POST localhost:8081/api/venues -H 'Content-Type: application/json' -d '{
  "name": "Arena Sur", "address": "Calle 1, Madrid", "capacity": 5000
}'

curl -s -X POST localhost:8081/api/events -H 'Content-Type: application/json' -d '{
  "name": "Java Meetup 2026",
  "venueId": "<venue-id>",
  "startsAt": "2026-12-01T19:00:00Z",
  "ticketTypes": [
    { "name": "General", "price": 25.00, "capacity": 400 },
    { "name": "VIP", "price": 60.00, "capacity": 50 }
  ]
}'

curl -s -X POST localhost:8081/api/events/<event-id>/publish
```

</details>

## Booking

| Method | Path                                        | Description                                         |
| ------ | ------------------------------------------- | --------------------------------------------------- |
| GET    | `/api/events/{eventId}/availability`        | Capacity/available/held/sold per ticket type        |
| POST   | `/api/waiting-room/{eventId}/join`          | Join the queue; returns position or admission token |
| GET    | `/api/waiting-room/{eventId}/status`        | Poll the position; returns `NOT_JOINED`, `WAITING` or `ADMITTED` |
| POST   | `/api/reservations`                         | Hold units; requires `X-User-Id` + `Idempotency-Key` and, while the event has a queue, `X-Admission-Token` |
| GET    | `/api/reservations/{reservationId}`         | Read the caller's reservation                       |
| POST   | `/api/reservations/{reservationId}/checkout` | `HELD -> PENDING_PAYMENT` and request the payment  |
| POST   | `/api/reservations/{reservationId}/cancel`  | Cancel a `HELD` reservation and release its units   |

Inventory is authoritative in PostgreSQL: units move `available → held` with one conditional
`UPDATE`, and a database `CHECK` keeps `available + held + sold = capacity`
(ADR 0006). The expiry worker returns units from
overdue holds; `Idempotency-Key` makes a retried creation
return the original response instead of holding twice.

A reservation is `HELD` until the user pays. `checkout` requests the payment (`PaymentRequested`);
the payment result then moves it to `CONFIRMED` (units `held → sold`) or `PAYMENT_FAILED` (units
back to `available`). A reservation whose hold expires — `HELD` or `PENDING_PAYMENT` — becomes
`EXPIRED`, and an authorization that arrives afterwards is compensated with a refund instead of
selling released inventory (ADR 0010). `cancel` is only allowed while `HELD`.

Booking never learns an offering over HTTP: publishing the event in Catalog writes
`EventPublished` to the outbox, the relay publishes it, and Booking's consumer provisions the
inventory (ADR 0009). Give the broker a second to deliver before reserving.

<details>
<summary>A full walkthrough: publish, join the queue, hold units, read availability</summary>

```bash
# Publish in Catalog first; Booking provisions inventory from EventPublished.
curl -s -X POST localhost:8081/api/events/<event-id>/publish

EVENT=<event-id>
TYPE=<ticket-type-id>

# Join the waiting room, poll until ADMITTED and keep the token.
curl -s -X POST localhost:8082/api/waiting-room/$EVENT/join -H 'X-User-Id: demo-user'
curl -s localhost:8082/api/waiting-room/$EVENT/status -H 'X-User-Id: demo-user'

# With a queue active, the admission token is required; without one the gate is off.
curl -s -X POST localhost:8082/api/reservations \
  -H 'Content-Type: application/json' \
  -H 'X-User-Id: demo-user' -H 'Idempotency-Key: order-1' \
  -H 'X-Admission-Token: <token>' \
  -d "{\"eventId\":\"$EVENT\",\"items\":[{\"ticketTypeId\":\"$TYPE\",\"quantity\":2}]}"

curl -s localhost:8082/api/events/$EVENT/availability
```

</details>

### Waiting room (Redis)

`POST /api/waiting-room/{eventId}/join` inserts the user once with a server-assigned position;
`GET .../status` is the poll the SPA uses. A scheduled dispatcher admits a batch per event while
PostgreSQL says the event still has `available > 0`, and writes a short-lived admission token. While
the event has a queue, `POST /api/reservations` requires a live `X-Admission-Token` for that user
(`403 NOT_ADMITTED` otherwise); without a queue there is no wait to skip and the gate is off. Join
and reservation creation are rate limited per user in Redis (`429` + `Retry-After`). Redis is a
throttle, never the stock authority: a Redis restart loses the queue but the sale stays correct,
and while Redis is down the gate and limiter fail open (ADR 0011). The counters live in Redis, so
two Booking replicas share the same window; a test starts a second application instance to prove
it.

## Payment (internal) and its simulator

Payment exposes no REST API: it consumes `payment.requested` and `payment.refund-requested` and
publishes `payment.authorized` or `payment.rejected`. Each reservation gets one logical payment, at
most one settled authorization and one audit row per answered provider call (`payment_attempt`);
the call runs inside the consumer transaction, so a timeout rolls the inbox, the payment and the
result event back together and the broker retries instead of finalizing a payment nobody answered.

The provider is the `:payment-simulator` app, a deterministic HTTP double. Its outcome depends on
the amount, so tests and demos need no shared switch:

| Amount                | Answer                                                       |
| --------------------- | ------------------------------------------------------------ |
| below `10.00`         | `REJECTED` (simulated decline)                               |
| cents `.98`           | HTTP `503` (provider outage; the breaker absorbs it)         |
| cents `.99`           | approves after `PAYMENT_SIMULATOR_TIMEOUT_DELAY` (client read timeout) |
| anything else         | `APPROVED`                                                   |

The gateway wraps every call in a Resilience4j circuit breaker (`PAYMENT_CB_*`): after the minimum
number of failed calls it opens, fails fast without calling the provider and lets the message wait
in its retry queue. HTTP timeouts come from `spring.http.clients.*`
(`PAYMENT_PROVIDER_CONNECT_TIMEOUT` / `PAYMENT_PROVIDER_READ_TIMEOUT`). Late authorizations are
compensated: Booking publishes `PaymentRefundRequested` and Payment marks the payment `REFUNDED`
(ADR 0010).

```bash
# Continue the booking example: request the payment, then watch the reservation and the broker.
RESERVATION=<reservation-id>
curl -s -X POST localhost:8082/api/reservations/$RESERVATION/checkout -H 'X-User-Id: demo-user'
curl -s localhost:8082/api/reservations/$RESERVATION -H 'X-User-Id: demo-user'
```

## Notification

| Method | Path                                     | Description                          |
| ------ | ---------------------------------------- | ------------------------------------ |
| GET    | `/api/notifications?userId=&page=&size=` | A user's mailbox, newest first       |

Notification has no write endpoint: entries are created only by consuming `booking.confirmed`,
`booking.cancelled`, `booking.expired` and `booking.payment-failed`. `userId` is required
(`400 USER_ID_REQUIRED` when it is missing or blank), `page` starts at `0` and `size` accepts
`1..100`.

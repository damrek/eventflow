# EventFlow

A ticket-booking platform built as five Spring Boot services and a React SPA, where the interesting
part is not the CRUD: it is selling a limited stock correctly when 200 people press *buy* at the same
time, keeping a message from being lost when the broker dies, and compensating a payment that arrives
after the reservation expired. Every concurrency, idempotency and failure-handling claim on this page
is backed by a test you can run, not by an adjective.

**Status: Phases 0-8 complete** — bootstrap, Catalog, Booking, Events, Payment/Saga, Frontend +
Redis waiting room, Deployment (Compose and k3d), Observability (Prometheus, Grafana, OpenTelemetry,
Tempo) and Portfolio (CI, k6, ADRs, README).

## Quick path

Docker is the only prerequisite. This builds every image, starts the whole system and then runs the
documented flow against it, asserting each state:

```bash
cp .env.example .env
./scripts/stack-up.sh      # build and start profiles "core" and "app", wait for every healthcheck
./scripts/demo.sh          # the same flow as a narrated walkthrough, asserting every state
```

The SPA answers on `http://localhost:8080`, and the host is the only one who can reach it: the front
door binds `127.0.0.1`, like every other published port in the stack.

Where to go next, depending on what you are here for:

| If you want to know | Read |
| --- | --- |
| Why the design looks like this | [The problem it solves](#the-problem-it-solves) |
| Whether the claims hold, and how to run the proof | [How each claim is proven](#how-each-claim-is-proven) |
| How a booking actually travels | [Event flow](#event-flow) |
| How to run it from source, one service per terminal | [Quick start](#quick-start) |

Everything that only matters once you are running it — the containers, the observability stack, the
cluster, seeding and troubleshooting — is in [`docs/guides/run.md`](docs/guides/run.md).

## The problem it solves

A concert hall has 300 seats and a marketing campaign that sends 10,000 people to the same page at
the same minute. Three things go wrong in systems like this, and each one is a design decision here:

1. **Overselling.** Two requests read `available = 1` and both write a hold. EventFlow never reads
   then writes: units move with one conditional `UPDATE`, and a database `CHECK` refuses any state
   where `available + held + sold ≠ capacity` (ADR 0006).
2. **Losing the sale in the gap between the database and the broker.** Writing the row and publishing
   the event are not atomic across two systems. EventFlow writes the event into the same transaction
   (`outbox_event`) and a relay publishes it with publisher confirms (ADR 0009). A broker outage
   delays a message; it cannot lose it.
3. **Charging someone for a ticket that was already released.** Payment is asynchronous, so an
   approval can arrive after the hold expired. EventFlow compensates instead of confirming: the
   reservation stays `EXPIRED`, the units stay released, and a refund is requested (ADR 0010).

Around those three sit a Redis waiting room that is a throttle and never the stock authority
(ADR 0011), a deterministic payment provider double, and one OpenTelemetry trace that crosses HTTP,
the outbox relay and the broker hops.

## What it does

- **Catalog** — venues, events with ticket types, and a `DRAFT → PUBLISHED` publication that enforces
  the capacity, price and unique-name rules; only published events are on sale.
- **Booking** — a live availability view, a hold created once per `Idempotency-Key`, cancellation,
  an expiry worker that releases overdue holds, and the payment result that confirms or compensates.
- **Waiting room** — per-event queue with a server-assigned position, batch admission, short-lived
  admission tokens, and a per-user rate limit shared by every Booking replica.
- **Payment** — an asynchronous authorization through the provider double, wrapped in a circuit
  breaker, with a refund requested when an approval arrives after the reservation expired.
- **Notification** — a user mailbox built only from consumed booking events, idempotent by
  construction.
- **One origin** — the SPA calls `/api/catalog`, `/api/booking` and `/api/notification` on its own
  origin; nginx (Compose) or Traefik (k3d) rewrites the prefix, so the browser never learns where a
  service lives.
- **Observability** — Prometheus metrics with business meters, four provisioned Grafana dashboards,
  ECS JSON logs carrying the trace id, and one Tempo trace per booking.
- **Reproducible delivery** — CI on every PR, deterministic load scenarios, Compose and k3d stacks, and
  a demo script that asserts the whole flow.

## Architecture

```
                    ┌──────────────┐
   React SPA ──────▶│    nginx     │  one origin: /, /api/catalog, /api/booking, /api/notification
   (browser)        │   :8080      │
                    └──────┬───────┘
        ┌──────────────────┼──────────────────┬────────────────────┐
        ▼                  ▼                  ▼                    ▼
   Catalog :8081      Booking :8082     Notification :8083   Payment :8084
   venues, events,    inventory,        user mailbox         authorization + refund
   publication        reservations,                            (no REST API)
                      waiting room
        │                  │                  ▲                    ▲
        └── outbox ────────┴── outbox ────────┴─── consumed ───────┘
                    ┌──────────────────────────────────┐
                    │ RabbitMQ  eventflow.events       │  topic exchange + per-queue retry
                    │ (+ .dlx, retry queues, DLQs)     │  queues with TTLs and DLQs
                    └──────────────────────────────────┘
   PostgreSQL: catalog_db · booking_db · notification_db · payment_db (one owner each)
   Redis: waiting-room queue, admission tokens, rate-limit windows (throttle only)
   Observability: Prometheus · Grafana (dashboards as code) · OTel collector · Tempo
```

The full message flow, with the routing keys and the compensation path, is in
[Event flow](#event-flow).

### The invariants behind it

| Invariant | Where it lives |
| --- | --- |
| PostgreSQL is the source of truth for stock and reservations; Redis never decides availability | ADR 0006, ADR 0011 |
| Each service owns its database; no shared entities, tables or repositories | ADR 0005 |
| Units move only through conditional statements, protected by a `CHECK` | ADR 0006 |
| Events leave through a transactional outbox; consumers are idempotent; delivery is at-least-once | ADR 0009 |
| Payment is a saga with an explicit compensation for late authorizations | ADR 0010 |
| Business rules live in aggregates, never in controllers, listeners or scripts | ADR 0005 |

## How each claim is proven

| Claim | Test | Command |
| --- | --- | --- |
| 100 units, 200 simultaneous holds: exactly 100 held, never negative, `available + held + sold = capacity` | `ReservationConcurrencyTest` | `./gradlew :booking:test --tests "*ReservationConcurrencyTest"` |
| A stopped broker leaves the event in the outbox and the relay publishes it when the broker returns | `EventPublicationIntegrationTest` (Catalog) | `./gradlew :catalog:test --tests "*EventPublicationIntegrationTest"` |
| A duplicate delivery produces one effect; an unreadable event ends in the DLQ | `NotificationConsumerTest`, `EventPublishedConsumerTest` (Booking) | `./gradlew :notification:test :booking:test` |
| Payment approves, rejects, times out, survives a duplicate and compensates a late authorization | `PaymentConsumerTest`, `PaymentGatewayCircuitBreakerTest` (Payment), `PaymentSagaIntegrationTest` (Booking) | `./gradlew :payment:test :booking:test` |
| The waiting room admits in batches, tokens expire, two replicas share one window, a Redis restart never oversells | `WaitingRoomIntegrationTest`, `WaitingRoomRateLimitTest`, `RateLimitSharedStateTest`, `WaitingRoomRedisOutageTest` | `./gradlew :booking:test` |
| The SPA walks catalog → waiting room → reservation → payment → mailbox with no simulated confirmation | `criticalFlow.test.tsx` | `cd frontend && npm test` |
| One trace links the Booking request, the broker hops, the payment and the notification consumer | `observability-verify.sh` | `./scripts/observability-verify.sh` |
| The pipeline runs the real gates, with pinned actions and no load test per PR | `ci-invariants-test.sh` | `./scripts/ci-invariants-test.sh` |
| The documented flow works end to end on the running stack | `demo.sh` | `./scripts/demo.sh` |
| Under a 200-attempt burst on 50 units, exactly 50 holds are created and the sum still equals capacity | `reservation-contention` scenario | `./scripts/load-test.sh reservation-contention` |

## Performance

Two k6 scenarios, measured on this machine and committed with their raw results
([`docs/performance`](docs/performance/README.md)):

| Scenario | Result on the recorded run |
| --- | --- |
| `read-path` — event list + availability, ramping to 20 iterations/s | 0 % failed, avg 2.0 ms, p95 2.3 ms |
| `reservation-contention` — 40 VUs × 5 attempts on 50 units | exactly 50 holds created, 150 refused, 0 other answers, `0 + 50 + 0 = 50` after the run |

Those numbers describe one host and one warm stack; the README of the scenarios says what they do
**not** prove.

## Screenshots

Taken from the running Compose stack with a headless browser, so they are the real UI and the real
metrics, not mockups.

| | |
| --- | --- |
| ![The catalog with three published events](docs/assets/catalog.png) | ![Event detail with live availability](docs/assets/event-detail.png) |
| Catalog: only `PUBLISHED` events, served by Catalog | Event detail: live availability from Booking, ticket form |
| ![Waiting room queue position](docs/assets/waiting-room.png) | ![A confirmed reservation](docs/assets/reservation-confirmed.png) |
| Waiting room: position and waiting count from Redis, refreshed every 2 s | Reservation: `CONFIRMED` reported by Booking, payment status from the saga |
| ![The business dashboard](docs/assets/grafana-business.png) | ![The REST dashboard](docs/assets/grafana-rest.png) |
| Business dashboard: attempts, confirmations, conflicts, expirations, waiting users and the three provider failure reasons — provisioned from JSON, not clicked | REST dashboard: p50/p95/p99 per service, 5xx ratio and errors by status |
| ![One booking as a single trace](docs/assets/tempo-trace.png) | |
| One booking, one trace: the checkout request, the outbox relay, `payment.requested`, the provider call, `payment.authorized`, the result consumer and the notification consumer — 12 spans, 4 services, 1.89 s | |

Those screenshots come from the local stack, not from a design tool. The trace id in the image is the
one `./scripts/observability-verify.sh` asserted during that run.

## Stack

Versions are verified against Context7, Maven Central/npm metadata and official documentation
before being added (see `docs/adr/0001-version-stack.md`).

| Layer        | Technology                                          |
| ------------ | --------------------------------------------------- |
| Backend      | Java 21, Spring Boot 4.2.0, Spring MVC, Spring Data JPA |
| Build        | Gradle 9.9.2 (wrapper), version catalog             |
| Boilerplate  | Lombok 1.18.48 (build-time only, policy in ADR 0004) |
| Database     | PostgreSQL 18, Flyway 12.11.0 (managed by Boot)     |
| API docs     | springdoc-openapi 3.2.1 (Swagger UI)                |
| Messaging    | RabbitMQ 4.2, Spring AMQP 4.2 (AMQP 0.9.1), Outbox/Inbox |
| Resilience   | Resilience4j 2.4.0 circuit breaker, Boot `RestClient` |
| Throttle     | Redis 8 (waiting room, admission tokens, rate limit; ADR 0011) |
| Frontend     | React 19.3.1, Vite 8.3.8, TypeScript 5.9.3, Tailwind CSS 4.3.5, TanStack Query 5.108.1 (ADR 0012) |
| Tests        | JUnit 6, AssertJ, Testcontainers 2.0.5, Awaitility; Vitest 5 + Testing Library |
| Local infra  | Docker Compose (PostgreSQL + RabbitMQ + Redis, profile `core`) |
| Deployment   | Container images (multi-stage, non-root), Compose profile `app`, k3d + Traefik (ADR 0013) |
| Observability | Micrometer + Prometheus, Grafana dashboards as code, OpenTelemetry → Collector → Tempo (ADR 0014) |

## Prerequisites

- JDK 21 (`java -version` must report 21). If `java` is not on your `PATH`, export
  `JAVA_HOME` pointing to a JDK 21 installation; the Gradle wrapper reads it.
- Docker with Compose v2
- Node.js 22+ and npm 11 for the frontend (`frontend/package-lock.json` is committed)

Gradle is not required: use the wrapper.

## Quick start

Infrastructure first; this command returns when the containers are up:

```bash
cp .env.example .env
docker compose --profile core up -d  # PostgreSQL :5432, RabbitMQ :5672 (UI :15672), Redis :6379
```

Every service command below is a **long-running foreground process**: run each one in its own
terminal and leave it running.

| Terminal | Command | Serves |
| -------- | ------- | ------ |
| 1 | `./gradlew :catalog:bootRun` | Catalog API on `:8081` |
| 2 | `./gradlew :booking:bootRun` | Booking API on `:8082` |
| 3 | `./gradlew :notification:bootRun` | Notification API on `:8083` |
| 4 | `./gradlew :payment-simulator:bootRun` | Simulated provider on `:8085` |
| 5 | `./gradlew :payment:bootRun` | Payment service on `:8084` (internal, no REST API) |
| 6 | `cd frontend && npm ci && npm run dev` | SPA on `http://localhost:5173` |

From any other terminal, confirm the backend is up:

```bash
for port in 8081 8082 8083 8084 8085; do curl -fsS "localhost:$port/actuator/health"; echo; done
```

Or start the five services and the SPA together in the background, with one log per process under
`build/dev/`:

```bash
./scripts/dev-up.sh     # infrastructure, missing databases, jars, services, SPA; waits until ready
./scripts/dev-down.sh   # stop what dev-up started (add --infra to stop the containers too)
```

A service that is already healthy on its port is reused and not touched by `dev-down`.

The whole system also runs in containers, with the SPA at `http://localhost:8080`:

```bash
./scripts/stack-up.sh
./scripts/stack-verify.sh
```

For the container stack, observability, k3d, seeding, ports and database repair, see
[`docs/guides/run.md`](docs/guides/run.md).

## Tests

```bash
./gradlew build                     # every service, unit + integration
cd frontend && npm ci && npm test   # Vitest + Testing Library
cd frontend && npm run build        # tsc -b + Vite
./scripts/ci-invariants-test.sh     # the CI contract, statically
./scripts/demo.sh                   # the documented flow, asserted, against a running stack
```

Integration tests start real PostgreSQL, RabbitMQ and Redis through Testcontainers, and the Payment
tests talk to a real HTTP provider double: no H2, no in-memory database, no mocked broker and no
mocked Redis (ADR 0003). The proof table above is the phase gate, test by test. Per-service commands,
lint/format and k6 are in [`docs/guides/repository.md`](docs/guides/repository.md).

## API

Catalog, Booking (including the waiting room), Payment and Notification are documented in
[`docs/guides/api.md`](docs/guides/api.md): endpoint tables, the reservation lifecycle, the
provider-simulator amount rules and runnable examples. Swagger UI and OpenAPI JSON are at
`/swagger-ui.html` and `/v3/api-docs` on `:8081`, `:8082` and `:8083`.

## Event flow

```
Catalog ──outbox──▶ eventflow.events ──▶ booking.event-published ──▶ Booking (inventory)
Booking ──outbox──▶ eventflow.events ──▶ payment.payment-requested ─▶ Payment (provider call)
Payment ──outbox──▶ eventflow.events ──▶ booking.payment-result ────▶ Booking (confirm/compensate)
Booking ──outbox──▶ eventflow.events ──▶ notification.booking-events ─▶ Notification (mailbox)
Booking ──outbox──▶ eventflow.events ──▶ payment.payment-requested ─▶ Payment (refund)
```

- **Producer side (ADR 0009):** every event is written to `outbox_event` in the same transaction as
  its business change. A relay publishes with publisher confirms and marks the row published only
  after the confirm, so a broker outage delays delivery instead of losing the event.
- **Consumer side:** the inbox row `(consumer_name, event_id)` commits with the business effect, so
  a redelivery is a no-op. Malformed envelopes and unknown `eventVersion`s are rejected at once.
- **Retries:** each consumer queue has three retry queues (TTL `5s`, `15s`, `45s`); after the last
  attempt the message lands in `<queue>.dlq`. The recoverer writes the attempt number into the
  message (`x-eventflow-retry-attempt`), so the history survives the republish, a broker restart
  and several replicas. Configure the delays with `EVENTFLOW_RETRY_DELAYS`.
- Delivery is at-least-once, never exactly-once; the mailbox is idempotent by construction.

## What this is not

Being explicit about the limits is part of the design:

- **Not authentication.** `X-User-Id` is a browser-local demo identity, clearly labelled as such in
  the UI. It would be the first thing to replace with a real identity provider.
- **Not exactly-once.** Delivery is at-least-once with idempotent consumers; the README and ADR 0009
  never claim otherwise.
- **Not a horizontally-scaled deployment.** k3d runs two Booking replicas to prove the Redis rate
  limit is shared and that probes distinguish liveness from readiness, but the database and the
  broker are single instances with no failover story.
- **Not measured beyond this machine.** The k6 numbers describe one i5-10400F host; there is no soak
  test, no multi-host run and no capacity claim ([`docs/performance`](docs/performance/README.md)).
- **Not a production payment integration.** The provider is a deterministic HTTP double whose
  outcome depends on the amount, so tests and demos need no shared switch.
- **Out of scope by design:** Kafka, Event Sourcing, Keycloak, a service mesh and a cloud deployment.

## Roadmap

| Phase | Scope                                    | Status      |
| ----- | ---------------------------------------- | ----------- |
| 0     | Bootstrap: monorepo, Compose, conventions | done        |
| 1     | Catalog: REST, JPA, Flyway, OpenAPI       | done        |
| 2     | Booking: inventory, reservations, expiry  | done        |
| 3     | Events: RabbitMQ, Outbox/Inbox, Notification | done      |
| 4     | Payment: saga, simulator, resilience       | done        |
| 5     | Frontend: React SPA, Redis waiting room     | done        |
| 6     | Deployment: Compose and k3d                | done        |
| 7     | Observability: Prometheus, Grafana, OTEL   | done        |
| 8     | Portfolio: k6, CI, ADRs, demo              | done        |

## Documentation

| Document | What it covers |
| --- | --- |
| [`docs/guides/run.md`](docs/guides/run.md) | Containers, observability, k3d, seeding, ports and database repair |
| [`docs/guides/api.md`](docs/guides/api.md) | REST contracts, reservation lifecycle and payment simulator |
| [`docs/guides/repository.md`](docs/guides/repository.md) | Module layout, frontend routes, commands and conventions |
| [`docs/adr/README.md`](docs/adr/README.md) | Every architecture decision record, indexed |
| [`docs/performance/README.md`](docs/performance/README.md) | k6 scenarios, runner and measured results |
| [`EVENTFLOW_HANDOFF.md`](EVENTFLOW_HANDOFF.md) | Project index and non-negotiable invariants |
| `docs/01-arquitectura.md` … `docs/07-opencode.md` | Product specification (Spanish) |
| `odd/tasks/` | One document per phase: specs, tasks, evidence and decisions |

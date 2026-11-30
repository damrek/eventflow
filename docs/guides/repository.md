# Repository layout, commands and conventions

Where everything lives, how to run the test suites, and the coding rules the services follow.

[Project README](../../README.md) · [Running EventFlow](run.md) · [API reference](api.md)

## Layout

```
services/catalog/     Catalog service (venues, events, ticket types, publication)
  src/main/java/com/eventflow/catalog/
    event/            Event aggregate: Event, TicketType, repository, service, controller, dto/
    venue/            Venue aggregate: Venue, repository, service, controller, dto/
    shared/           Cross-slice primitives: exceptions, RFC 9457 handler, page envelope,
                      messaging (envelope, outbox and relay)
    config/           Clock, OpenAPI and the RabbitMQ exchange
services/booking/     Booking service (inventory, reservations, expiration, payment saga)
  src/main/java/com/eventflow/booking/
    inventory/        EventInventory, conditional hold/release/confirm, provisioning, availability
    reservation/      Reservation aggregate, idempotent creation, checkout, cancel, expiry worker,
                      payment-result consumer and refund compensation
    shared/           Cross-slice primitives: exceptions, RFC 9457 handler, CurrentUserProvider,
                      messaging (envelope, outbox, relay, inbox, retry topology, recoverer)
    config/           Clock, OpenAPI, BookingProperties and the listener container factories
services/payment/     Payment service (simulated provider authorization, circuit breaker, refund)
  src/main/java/com/eventflow/payment/
    payment/          Payment aggregate, attempts, consumer, outbox, topology
    provider/         PaymentGateway and its HTTP implementation behind the circuit breaker
    shared/           Cross-slice primitives and messaging (envelope, outbox, relay, inbox)
    config/           Clock, PaymentProperties, RestClient + circuit breaker, listener recoverer
services/payment-simulator/ Deterministic HTTP provider double (no database, no events)
services/notification/ Notification service (user mailbox)
  src/main/java/com/eventflow/notification/
    notification/     Notification entity, booking-events consumer, REST mailbox
    shared/           Cross-slice primitives and messaging (envelope, inbox, retry topology)
    config/           Clock, OpenAPI and the listener recoverer
frontend/             React SPA (Vite, TypeScript, Tailwind)
  src/api/            Typed clients for the three services and the problem+json parser
  src/features/       catalog, waiting-room, reservation, notifications, identity
  src/components/     Layout and shared presentational pieces
  src/hooks/          Countdown and other client hooks
  src/routes/         Route table
docs/                 Product specification, roadmap, ADRs, performance notes and guides
docs/assets/          Screenshots taken from the running stack
docs/performance/     k6 scenarios, the runner's results and what they do not prove
odd/tasks/            Feature/task tracking documents
docker/service.Dockerfile  Multi-stage image for any service (`--build-arg SERVICE=`)
docker/postgres/init/ One database per service on a fresh volume
deploy/k8s/           kustomize project applied by scripts/k3d-up.sh
scripts/              dev-up/dev-down (host), stack-up/verify/down, demo, load-test, observability-*,
                      k3d-*, and the invariant suites (deployment, observability, CI)
deploy/observability/ Prometheus, Grafana (dashboards as code), collector and Tempo configuration
.github/workflows/    CI: frontend gates, the full Gradle suite and the six images
compose.yaml          Infrastructure (profile: core) and the images (profile: app)
```

## Frontend SPA

`frontend/` is a React 19 + TypeScript SPA built with Vite and styled with Tailwind CSS 4.

| Route | Screen |
| ----- | ------ |
| `/` | Published events with loading, empty and error states |
| `/events/:id` | Event detail, live availability and the ticket form (React Hook Form + Zod) |
| `/events/:id/waiting-room` | Position, waiting count and admission polling every 2 s |
| `/events/:id/reserve` | Hold summary, countdown, checkout and live payment status |
| `/reservations` | Locally remembered reservations with live status and the notification mailbox |
| `/reservations/:id` | One reservation and its payment status |

The demo user id lives in `localStorage` and is sent as `X-User-Id`; it is not authentication. No
confirmation is simulated: every status comes from Booking and the mailbox from Notification.

The SPA talks to its own origin: Vite proxies `/api/catalog` → `:8081`, `/api/booking` → `:8082`
and `/api/notification` → `:8083` in both `dev` and `preview`, so no CORS configuration is needed
(ADR 0012). `npm run build` produces the static bundle in `frontend/dist`.

Commands: `npm ci`, `npm run dev`, `npm test`, `npm run build`, `npm run preview`. Versions are
pinned in `frontend/package.json` and `frontend/package-lock.json` (ADR 0012).

## Commands

```bash
./gradlew build                  # compiles, runs unit + integration tests of every service
./gradlew :catalog:test          # one service
./gradlew :booking:test
./gradlew :notification:test
./gradlew :payment:test
./gradlew :payment-simulator:test

cd frontend && npm ci
cd frontend && npm run format:check   # Prettier
cd frontend && npm run lint           # ESLint (typescript-eslint + react-hooks)
cd frontend && npm test               # Vitest + Testing Library
cd frontend && npm run build          # tsc -b + Vite production build

./scripts/ci-invariants-test.sh       # the CI contract, statically (44 checks + actionlint)
./scripts/docs-proof-table-test.sh    # every test in the README proof table lives where it says
./scripts/demo.sh                     # the documented flow, asserted, against a running stack
./scripts/load-test.sh read-path      # k6, see docs/performance
```

`./gradlew build`, the four frontend commands and the image builds are what CI runs on every pull
request (`.github/workflows/ci.yml`); load tests are deliberately not part of it.

Integration tests start real PostgreSQL, RabbitMQ and Redis containers through Testcontainers, and
the Payment tests talk to a real HTTP provider double. No H2, no in-memory database, no mocked
broker and no mocked Redis are used anywhere (see `docs/adr/0003-test-strategy.md`). The messaging
tests prove the Phase 3 gate (a stopped broker leaves the event in the outbox; duplicates produce a
single effect), the Phase 4 gate (approved, rejected, timeout, duplicated event and late payment)
and the Phase 5 gate (join, position, batch admission, token expiry, two-replica rate limit and a
Redis restart that loses the queue without overselling).

## Conventions

- **Constructor injection, no field injection.** Dependencies are `final` fields, generated
  by Lombok's `@RequiredArgsConstructor`. A single constructor needs no `@Autowired`: Spring
  injects it implicitly. This keeps components testable without a Spring context, makes a
  missing bean fail at startup instead of at first use, and prevents mutable dependencies.
- **One package per aggregate** with its entity, repository, service, controller and DTOs
  (ADR 0005). `shared/` holds primitives only.
- **Lombok policy:** getters, JPA constructors, injection constructors and loggers only; no
  `@Data`/`@Setter`/`@Builder` on entities and no Lombok on records (ADR 0004).
- **Errors:** every failure returns `application/problem+json` with a stable `code` and the
  request `traceId`.

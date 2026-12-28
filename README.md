# Veyra

**Planned project · Headless commerce for consumer electronics**

![Champagne headphones in a deep teal presentation box](https://cdn.sanity.io/images/p8xc6qyp/production/2e5994d234a26bea22c59982a297283f36096494-1672x941.webp)

A shopper asks for wireless headphones under $250 with a replaceable battery. Veyra should explain which products qualify, show the source specifications and let the shopper reserve a pair. If two customers check out at the same time, only one can buy the last pair.

This repository contains the project plan. There is no runnable application yet. [Portfolio entry](https://heydilshan.me/projects/veyra)

## First milestone

Build one complete purchase path with a small synthetic headphone catalog, one warehouse, one currency and Stripe test mode. Start with the stock constraint before adding search or AI.

1. Define a product, variant and warehouse inventory table. Seed one SKU with one unit in stock.
2. Add a Spring Boot integration test using Testcontainers. Race two reservation requests against the same PostgreSQL row. Expect one reservation and one sold-out response.
3. Create an order with a server-calculated price snapshot in integer minor units. Record the stock hold and an outbox event in the same transaction.
4. Use the order ID as the payment idempotency key. Confirm payment from a verified provider webhook. Make duplicate event IDs harmless.
5. Connect a Next.js product page, guest checkout and order status view. Add a Playwright test covering checkout, payment and receipt.

## Proposed design

Keep catalog, pricing, inventory, orders, payments and returns as modules of a single Java 21 / Spring Boot application. This keeps stock changes and order writes inside one database transaction. The storefront and operations console consume the same API with different permissions.

```mermaid
flowchart TD
  Store[Next.js storefront] --> API[Spring Boot commerce API]
  Ops[Operations console] --> API
  API --> DB[(PostgreSQL + outbox)]
  API --> Pay[Stripe test mode]
  Pay -->|Signed webhook| API
  DB --> Worker[Outbox worker]
  Worker --> Search[OpenSearch]
  Worker --> Notify[Notifications]
  Store --> Discovery[FastAPI discovery]
  Discovery --> Search
  Discovery -->|Check price and availability| API
```

PostgreSQL owns prices, orders and stock. Search results can lag behind the catalog. Checkout always checks current availability. Introduce Redis for measured read bottlenecks and Kafka when independent consumers need event replay.

## Failure cases to demonstrate

| Scenario | Expected behavior |
| --- | --- |
| Two customers request the final unit | A conditional stock update succeeds once. The other request receives a conflict. |
| A browser retries after a timeout | The same idempotency key and payload return the original order. A changed payload is rejected. |
| A payment succeeds after a hold expires | Attempt a fresh reservation. If it fails, initiate a refund and flag the order for review. |
| The payment provider sends the same event twice | One event is recorded and one fulfillment request is created. |
| Search is unavailable | Category browsing and checkout continue through the catalog API. |
| A product specification is missing | The assistant marks it unknown and links to the product record. |

## Roadmap

- [ ] **Core commerce** — Product variants, cart, expiring stock holds, guest checkout, payments and order history.
- [ ] **Operations** — Multi-warehouse allocation, promotion rules, cancellations, returns, role-based access and an audit trail.
- [ ] **Discovery** — Compare keyword search with hybrid retrieval against a labeled query set. Combine hard price filters with semantic ranking. Ground comparison answers in catalog attributes. Explore visual search and review summaries after measuring relevance.
- [ ] **Production engineering** — Docker, GitHub Actions, AWS infrastructure with Terraform, OpenTelemetry traces, Prometheus metrics and Grafana dashboards. Run a k6 flash-sale test and reconcile orders against remaining stock.

## Evidence to publish

Include the schema, API contract, architecture decisions, checkout traces and reproducible test commands. Report the dataset, hardware, concurrency, latency percentiles, error rate and oversold units alongside any benchmark results.

## Start work

```sh
git clone https://github.com/dilshandevxx/veyra.git
cd veyra
git switch -c feature/inventory-reservations
```

The first implementation commit should introduce the commerce module, its initial migration and the concurrent reservation test. Use synthetic customers and test payment credentials only.

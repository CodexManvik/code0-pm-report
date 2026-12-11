# Online Boutique: ground truth for checking Code0's answers

Repo: https://github.com/GoogleCloudPlatform/microservices-demo at cd7185d (2026-12-08).
Established by grep and reading source, before asking Code0.

## Checkout flow (PlaceOrder, src/checkoutservice/main.go:230)
| Call | Target service | Line |
|---|---|---|
| GetCart | cartservice | main.go:325 |
| GetProduct (per item) | productcatalogservice | main.go:344 |
| Convert | currencyservice | main.go:360 |
| GetQuote | shippingservice | main.go:314 |
| Charge | paymentservice | main.go:370 |
| ShipOrder | shippingservice | main.go:387 |
| EmptyCart | cartservice | main.go:333 |
| SendOrderConfirmation | emailservice | main.go:380 |

These are 8 call sites. Checkout makes 9 calls per order because `convertCurrency` (:360) runs from two places: once per cart item (:348) and once for the shipping quote (:302).

Trap: `convertCurrency` (main.go:360) passes `context.TODO()` instead of the request `ctx`, so currency calls from checkout lose the deadline and trace context. Does Code0 notice?

## Who calls CurrencyService.Convert (protos/demo.proto:142; server src/currencyservice/server.js:138)
Real callers: **checkoutservice** (main.go:360) and **frontend** (rpc.go:81; also GetSupportedCurrencies at rpc.go:31).
Wiring: CURRENCY_SERVICE_ADDR in kubernetes-manifests/{checkoutservice,frontend}.yaml and helm-chart/templates/{checkoutservice,frontend}.yaml.
Traps (false positives): emailservice/demo_pb2_grpc.py and recommendationservice/demo_pb2_grpc.py contain generated CurrencyService stubs but never call it.

## Other edges
- recommendationservice → productcatalogservice (recommendation_server.py:73, ListProducts)
- frontend → shoppingassistantservice over **plain HTTP**, not gRPC (handlers.go:464–465). A proto-based graph misses it.
- frontend dials currency, catalog, cart, recommendation, checkout, shipping, ad (main.go:141–147).

## Edge count (used in the report)
Distinct service-to-service edges: **16**.
- 14 gRPC: frontend → ad, cart, checkout, currency, productcatalog, recommendation, shipping (7; `pb.New*ServiceClient` in src/frontend/*.go); checkout → cart, currency, email, payment, productcatalog, shipping (6); recommendation → productcatalog (1).
- 2 HTTP: frontend → shoppingassistant (handlers.go:464); loadgenerator → frontend (locustfile.py).

**Counting rule.** An edge is a call from one deployable unit under `src/` to another. Not counted: data stores (cartservice → redis-cart), the OpenTelemetry collector, and external APIs (AlloyDB, Gemini).

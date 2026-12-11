# Pass the request context to CurrencyService.Convert in checkoutservice

## Context

`convertCurrency` in `src/checkoutservice/main.go:359` receives `ctx` but makes the gRPC call with `context.TODO()` (`main.go:360`). As a result, the currency conversions made during `PlaceOrder` don't inherit the incoming request's deadline or cancellation. If the frontend's request is cancelled or times out, checkout keeps converting prices anyway.

They probably also miss the request's distributed trace. The OpenTelemetry gRPC client instrumentation takes the parent span from the context it is given, so with `context.TODO()` the Convert calls appear as separate root spans instead of under `PlaceOrder`. I'm inferring this from how the OTel gRPC client normally behaves; it hasn't been checked against a running trace.

This affects 2N + 1 calls per order (N = distinct cart items):
- one per item, from `prepOrderItems` (`main.go:348`)
- one for the shipping cost, from `prepareOrderItemsAndShippingQuoteFromCart` (`main.go:302`)

Every other downstream call in this file already passes `ctx`, for example `GetCart` at `main.go:325` and `Charge` at `main.go:370`.

## Approach

This is a one-token change in one file: in `src/checkoutservice/main.go:360`, replace `context.TODO()` with `ctx`. Nothing else changes:
- The function signature stays the same, since `ctx` is already a parameter.
- Both callers already pass the request's `ctx` through.
- The `context` import is still used by the rest of the file.

Out of scope:
- frontend's equivalent call already uses `ctx` (`src/frontend/rpc.go:82`).
- I'm not adding a unit test. checkoutservice has no test harness for its gRPC calls (its only tests are in `money/`), and CI doesn't run tests for it (`.github/workflows/ci-pr.yaml:54`). Building a fake currency server for a one-token change is more work than the change itself. I can add one if you want it.

## Risks

There is one intended behaviour change. A conversion that used to run to completion after the caller gave up will now fail with `context.Canceled` or `DeadlineExceeded`, and `PlaceOrder` returns that as an error. This is the correct behaviour, and it matches every other call in the order flow.

To undo: revert the single line.

## Verification

Run from the repo root:
- `go -C src/checkoutservice build ./...` should compile cleanly.
- `go -C src/checkoutservice vet ./...` should report nothing.
- `go -C src/checkoutservice test ./...` should pass. Only the `money` package has tests; the main package reports "no test files".

Optional manual check with tracing enabled: place an order. The `hipstershop.CurrencyService/Convert` spans should now appear as children of the checkout `PlaceOrder` span, rather than as separate traces.

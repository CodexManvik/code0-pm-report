# Code0 Chat answers, checked against the code

Repo: microservices-demo @ cd7185d. Model: Claude Sonnet 5.5, effort medium, Agent: Code-Zero.

## P1. Orientation (34 s, 3.7k tokens, 10 tool calls)
**Citations checked: 33 of 33 point at the line that supports the claim.** These include README rows 18–37, frontend/main.go:150–163, :171, :229, :132–147, :178, cartservice Startup.cs:29, checkout main.go:230/325/333/344/370/380/387/214/111–116, recommendation_server.py:131–133, shoppingassistantservice.py:22/25/52/63–66/72, handlers.go:464, and demo.proto:23/224/243.

**What it got right that the Graph tab missed.** It found the real service-to-service calls, including the one HTTP edge between application services (frontend → shoppingassistant, handlers.go:464). It also noticed that the README's service table leaves out shoppingassistantservice. Chat knows the edges; Graph and Functions don't show them (findings 11, 12).

**Omissions.** The checkout bullet ("calls these services in turn") lists cart, catalog, payment, email and shipping. It **leaves out currency (main.go:360) and the shipping quote (GetQuote, :314)**, though currency does appear in the closing call-graph summary. So the list is precise but incomplete. That matters for change impact: if currency changes, this list wouldn't flag checkout.

Screenshots: P1_answer_top.jpg, P1_answer_bottom.jpg

## P2. Trace placing an order (38 s, 4.8k tokens, 8 tool calls)
**Citations checked: 38 of 38 correct.** These include frontend/main.go:157, handlers.go:320/324/354/362/378/386/392, rpc.go:32/100/107; checkout main.go:230/233/238/243/252/258/263/265/273/274/288/298/302/315/348/360; currency server.js:128/138; payment server.js:41; shipping main.go:142; CartService.cs:45; recommendation_server.py:70/71/73; product_catalog.go:41/47.

**Order and completeness.** All 9 checkout calls are there (8 call sites; currency Convert at :360 runs from both :348 and :302), in execution order, including the two currency conversions and GetQuote that P1 left out. Its call count (2N + 7 gRPC calls for N items) matches the code: 1 + 2N + 1 + 1 in preparation, plus 4 at commit.

**Self-correction.** It opened with "Correction to my last answer: I listed checkout's calls in the order they appear in the file, not the order they run." That's right; P1's list was in file order.

**Risks it found without being asked (all verified):**
- No rollback: the card is charged (:252) before ShipOrder (:258). If shipping fails, the error returns but the charge stands.
- Failures are swallowed: `_ = cs.emptyUserCart` (:263); a failed email is only logged (:274); the frontend ignores recommendation errors (`recommendations, _ :=`, handlers.go:378).
- `convertCurrency` uses `context.TODO()` (:360), which loses the deadline, cancellation and trace context. This was the trap planned for P4, and it found it unprompted.

**Verdict.** The Chat agent's comprehension is excellent and precise, and that's the product's strongest moment. The contrast with Functions and Graph (findings 11, 12), which can't show any of these edges, is the key insight: **the understanding exists inside the agent's answers but isn't kept in the product's structural views.** Every user has to pay for it again in tokens, on every question.

## P3. Change impact: a required field on CurrencyConversionRequest (44 s, 5.0k tokens, 12 tool calls)
**Every checked claim is correct (28 citations, counted from the list below).**
- **It challenged the premise.** demo.proto:15 is proto3, which has no `required`. It explained that the field would break at runtime, not at compile time, once the server enforces it.
- **Real callers:** frontend rpc.go:81–84 and checkout main.go:360–362 (used at :348 and :302). The server is currencyservice server.js:138 (reads at :144 and :154). "No other service calls Convert" is true.
- **Trap avoided:** it listed email/recommendation `demo_pb2_grpc.py:475` as generated code, not as callers.
- **Generated code:** demo.pb.go:1117 and demo_grpc.pb.go:643 in frontend, checkout, productcatalog and shipping (all verified). The Node and Java copies are at proto/demo.proto:166 (currency, payment, ad), plus server.js:80/:92 and build.gradle:2/:52.
- **Non-obvious and verified:** the three copied protos differ from protos/demo.proto only in the `go_package` lines 19–20 (diff confirmed). There are exactly 9 `genproto.sh` scripts. `.github/` never runs protoc or checks genproto, so stale generated code fails only at runtime.
- A rollout order (callers first, enforcement last) that keeps it safe.

**Relevance to the PRD.** This is the blast-radius answer done by hand: 44 s and 5k tokens for a single change, recomputed from scratch every time, and visible to no one but the person who asked. Neither the Graph tab nor the approval card shows it.

## P4 and P5
Answered unprompted inside P2 (context.TODO at main.go:360) and P1 (the plain-HTTP frontend → shoppingassistant call at handlers.go:464), so they weren't asked separately.

## Scorecard
| | Citations checked | Correct |
|---|---|---|
| P1 | 33 | 33 |
| P2 | 38 | 38 |
| P3 | 28 | 28 |
| **Chat total** | **99** | **99 (100%)**; one omission in P1, which the agent itself corrected in P2 |
| Functions trace (checkout) | 6 downstream services | 0 shown |
| Graph | 16 service edges (14 gRPC + 2 HTTP) | 0 shown |

## P6. Plan gate: fix context.TODO (plan only, not approved)
Plan file: P6_plan_file.md (copied from ~/.code0/plans/checkout-convertcurrency-context.md).

**What works well (all verified):**
- Scope is exactly one token at main.go:360. It correctly says both callers (:302, :348) already pass ctx and that frontend rpc.go:82 is fine.
- **Error:** it states the impact as "2N + 1 calls per order", but its own list gives N + 1 (N per item at :348, one for shipping at :302). This is the only factual error I found in any Code0 output. It also names the one intended behaviour change (cancellations now propagate). It gives an undo path.
- It's honest about verification limits: only `money/` has tests (confirmed, money_test.go). CI's Go test loop covers shippingservice, productcatalogservice and frontend/validator, not checkout (ci-pr.yaml:54, confirmed). It marks the OTel trace claim as inferred, not checked.
- **Its commands pin their directory: `go -C src/checkoutservice build ./...`.** That avoids the wrong-folder failure from findings 05 and 06, but only because this agent chose to write it that way. The approval itself still doesn't bind a directory, so the safety depends on the prompt, not the product.

**Gaps:**
- The impact analysis is prose in chat and in the plan file. The approval surface has no structured "affects: checkoutservice → currencyservice; callers: …" block, and nothing ties it to the Graph (which has no service edges, finding 12). A reviewer can't check it at a glance or compare plans.
- Tasks panel (finding 13): see the findings log.

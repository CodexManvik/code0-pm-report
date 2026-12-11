# 5. Code0 usage reflection

Five ways I used Code0 to understand an unfamiliar repo (Online Boutique) and decide on a change. For each one: what I was trying to do, what Code0 helped with, and what I checked myself.

**How I verified.** Before asking anything, I mapped the checkout flow and every caller of `CurrencyService.Convert` by reading the source ([ground truth](../exploration/ground_truth.md)). I then checked every file:line Code0 cited against the code at commit `cd7185d`. The full log is in [verification.md](../exploration/verification.md), with screenshots for each step.

| # | Activity | Code0 surface | Result |
|---|---|---|---|
| 1 | Orient myself in an 11-service, 5-language repo | Chat | 33 of 33 citations correct; one omission |
| 2 | Trace "place order" end to end | Chat, then Functions | Chat: 38 of 38 correct, plus 3 real bugs found. Functions: 0 of 6 services |
| 3 | Assess the impact of a proto change | Chat | All claims correct; it challenged my premise |
| 4 | See the system's structure | Graph | "No service-to-service edges found" (16 exist) |
| 5 | Plan a fix without letting anything run | Plan gate (Planned mode) | Exact one-line scope; honest about what its tests can't prove |

---

### 1. Orientation: "I've never seen this repo"

- **Goal:** a map of the system in the first ten minutes: services, languages, and how they talk.
- **What Code0 did:** in 34 s it listed all 11 services and their languages, explained the shared `protos/demo.proto` contract, the `*_SERVICE_ADDR` discovery and the call graph. It also found the only HTTP edge between application services (frontend → shoppingassistant over HTTP, `handlers.go:464`) and noted that the README's own service table leaves that service out.
- **What I verified:** all **33 citations** point at lines that support the claims. One gap: its list of checkout's calls left out currency (`main.go:360`) and the shipping quote (`main.go:314`). Currency did appear in its closing summary.
- **Takeaway:** good enough to replace an hour of reading. But "complete" needs checking, even when every citation is right.

### 2. Tracing "place order" end to end

- **Goal:** the exact chain from the browser's form post to every downstream call, in execution order.
- **What Code0 did:** in Chat, it gave a table of all 9 checkout calls in the order they run, with caller and receiver file:line, and an exact call count (2N + 7 gRPC calls for N items). It opened by **correcting its previous answer**, which had used file order. Without being asked, it flagged three real problems: no rollback if shipping fails after the card is charged; errors swallowed (`_ = cs.emptyUserCart`, `handlers.go:378`); and `context.TODO()` in `convertCurrency`, which drops deadlines and the trace.
- **What I verified:** **38 of 38** citations, the call order against `PlaceOrder` (`main.go:230–279`), and the call count. Separately, the **Functions** tab for the same feature drew `main.go → money.go → demo.pb.go`, showing **none** of the 6 services, and clicking it spent about 1.8k tokens without asking.
- **Takeaway:** this was the most useful moment in the product. It also exposed the main gap: the agent's understanding isn't reflected in the structural views.

### 3. Change impact: "add a required field to CurrencyConversionRequest"

- **Goal:** every service and file that would break or need regenerating, with real callers separated from generated code.
- **What Code0 did:** it first pointed out that proto3 (`demo.proto:15`) has no `required`, so the break would happen at runtime, not at compile time. It named exactly the two real callers (frontend `rpc.go:81`, checkout `main.go:360`) and the server (`server.js:138`). It listed generated and copied files per language, noticed three hand-copied `.proto` files, and found that CI never checks generated code is current. It proposed a safe rollout order.
- **What I verified:** every citation; that email and recommendation contain only generated stubs (the trap I expected it to fall into, and it didn't); a `diff` of the three copies (they differ only in the `go_package` lines, as it said); that there are 9 `genproto.sh` scripts; and that `.github/` never runs protoc.
- **Takeaway:** this is the blast-radius answer done by hand: 44 s and 5k tokens, invisible to anyone else, and recomputed every time. It became the baseline for the PRD.

### 4. Seeing the structure

- **Goal:** a visual map of service dependencies to orient a newcomer.
- **What Code0 did:** Graph indexed the clone in about 1 s, with no fork needed, and showed 29 nodes. Its status line says "no service-to-service edges found, so repositories appear as separate clusters". The only Online Boutique edges were each service to its own `genproto` folder. "Verify inferred edges" showed nothing visible after about 10 s.
- **What I verified:** 16 real edges: 14 gRPC (frontend 7, checkout 6, recommendation 1, from the client constructors) and 2 HTTP. The status line suggests Graph treats a repository as one service, so a monorepo collapses into one cluster.
- **Takeaway:** the structural view doesn't yet show what the product's pitch promises. This measured gap (0 of 16) anchors Proposal B and the PRD's first success metric.

### 5. Planning a fix behind the gate

- **Goal:** fix the `context.TODO()` bug, but see exactly what would happen first and approve nothing yet.
- **What Code0 did:** the plan (`~/.code0/plans/checkout-convertcurrency-context.md`) scoped the change to one token at `main.go:360`. It explained why neither caller (`:302`, `:348`) needs changes and named the one behaviour change. It admitted that its checks prove only that the code compiles: checkout has tests only in `money/`, and CI doesn't test it. Its commands name their directory (`go -C src/checkoutservice`).
- **What I verified:** the callers; that `money/money_test.go` is the only test file; and that CI's Go test loop (`ci-pr.yaml:54`) covers shippingservice, productcatalogservice and frontend/validator, not checkout. I also caught one error: it puts the impact at "2N + 1 calls per order", but its own bullets give N + 1.
- **Takeaway:** the plan gate is the best part of Code0. But naming the directory came from the agent's own care; the approval doesn't enforce it (findings 05 and 06 show what happens when it doesn't). And the approval card has no impact section; I only knew the impact because I had asked in example 3. Both gaps feed Proposals B and C.

---

## Beyond exploration: building with Code0

For the SDE assignment I used Code0 as the main implementation agent across seven planned phases of a MERN app ([CodexManvik/frigga_sde](https://github.com/CodexManvik/frigga_sde); its README covers those activities separately). That build produced findings 05–09: commands with no working directory, off-by-one task commits, an unpinned major-version upgrade that broke the UI while the build passed, and a dev server left running. Those directly shaped Proposal C.

## What I'd tell the Code0 team in one paragraph

The agent is already better at explaining a codebase than the product is at showing one. Users get the right answer, at about 5k tokens a time, and then it's lost. The highest-leverage move is to **keep what the agent works out**: draw service edges from code, let people pin what the agent verified, and put that impact on the approval card where decisions are made. Fix first run so people get far enough to see it.

*Tools: research and drafting were assisted by Claude Code. All product observations, and every file:line check, were made directly in Code0 and against the repository, and are evidenced in the linked logs and screenshots.*

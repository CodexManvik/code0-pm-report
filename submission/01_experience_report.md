# 1. Product experience report

**Product:** Code0 (CodeZero) VS Code extension 2.3.0+48 (ba85fc0), organisation tier "free"
**Setup:** VS Code 1.149, Windows 11, Claude Code 2.1.332, Claude Sonnet 5.5 at medium effort
**Dates:** 10–11 December 2026
**Exploration repo:** [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) (Online Boutique) at `cd7185d`
**Build repo (second context):** [CodexManvik/frigga_sde](https://github.com/CodexManvik/frigga_sde), a MERN app built with Code0 over seven planned phases

## Why this repo

Code0's pitch is *understanding* a codebase, including how a request moves across services and repos. So I picked a repo where that is the hard part. Online Boutique has 11 application services written in Go, C#, Node.js, Python and Java, plus a load generator. They talk over gRPC, with one plain-HTTP edge between application services, and the contracts live in a single `protos/demo.proto`. It's well known, but I had never read it. That made it a fair test of "I've never seen this repo; help me understand it".

**Method.** Before asking Code0 anything, I mapped the checkout flow and every caller of `CurrencyService.Convert` myself, by grep and by reading the source ([ground truth](../exploration/ground_truth.md)). I checked every file:line Code0 cited against the code, 99 citations in all. Each finding below links to a screenshot or a log line.

## Summary

| Area | Verdict | Evidence |
|---|---|---|
| Chat comprehension | **Excellent.** 99 of 99 checked citations correct. It found unprompted bugs and corrected itself | P1–P3 |
| Plan gate | **Strong.** Exact scope, honest about what its tests can't prove, an undo path | P6 |
| Indexing | **Fast.** 277 files and 2,074 symbols in about 1 s, with no fork needed | CodeZero log |
| Functions (feature traces) | **Misses the edges that matter.** The checkout trace shows 0 of the 6 services checkout calls | Finding 11 |
| Graph | **"No service-to-service edges found"** in a monorepo with 16 (14 gRPC + 2 HTTP) | Finding 12 |
| Onboarding and setup | **Four first-run dead ends**, plus one environment failure with a misleading diagnosis | Findings 01–04, 10 |
| Execution hygiene (build) | Commands with no working directory, off-by-one commits, stray processes | Findings 05–09 |

**The one-line takeaway.** Code0's agent understands this system very well, but that understanding exists only in chat answers. The structural views (Graph, Functions) show none of the service edges the agent explained. So every question rebuilds the same knowledge from scratch: 34–44 seconds and 3.7k–5k tokens each, on the user's own subscription, and nobody else on the team can see the result. Closing that gap is the opportunity this report builds toward.

---

## Part A: First run and setup (findings 01–04, 10)

The path from install to the first useful answer had four separate failures (01–04). A fifth (10) came on day 2, when VS Code was started from Git Bash. Each one is the kind that loses an evaluator for good.

| # | What happened | Why it hurts |
|---|---|---|
| 01 | Signing up for a Frigga account landed on **Vörr's** AWS onboarding, which asks for an IAM access key and secret. The "inside your instances" (SSM) option is ticked by default | A developer who came for a coding tool is asked for cloud credentials before they've seen it |
| 02 | Extension sign-in silently never completed. The log shows `auth: checking` → `auth: signedOut` in a loop, and the UI showed no pending state | Nothing tells the user what to do next. *Root cause unconfirmed*; likely a blocked `vscode://` handler |
| 03 | The first chat message returned "Not logged in · Please run /login", and `/login` returned "isn't available in this environment". The fix was `claude auth login` in a terminal | Every new user without a signed-in CLI hits this, at their first prompt |
| 04 | Repo requirements arrived one at a time: "not a git repository", then "has no remote" | Two round trips where one checklist would do |
| 10 | With VS Code started from Git Bash, chat was disabled by a banner: *"Claude Code too old… update it."* The log says the real cause: `native binary not found at /c/Users/…/.local/bin/claude`, an MSYS path without `.exe` | **The banner prescribes the wrong fix.** Claude Code wasn't old; relaunching VS Code normally fixed it. The picker's own "Locate a CLI…" would have fixed it too, but the banner never mentions it |

Finding 10 is the most instructive. The correct diagnosis was already in Code0's own log, and the UI showed a different, guessed one. Git Bash is a common default shell for Windows developers.

## Part B: Exploring Online Boutique

### What worked well

**1. Chat answers were accurate and deep.** Across three questions I checked 99 file:line citations, and every one pointed at a line that supports its claim.
- *Orientation (P1):* it listed all 11 services and their languages, and found the one HTTP edge between application services (frontend → shoppingassistant, `handlers.go:464`). It also noticed that the README's own service table leaves out shoppingassistantservice.
- *Order trace (P2):* it gave all 9 of checkout's downstream calls in execution order (8 call sites; `convertCurrency` runs from two places), with an exact call count (2N + 7 gRPC calls for N items). It started by **correcting its previous answer**, which had listed calls in file order. Unprompted, it flagged three real problems: the card is charged before shipping with no rollback, errors are swallowed (`_ = cs.emptyUserCart`), and `convertCurrency` uses `context.TODO()` and so drops deadlines and trace context. That last one was a trap I had planted for a later question.
- *Change impact (P3):* asked to add a *required* field to `CurrencyConversionRequest`, it first **challenged the premise**: proto3 (`demo.proto:15`) has no `required`. Then it separated the two real callers from generated stubs that only mention the type. That's exactly the false positive I expected a text search to fall into. It noticed that three hand-copied `.proto` files differ from the original only in the `go_package` lines (I diffed them), that there are exactly nine `genproto.sh` scripts, and that CI never checks generated code is up to date.

**2. The plan gate is the most distinctive thing in the product.** Asked to fix the `context.TODO()` bug "plan only", Code0 wrote a plan that:
- scoped the change to one token;
- explained why no caller needed to change;
- named the one intended behaviour change;
- said plainly that the tests can't prove it. Only `money/` has tests, and CI doesn't test checkoutservice (`ci-pr.yaml:54`, verified).

Nothing ran before approval.

One slip: the plan says the change affects "2N + 1 calls per order", but its own two bullets add up to N + 1 (N item prices at `main.go:348`, one shipping quote at `:302`). I missed it on first read too. A reviewer checks impact by counting by hand, which is the gap Proposal B closes.

**3. Indexing was fast and needed no setup.** A plain public clone, with no fork, was indexed (277 files, 2,074 symbols, about 1 s) and uploaded to the team graph.

**4. Provider choice is real.** The picker offers Claude, Codex, Copilot, Cursor and OpenRouter, plus "Locate a CLI…". The marketplace listing is right about this; the GitHub README ("Claude Code only") is out of date.

### Where it broke down

**Finding 11: Functions traces imports, not calls.**
- Functions listed "11 features · ASP.NET", but only cartservice is C#.
- The "features" were folders (`.`, `src`, `src/cartservice`, …).
- Selecting `src/checkoutservice` **started an agent run on my Claude subscription without asking** (about 1.8k tokens). It renamed the feature "Order Checkout Orchestration: places orders by coordinating…".
- The trace drawn was `main.go → money.go → demo.pb.go`. **None of the six services checkout coordinates appear.** The trace stops at the generated stub, so it answers "which files" when the developer is asking "which services".

**Finding 12: Graph treats a repository as one service.**
- The Graph's own status line says "*no service-to-service edges found, so repositories appear as separate clusters*". Graph appears to model each repository as one service.
- Online Boutique is a monorepo with 11 deployable services, so the whole system collapses into one cluster. The only edges drawn were each service folder to its own `genproto` folder.
- The real system has **16 service-to-service edges: 14 gRPC** (frontend → 7 services, checkout → 6, recommendation → catalog) **and 2 HTTP** (frontend → shoppingassistant, loadgenerator → frontend). All are explicit in client constructors (`pb.NewCurrencyServiceClient`), the shared proto, and the `*_SERVICE_ADDR` wiring in `kubernetes-manifests/`. **None is drawn.**
- "Verify inferred edges" showed nothing visible after about 10 s. I didn't confirm whether it runs in the background.
- Monorepos are common precisely where these questions matter most. My MERN app shows the same gap: the React client's `fetch('/api/…')` calls to the Express server aren't drawn either.

**Finding 13: Tasks don't work as a shared log.**
- The task for my one-line fix was titled after the *chat session* ("Overview of Online Boutique microservices architecture").
- It sat above five identical "Phase 1 server skeleton from spec" rows from a different repo, with no repo label on any row.
- The transcript showed tool instructions meant for the agent ("After approval do not call code0_tasks_create…").

## Part C: Building with it (findings 05–09, from the SDE assignment)

I used Code0 as the main implementation agent for a seven-phase MERN build. The plan gate kept each phase's scope tight, and the Phase 3 graph algorithms were correct first time. The friction was all in *execution*:

| # | What happened | Pattern |
|---|---|---|
| 05 | An approved `cd server && npm test` failed because the shell was already inside `server/`. The task then showed "not committed" for files that were in the next commit | Approved commands carry no working directory |
| 06 | An approved `npm install` ran in the repo root instead of `server/`. It left a stray `package.json` and `node_modules`, and made 0 of the planned 5 commits | Same |
| 07 | Automatic task commits were **off by one**: each commit held the next task's files. They also swept in unrelated files another tool was editing | The history misleads reviewers |
| 08 | The plan installed `@xyflow/react` unpinned (v13), then wrote v12 code. The build passed, but the UI rendered black and cropped | Verification couldn't see the UI |
| 09 | The plan's dev server was left running on port 5173 and served a stale build | No cleanup step |

In the P6 plan above, the agent wrote `go -C src/checkoutservice …`, which avoids 05 and 06. But that came from the agent's own care, not from anything the approval enforces. The product's claim that "approval opens exactly the commands declared" is still only as exact as the prompt.

---

## What the evidence says

1. **The intelligence is there; the product doesn't keep it.** Chat produced a verified service map, a call order and a change-impact analysis, and the product then forgot all of it. Graph and Functions, the two surfaces built to show structure, show none of it. Each answer costs the user 4–5k tokens and 40 seconds. A teammate asking the same question pays again.
2. **The plan gate is the moat, but it's blind to impact.** The approval shows *what will run*, not *what else is affected*. P3's impact analysis is exactly what a reviewer needs on the approval card, and today it only exists if someone thinks to ask.
3. **First run is where Code0 loses people.** Four failures before the first useful answer, one more environment failure later, and the one with the clearest log (10) had the most misleading UI message.
4. **Execution needs to be as exact as the plan.** Directory-bound commands, task-scoped commits and cleanup would make "approved means exactly this" true by construction.

These four points drive the opportunities (Section 2), the three proposals (Section 3) and the PRD (Section 4).

To test the first point, I had a prototype of the missing piece built, [callmap](https://github.com/CodexManvik/callmap). It reads the same repo and finds all 16 service-to-service edges, each with the file and line that prove it. That shows the gap is a product decision, not a technical limit.

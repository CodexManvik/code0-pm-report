# 4. PRD: Service-aware blast radius

| | |
|---|---|
| **Author** | Manvik Talwar |
| **Status** | Proposal, for review |
| **Date** | 11 December 2026 |
| **Bundles** | Opportunities #9 (service-aware edges), #11 (keep verified findings), #16 (blast radius at approval and on PRs) |

## 1. Problem statement

Before a developer lets an agent change code, or merges a change, they need to know **what else it touches**. In a multi-service system the answer crosses service boundaries. Those boundaries are where an import-based view goes blind, and where incidents start.

**Evidence from exploring Online Boutique with Code0 (11 services, 5 languages):**

| What I asked | What Code0 showed | Ground truth |
|---|---|---|
| Graph tab | "No service-to-service edges found": the monorepo collapses into one cluster | 16 service edges (14 gRPC + 2 HTTP) |
| Functions → checkout trace | `main.go → money.go → demo.pb.go` | 6 downstream services, 9 calls |
| Chat: "what breaks if I add a field to CurrencyConversionRequest?" | A correct, excellent answer: 2 real callers, generated code separated out, a safe rollout order | Verified line by line |
| Plan approval for a one-line fix | Commands and scope, but **no impact section** | Impact was only in the chat prose |

So the knowledge exists: the agent produces it on demand, with 99 verified citations across three answers. But the product doesn't keep it. Each answer cost **34–44 s and 3.7k–5k tokens** of the user's own subscription. A teammate asking the same question pays again. And a reviewer approving a plan never sees impact unless they think to ask.

Industry data says this is where trust breaks. 66% of developers say AI output is "almost right" (Stack Overflow 2025), and 30% have little or no trust in AI-generated code (DORA 2025). Change impact is what reviewers can't check quickly.

## 2. Objectives

1. **O1. See the system.** Graph and Functions show real service-to-service edges, with file:line evidence for each.
2. **O2. Impact at the decision point.** Every plan approval shows a blast radius: affected services and files, by hop distance.
3. **O3. Reach reviewers who don't use Code0.** The same summary goes onto pull requests.
4. **O4. Stop paying twice.** Cross-service facts the agent verifies can be kept in the index and shared with the team.

**Non-goals for v1:** runtime traffic analysis (traces, service mesh), infrastructure-level impact (Vörr), automatic blocking of merges, and message queues beyond tagging the topic name.

## 3. Personas and user stories

The personas are assumptions built from the research and from my own exploration, not from interviews. Their numbers (plans a week, team size) are illustrative and should be replaced with data from Code0 design partners in M0.

**Priya, tech lead (primary).** She reviews 10–20 agent plans and PRs a week across 8 services, and owns checkout.
- *As a reviewer, I want each plan's approval card to list the services it affects, so I can approve a one-service change in seconds and look harder at a three-service one.*
- *As a reviewer of a PR, I want to see which services call the code that changed, so I know who to tag.*

**Arjun, developer new to the team (primary).** It's week 2, and he's been given a currency-handling bug.
- *As a new developer, I want to click a service and see who calls it and what it calls, with the lines that prove it, so I don't have to read 5 languages to find out.*
- *As a new developer, I want to ask "what breaks if I change this message?" and get an answer instantly, even if a teammate asked it last week.*

**Meera, platform engineer (secondary).** She's responsible for the service map and incident reviews.
- *As a platform engineer, I want edges that come from code, not hand-maintained YAML, so the map doesn't go stale.*
- *As a platform engineer, I want to see which edges are inferred, which are pinned by people, and by whom, so I can trust the map in an incident.*

## 4. User journeys

### 4.1 Approving a plan with impact (primary)

```mermaid
flowchart TD
  A[Developer asks agent<br/>to make a change] --> B[Agent writes plan<br/>files + commands]
  B --> C[Code0 computes blast radius<br/>from changed symbols]
  C --> D{Approval card}
  D -->|Impact: 1 service| E[Approve]
  D -->|Impact: 3 services,<br/>1 inferred edge| F[Open impact panel]
  F --> G[Review evidence<br/>file:line per edge]
  G --> H{Acceptable?}
  H -->|yes| E
  H -->|no| I[Ask agent to narrow<br/>scope or add rollout step]
  I --> B
  E --> J[Agent runs plan]
  J --> K[PR opened with<br/>blast-radius comment]
```

### 4.2 Exploring a service (secondary)

```mermaid
flowchart TD
  A[Open Graph] --> B[Service-level view<br/>edges from code]
  B --> C[Click currencyservice]
  C --> D[Callers: frontend, checkout<br/>Callees: none]
  D --> E[Click an edge]
  E --> F[Evidence: rpc.go:81,<br/>main.go:360]
  F --> G[Open in editor]
  C --> H[Blast radius mode:<br/>hop 1 frontend, checkout]
```

### 4.3 Keeping a verified finding (O4)

```mermaid
sequenceDiagram
  participant U as Developer
  participant A as Agent (Chat)
  participant I as Code0 index
  participant G as Graph
  U->>A: Does frontend call any service without gRPC?
  A->>U: Yes: HTTP POST to shoppingassistant (handlers.go:464)
  Note over A,U: Answer shows "Pin edge to graph"
  U->>I: Pin (confirms the cited line)
  I->>I: Store edge (frontend→shoppingassistant,<br/>http, evidence, pinned_by, commit)
  I->>G: Edge appears for the whole team
  Note over I: If handlers.go:464 changes in a later commit,<br/>the edge is marked "needs re-check"
```

## 5. Wireframes

### 5.1 Plan approval card with impact
![Plan approval card with blast radius](wireframes/w1_approval_card.svg)

### 5.2 Graph: service view with blast radius
![Graph service view with blast radius selected](wireframes/w2_graph_blast.svg)

### 5.3 Pull request comment
![PR comment with blast radius summary](wireframes/w3_pr_comment.svg)

## 6. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| **Edges** | | |
| FR-1 | Detect gRPC client calls (`NewXServiceClient(...).Method`, Python `XServiceStub`, Node `@grpc/grpc-js` clients, Java and C# generated stubs) and resolve each to the service that implements `rpc Method` in the `.proto` | Must |
| FR-2 | Resolve which deployable owns a proto service by matching server registration (`RegisterXServiceServer`, `add_XServicer_to_server`, `server.addService`) to a deployable unit (folder with a Dockerfile, chart or manifest) | Must |
| FR-3 | Detect HTTP client calls with a literal or env-derived host, and link them to the target service through `*_ADDR` / `*_URL` wiring in Kubernetes manifests, Helm values and docker-compose | Should |
| FR-4 | Exclude generated code from *callers*. A file that only declares a stub (e.g. `demo_pb2_grpc.py`) is not a call site | Must |
| FR-5 | Every edge stores evidence (repo, commit, file, line, snippet), a kind (grpc, http, env-wiring, pinned) and a confidence (resolved, inferred, pinned) | Must |
| FR-6 | Graph shows a service-level view by default. Clicking an edge lists its evidence and opens the line in the editor | Must |
| FR-7 | The Functions trace continues across a resolved RPC into the implementing service's handler | Should |
| **Blast radius** | | |
| FR-8 | Classify each changed symbol. A **contract change** (a `.proto` message, field or rpc, or an exported handler signature) propagates: BFS over reversed edges from the owning service gives every caller its shortest hop distance and path. An **implementation-only change** affects only the owning service; the panel lists the outbound edges the changed code touches, and lists callers separately as "contract unchanged", without counting them in the summary | Must |
| FR-9 | A plan's changed symbols come from the files and functions it declares. After execution, they're recomputed from the actual diff | Must |
| FR-10 | The approval card shows a one-line summary ("affects 2 services: checkout, frontend · 1 hop") and expands to an impact panel with evidence | Must |
| FR-11 | Changes to a `.proto` message mark every service that compiles that proto as affected, separating real callers from generated-only users | Must |
| FR-12 | A depth limit (1–5) and a "resolved edges only" filter | Should |
| **Keeping findings** | | |
| FR-13 | When a chat answer cites a cross-service call, show "Pin edge". Pinning shows the cited line and stores the edge with `pinned_by` | Should |
| FR-14 | A pinned edge whose evidence line changes in a later commit is marked "needs re-check" and drawn dashed | Should |
| **Pull requests** | | |
| FR-15 | A GitHub/GitLab app posts one blast-radius comment per PR and updates it on each push | Should |
| FR-16 | The comment lists affected services, owning teams (from CODEOWNERS if present) and evidence links. It never blocks the merge | Should |
| **Controls** | | |
| FR-17 | Organisation admins can turn PR comments on or off per repo | Must (if FR-15 ships) |

## 7. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Speed.** Blast radius for a plan renders in under 2 s at p95, with no LLM call on that path. Sizing target for M3: an organisation of up to 500 services and 50k edges. This is a hypothesis to measure in M0, not a measured limit (the ServiceMap prototype answers on 15 to 30 services in milliseconds) |
| NFR-2 | **Precision first.** Resolved edges ≥ 95% precision on the evaluation set. Inferred edges are visually distinct and never shown as fact |
| NFR-3 | **Recall.** ≥ 90% of gRPC edges and ≥ 70% of HTTP edges on the evaluation set (Section 9) |
| NFR-4 | **Freshness.** Edges are recomputed incrementally on index update, under 60 s after push for a changed repo |
| NFR-5 | **Cost.** Edge extraction is static (no tokens). Agent help is only for pinning, and only when the user asks |
| NFR-6 | **Privacy.** Evidence snippets stay within the org's index; PR comments link to lines rather than quoting more than 3 lines |
| NFR-7 | **Explainability.** Every number on the approval card can be traced to evidence in two clicks |
| NFR-8 | **Accessibility.** Impact is never shown by colour alone: hop numbers and text labels go with colour |

## 8. Implementation milestones

Weeks match the roadmap (Section 2.4). About 19 person-weeks (this matches #9 = 9, #11 = 3 and #16 = 7 in the opportunities table): one to two engineers, plus design from M3. The roadmap assumes three engineers in total (about 3 person-weeks a week); see Section 2.4 of the opportunities document.

| Milestone | Scope | Exit criteria | Est. |
|---|---|---|---|
| **M0. Evaluation set** (weeks 6–7) | Ground-truth edge lists for 5 public repos: Online Boutique, an Istio Bookinfo-style HTTP app, a Java gRPC monorepo, a Node and Express pair, and one polyglot org with 2+ repos | Labelled edges with file:line, reviewed by two people | 1 pw |
| **M1. gRPC edges** (weeks 7–11) | FR-1, FR-2, FR-4, FR-5, FR-6 for Go, Python, Node, Java and C#. A prototype ([callmap](https://github.com/CodexManvik/callmap)) already reaches 14 of 14 on Online Boutique, so M1 is about making it robust, not proving it | Online Boutique: ≥ 13 of 14 gRPC edges, 0 false callers from generated stubs | 5 pw |
| **M2. HTTP and wiring** (weeks 11–14) | FR-3, FR-7 | ≥ 70% HTTP recall on the eval set; the frontend → shoppingassistant edge found | 3 pw |
| **M3. Blast radius at approval** (weeks 14–17) | FR-8 to FR-12, impact panel | Proto-change scenario (P3) matches the manual answer; p95 under 2 s | 3 pw |
| **M4. Pinning** (weeks 17–19) | FR-13, FR-14 | Pinned edges shared org-wide; staleness marking works on a test commit | 3 pw |
| **M5. PR comments, beta** (weeks 19–23) | FR-15 to FR-17, GitHub first | 5 design-partner orgs; < 10% of comments marked "not useful" | 4 pw |

**Dependencies.** The index service (symbols and the per-language parsers that exist today), the plan-gate data model (declared files and commands), a GitHub app (M5), and design partners from Frigga's DevOps customers.

**Risks and mitigations.**
- **Dynamic dispatch and config-driven hosts** lower recall. *Mitigation:* label edges as inferred, allow pinning, and measure on M0.
- **Noise on large PRs.** *Mitigation:* collapse to services, cap at the top 10 paths, and keep the depth limit.
- **PR permissions as a new trust surface.** *Mitigation:* opt-in per repo, read-only scope plus comments, and no merge blocking.
- **Why Code0 and not Sourcegraph or a catalog.** Sourcegraph and Backstage see code after it is written. Code0 sees the *plan* before any code exists, so it can show impact at the moment of approval, which I did not find in Cursor's or Copilot's public docs (my reading, not tested), and recomputed from the real diff after execution (FR-9). 
- **Overlap with service catalogs** (Backstage, Port). *Mitigation:* export edges in the Backstage catalog format later, so we complement them rather than compete.

## 9. Success metrics and acceptance criteria

### Metrics

| Metric | Baseline (measured 11 Dec 2026) | Target, 90 days after M3 |
|---|---|---|
| Service-edge recall on the evaluation set | **0 of 16** (Online Boutique, Graph) | ≥ 90% gRPC, ≥ 70% HTTP, measured on repos not used during development (the prototype's first run on one such repo was 1 of 7 edges, so the target is not trivial) |
| Edge precision (resolved) | n/a | ≥ 95% |
| Time and cost to answer "what does changing X affect?" | 44 s, ~5k tokens (P3 via chat) | < 2 s, 0 tokens |
| Plan approvals where the impact panel is opened | 0 (doesn't exist) | ≥ 40% of multi-service plans |
| Plans revised after viewing impact | n/a | Tracked; no target until the M5 beta gives a baseline |
| PR comments rated useful (beta) | n/a | ≥ 70% of reactions positive |
| **North star:** weekly unique people without Code0 who click an evidence link in a PR comment (links go through a redirect that counts clicks) | 0 | Track growth; leading indicator for org expansion |

### Acceptance criteria (v1, M1–M3)

1. **Given** Online Boutique at `cd7185d`, **when** it is indexed, **then** Graph's service view shows the edges frontend → {currency, catalog, cart, recommendation, checkout, shipping, ad}, checkout → {cart, catalog, currency, shipping, payment, email} and recommendation → catalog, each with file:line evidence that opens the right line.
2. **Given** the same repo, **when** I ask who calls `CurrencyService`, **then** emailservice and recommendationservice are **not** listed (they contain only generated stubs).
3. **Given** a plan that edits `CurrencyConversionRequest` in `protos/demo.proto`, **when** the approval card renders, **then** it shows currencyservice (server), frontend and checkout (callers, 1 hop) and the services that only compile the proto, marked "regenerate only", within 2 s.
4. **Given** a plan that changes only `checkoutservice/main.go:360`, **when** the approval card renders, **then** it classifies the change as implementation-only and shows a summary of 1 service, plus the edge it touches (checkout → currency) with evidence. frontend, which calls checkout, is listed as "contract unchanged" and not counted.
5. **Given** an edge with kind `inferred`, **then** it's drawn dashed and labelled "inferred", and it's never counted in the approval summary without that label.
6. **Given** a pinned edge whose evidence line is deleted in a later commit, **when** the index updates, **then** the edge shows "needs re-check".

## 10. Open questions

- Should blast radius on the approval card also include repos the user hasn't cloned? (Code0 indexes them, so technically yes. It needs a permission check per repo.)
- Do we show *owners* (CODEOWNERS, catalog metadata) in v1, or only services?
- Does this extend to infrastructure (Vörr resources) and incidents (Shankh) in a later phase? That would make Code0 an entry point to Frigga's platform. The approach in this PRD stays at the code layer until there's evidence of demand.

---

## 11. Prototype evidence

Two working prototypes cover the two halves of this PRD.

- **Edge extraction (FR-1 to FR-5): [callmap](https://github.com/CodexManvik/callmap).** It reads protos, client and server code and deployment wiring, and returns edges with file:line evidence. On Online Boutique @ cd7185d it finds **16 of 16** edges (14 gRPC, 2 HTTP) with no extra edge between application services, against the hand-made ground truth, where Code0's Graph found 0 of 16. It skips generated stubs, which is acceptance criterion 2. On the OpenTelemetry Demo, a second repo that is a development set (its first run exposed bugs that were then fixed, so it is not a held-out test), it found 43 edges (28 between application units, 15 to infrastructure); an independent AI reviewer agent opened the cited line for 14 of them and about 25 others and found none fabricated. It also has known misses (Rust, Ruby and PHP gRPC servers; code copied in by a Dockerfile), listed in its README. On a third repo, Bank of Anthos (REST services configured through Kubernetes ConfigMaps), the ground truth was committed before callmap ran on it and the **first run found only 1 of 7 edges**. That exposed two gaps (services without a Dockerfile, ConfigMap-supplied addresses), which were fixed and now give 7 of 7. The held-out number is the 1 of 7. This is a regex-level prototype, not a production parser: it shows M1's exit criterion is reachable and also how much of M1 is robustness work across deployment styles.
- **Blast radius view (FR-8, FR-10): [ServiceMap](https://github.com/CodexManvik/frigga_sde).** A service catalog with a BFS blast-radius view. `callmap push` loads the 16 Boutique edges into it, and "who is affected if CurrencyService changes?" returns checkout and frontend at 1 hop, the two real callers from the manual answer in P3 (44 s and about 5k tokens through chat), plus loadgenerator at 2 hops through frontend.

Neither prototype includes the plan-gate integration, the contract-versus-implementation classification in FR-8, or PR comments. Those are M3 onward.

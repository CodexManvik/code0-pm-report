# 2. Problems and opportunities

## 2.1 What developers struggle with in unfamiliar or large codebases

| Pain | Evidence | Strength |
|---|---|---|
| **Comprehension dominates the day** | A field study of 78 professionals found about **58%** of time goes on program comprehension and about 24% on navigation. Juniors spend a larger share than seniors (Xia et al., *IEEE TSE* 44(10), 2018) | Strong, peer-reviewed |
| **Finding answers and tribal knowledge** | **61%** of professional developers spend over 30 min a day searching for answers. **30%** say knowledge silos hit their productivity 10+ times a week (Stack Overflow Developer Survey 2024) | Strong |
| **Slow onboarding** | Onboarding can take **over 6 months**, even for internal transfers (Microsoft study, arXiv 2103.05055). 44% of organisations say it takes over 2 months (GitLab) | Medium |
| **Stale documentation** | Outdated or insufficient docs is the top-listed challenge (**31%**), rising to **46%** in large teams (SlashData 2025) | Medium |
| **Reviewing AI-generated changes** | **66%** say AI output is "almost right, but not quite", and **45%** say debugging AI code takes longer (SO 2025). In the METR RCT, experienced developers on mature repos were **19% slower** with AI while believing they were faster | Strong |
| **Trusting agents** | **46%** distrust the accuracy of AI output and **81%** have security or privacy concerns about agents (SO 2025). **30%** have little or no trust in AI code (DORA 2025) | Strong |
| **Change impact across services** | No survey measures it directly. Vendors (Sourcegraph, Unblocked) build whole products around it, and my exploration measured it: Code0's Graph detected **0 of 16** real service edges in a monorepo | Qualitative, plus my measurement |

The first four are the *understanding* problem, the next two are the *trust* problem, and the last is where they meet. Before you let an agent change something, you need to know what else it touches.

## 2.2 Competitive context (what not to rebuild)

| Product | Overlap with Code0 | Where Code0 can differ |
|---|---|---|
| Sourcegraph (Code Search, Deep Search, MCP, Agentic Batch Changes) | Org-wide cross-repo search; an MCP server for any agent | A plan gate tied to impact; traces inside the IDE |
| GitHub Copilot, Cursor (Bugbot), Greptile | Agents, AI PR review, codebase indexing | Reviews *before* writing, with cross-service impact |
| Backstage, Port, Cortex | Service catalogs: who owns what, what depends on what | Edges derived from **code**, not hand-curated YAML |
| Unblocked, Augment Context Engine (assets acquired by Harness, Oct 2026) | Context engines sold to any agent via MCP | Context *plus* governed change |
| CodeSee (absorbed by GitKraken, 2024), Bloop (shut down) | "Understanding-only" products | A warning: understanding alone hasn't been a durable business |

**Positioning.** Retrieval is becoming a commodity sold over MCP. Code0's defensible combination is **knowledge of the structure across repos, plus a gate on what the agent may change.** The opportunities below make each half real and then join them.

## 2.3 Seventeen opportunities, prioritised

**Scoring.** RICE = Reach × Impact × Confidence ÷ Effort.
- **Reach** is the % of active users affected per quarter.
- **Impact** is 0.25–3.
- **Effort** is in person-weeks.

All values are my estimates: no Frigga usage data was available. "Evidence" points to a finding (F) or a probe (P).

| # | Opportunity | Problem it solves → evidence | Users | R | I | C | E | **RICE** |
|---|---|---|---|---|---|---|---|---|
| 1 | **Listing and README hygiene**: one name per feature, the real provider list, a working changelog | README says "Claude only" while the picker shows 5 providers; the category is "SCM Providers"; the package ships no changelog ([listing check](../findings/listing_check.md)) | Evaluators | 100 | 1 | 80% | 0.5 | **160** |
| 2 | **Code0-native sign-up** that skips Vörr's AWS step | F01: IAM keys requested before Code0 is seen; SSM ticked by default | Every new user | 80 | 3 | 70% | 1.5 | **112** |
| 3 | **Preflight checklist and true diagnostics**: entitlement, Claude CLI path and auth, git and remote, each with a one-click fix | F03, F04, F10: four dead ends, one with a wrong diagnosis | Every new user | 100 | 2 | 90% | 2 | **90** |
| 4 | **Ask before spending**: no automatic agent runs in Functions without opt-in and a token estimate | F11: clicking a folder spent about 1.8k tokens unasked | Functions users | 70 | 1 | 80% | 1 | **56** |
| 5 | **Tasks hygiene**: titles from the plan, repo labels, hide tool-protocol text | F13 | Tasks users, teams | 50 | 1 | 90% | 1 | **45** |
| 6 | **Task-scoped commits** (`git add -- <paths>`) with a per-task file list | F05, F07: off-by-one commits and swept-in files | Planned-mode users | 50 | 2 | 80% | 2 | **40** |
| 7 | **Directory-bound approvals**: `server/ $ npm install` shown and enforced | F05, F06; the "exact command" claim is broken | Planned and Coffee users | 60 | 2 | 90% | 3 | **36** |
| 8 | **Correct stack detection per folder** | F11: a 5-language repo labelled "ASP.NET" | Every user | 70 | 0.5 | 90% | 1 | **31.5** |
| 10 | **Demo org**: a pre-indexed multi-repo sample | Solo users see an empty Graph; cross-repo value is invisible | Solo evaluators, champions | 70 | 2 | 60% | 4 | **21** |
| 11 | **Keep what the agent proved**: verified chat findings become edges and notes in the index, with file:line | P1–P3: about 13.5k tokens to rebuild knowledge no one else can see | Teams | 50 | 2 | 60% | 3 | **20** |
| 12 | **Sign-in fallback**: a pending state and a device code | F02: a silent sign-in loop | Users with blocked `vscode://` | 30 | 2 | 60% | 2 | **18** |
| 9 | **Service-aware edges** (prototyped: [callmap](https://github.com/CodexManvik/callmap) finds 16 of 16 on Online Boutique) in Graph and Functions: resolve gRPC clients against `.proto`, HTTP clients against routes, and `*_ADDR` env wiring | F11, F12: 0 of 16 edges; checkout trace 0 of 6. Needs deployable-unit detection inside monorepos | Everyone on multi-service code | 60 | 3 | 80% | 9 | **16** |
| 13 | **Dependency guard in plans**: pin versions, read the installed API, add a UI smoke check | F08: v12 code on v13; the build passed, the UI broke | Plan users | 40 | 2 | 60% | 3 | **16** |
| 14 | **Plan-vs-actual report and process cleanup** | F09; SO: 66% "almost right" | Reviewers, leads | 50 | 2 | 60% | 4 | **15** |
| 15 | **MCP exposure** of the graph to any agent | Sourcegraph, Unblocked and Augment ship MCP | Orgs on mixed agents | 50 | 2 | 60% | 4 | **15** |
| 16 | **Blast radius at plan approval and on PRs** | Reviewers can't see impact (P3 exists only if asked); DORA 30% low trust | Reviewers, tech leads, platform teams | 60 | 3 | 50% | 7 | **13** |
| 17 | **Team plan policies**: a second approver for risky repos | SO: 81% have agent security concerns | Leads, security | 40 | 2 | 50% | 5 | **8** |

### Reading the ranking

`#` is an ID, not a rank. Rows are in RICE order after re-costing #9, #11 and #16 to match the PRD's milestones (9, 3 and 7 person-weeks).

**Rule:** RICE orders work *within* a horizon. Across horizons, I place bets by dependency and by how hard they are for competitors to copy. RICE rewards cheap fixes, so items 1–8 rank at the top. They are **hygiene that should simply ship**; none is a strategic bet. The strategic items rank lower because they're bigger, but they're what changes the product:

- **#9 + #11 + #16 form one bet.** Service-aware edges (#9) are the foundation. Keeping what the agent proved (#11) fills in edges the static analysis misses, such as plain-HTTP calls. Blast radius (#16) turns the graph into a review tool at the two moments that matter: plan approval and PR review. Each makes the next one possible, and #16 can't be trusted without #9.
- **#5 + #6 + #7 + #14 are one bet on execution.** Together they make the claim "approved means exactly this" true by construction instead of by prompt discipline (P6).

**Where my pick disagrees with RICE, and what would change my mind.** Scored alone, blast radius (#16) is 13, 16th of 17, and the whole bundle (#9 + #11 + #16: 19 person-weeks, reach 60, impact 3, confidence about 60%) scores about 6. I still pick it for the PRD because the cheap fixes are things Code0 should do anyway, and this is the one bet that is hard for a competitor to copy. I would switch to Proposal A first if (a) design partners say getting started, not understanding code, is what loses them, or (b) the first prototype measurement on a repo outside the tuning set recalls under 70% of edges. Both are checked in the first two milestones, before the expensive part starts.

## 2.4 Roadmap

| | **Now** (0–6 weeks): stop losing people | **Next** (6–14 weeks): make the gate exact | **Later** (14+ weeks): make structure the product |
|---|---|---|---|
| Ship | #1 listing hygiene · #2 Code0 sign-up · #3 preflight and true diagnostics · #4 ask before spending · #8 stack detection · #12 sign-in fallback | #7 directory-bound approvals · #6 task-scoped commits · #5 tasks hygiene · #14 plan-vs-actual · #13 dependency guard · **#9 service-aware edges (PRD M0–M2)** | **#16 blast radius at approval (M3)** → #11 keep verified findings (M4) → #16 on PRs (M5) → #15 MCP · #17 team policies |
| Proposal | **A. First run that reaches value** | **C. Exact execution** | **B. Service-aware blast radius (PRD)** |
| Exit metric | Install → first answered question ≥ 60% (baseline unknown; I hit 4 first-run blockers) | 0 commands run outside their declared directory; 100% of task commits contain only that task's paths | Edge recall ≥ 90% on gRPC repos (baseline 0 of 14 gRPC edges); ≥ 40% of multi-service plan approvals view the impact panel |

**Capacity assumption.** Three engineers, about 3 person-weeks a week. Now (6 weeks) needs about 8 person-weeks of 18, Next (8 weeks) about 22 of 24 (C's 10, #13's 3, and the PRD's M0–M2 at 9), which is full, so #13 is the first thing to slip. Later is not capacity-planned.

The PRD (Section 4) starts in week 6: edges (M0–M2) ship in Next, blast radius (M3+) in Later.

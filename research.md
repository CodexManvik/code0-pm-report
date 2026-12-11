# Code0 PM take-home: research

Compiled 2026-12-10. Sources are linked inline. **[unverified]** means I found only one source, a vendor's own claim, or sources that disagree. Numbers come from search summaries and official pages. I did not read every full report end to end.

---

## 1. Developer pain with unfamiliar or large codebases

| Pain | Evidence | Strength |
|---|---|---|
| **Comprehension dominates the day** | Field study of 78 professionals across 7 projects: **~58% (57.62%)** of time spent on program comprehension, ~24% on navigation. Seniors spend a significantly smaller share than juniors. Xia et al., *IEEE TSE* 44(10), 2018, online 2017 ([PDF](https://xin-xia.github.io/publication/TSE17.pdf), [SMU record](https://ink.library.smu.edu.sg/sis_research/3779)). Often cited as 2017, which is the online date; the journal issue is 2018. | Strong (peer-reviewed) |
| **Finding things / tribal knowledge** | SO 2024: **61%** of professionals spend >30 min/day searching for answers, and one in four spend ≥60 min. **30%** say knowledge silos hit their productivity 10+ times a week. **53%** say waiting on answers disrupts their flow ([survey](https://survey.stackoverflow.co/2024/professional-developers), [SO write-up](https://stackoverflow.co/teams/resources/your-developers-deserve-better-insights-from-the-2024-developer-survey)) | Strong |
| **Org friction** | Atlassian DevEx 2025: **50%** lose 10+ h/week and 90% lose 6+ h/week to organisational inefficiency. "Searching for information" is named as one cause, but I found no hours figure for it specifically ([Atlassian](https://www.atlassian.com/teams/software-development/state-of-developer-experience-2025), [ITPro](https://www.itpro.com/software/development/atlassian-says-ai-has-created-an-unexpected-paradox-for-software-developers-theyre-saving-over-10-hours-a-week-but-theyre-still-overworked-and-losing-an-equal-amount-of-time-due-to-organizational-inefficiencies)) | Medium |
| **Onboarding is slow** | Microsoft case study (32 developers changing teams, 15 managers): onboarding can take **>6 months**, even for internal transfers ([arXiv 2103.05055](https://www.arxiv.org/pdf/2103.05055)). GitLab: 44% of orgs say onboarding takes >2 months ([GitLab](https://about.gitlab.com/the-source/platform/how-to-accelerate-developer-onboarding-and-why-it-matters/)). Pluralsight Flow: average ramp of ~6 months across 2,642 engineers ([vendor](https://pluralsight.com/product/flow/flow-academy/how-to-improve-onboarding-and-decrease-your-software-engineer-ramp-time)) **[vendor data]** | Medium |
| **Stale docs** | SlashData 2025: outdated or insufficient documentation is the top-listed challenge (**31%**), rising to **46%** in large teams vs 28% in small ones ([SlashData](https://www.slashdata.co/post/software-development-challenges-are-technical-and-strategic)) | Medium |
| **Reviewing AI-generated changes** | SO 2025: **66%** say the top frustration is AI output that is "almost right, but not quite", and **45%** say debugging AI code takes longer ([SO blog](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/), [VentureBeat](https://venturebeat.com/technology/stack-overflow-data-reveals-the-hidden-productivity-tax-of-almost-right-ai-code)). METR RCT: experienced developers on large, mature repos were **19% slower** with AI, yet believed they had been 20% faster ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)). The sample was 16 developers, so this is a point-in-time result. | Strong |
| **Trusting AI agents** | SO 2025: **46%** distrust the accuracy of AI output and 3% highly trust it. Trust is reported as **29%** ([SO blog](https://stackoverflow.blog/2025/07/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/)) vs **33%** ([InfoWorld](https://www.infoworld.com/article/4031673/)) **[sources disagree]**. **87%** are concerned about the accuracy of AI agents and **81%** about their security and privacy. DORA 2025: **30%** have little or no trust in AI code, and 24% trust it "a lot" or "a great deal". Adoption is given as 90% vs 95% depending on the source **[disagree]** ([DORA PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf), [Google blog](https://blog.google/technology/developers/dora-report-2025/)) | Strong |
| **Cross-repo / microservice tracing; change impact** | No quantitative survey found. The evidence is qualitative: Xia (navigation ~24% of time), SO silos, and vendors (Sourcegraph, Unblocked) building whole products around it. **[unverified as a measured pain]** | Weak/qualitative |

Not used: JetBrains State of Developer Ecosystem and GitHub surveys. I didn't retrieve figures relevant to comprehension from either.

**Takeaway:** comprehension and search are the largest measured time sinks, and AI hasn't removed them. AI has added a new cost of reviewing and trusting output that is "almost right". Code0 has a product for each half: the index, Functions and Graph for comprehension, and the plan gate for trust.

---

## 2. Competitive landscape

**Framing correction (important):** Code0's "`npm test` approved doesn't cover `npm test && rm -rf /`" is **not unique**. Claude Code already splits compound commands on `&&`, `;` and `|`, and every subcommand must match an allow rule ([Claude Code permissions](https://code.claude.com/docs/en/permissions)). Codex enforces read-only and workspace-write at OS level ([Codex sandboxing](https://developers.openai.com/codex/concepts/sandboxing)), which is arguably stronger. What *is* distinctive about Code0's gate:
- writes are confined to `~/.code0/plans` until a plan is approved;
- approval scopes write access to the repos and commands that **plan** declared, so the plan becomes the artifact a reviewer checks;
- Coffee mode never commits or pushes.

Findings 05 and 06 show that approved commands **carry no working directory**, so "exact command" isn't yet exact.

**Main threat:** Code0 wraps the user's own agent. The substitute a buyer will compare it against is **"my existing agent + an MCP context server"**: Sourcegraph MCP, Unblocked MCP, and Augment's Context Engine (now Harness). Code0's claimed edge, which is **vendor-stated and which I haven't independently verified**, is a cross-repo trace that includes repos that aren't cloned, with `file:line` proof per node, together with an execution gate that's bound to a plan.

| Product | Overlap with Code0 | Code0 has that they don't | Pricing (as found) |
|---|---|---|---|
| **Sourcegraph** (Code Search, Deep Search, MCP, Agentic Batch Changes) | Org-wide cross-repo search; [MCP server](https://sourcegraph.com/docs/api/mcp) for any agent; [Agentic Batch Changes](https://sourcegraph.com/agentic-batch-changes) delegates edits to Claude Code and Codex | Plan gate, feature traces inside the IDE, Git client. Sourcegraph is stronger at enterprise-scale search | Enterprise only, reportedly from **$16K/yr** ([third-party](https://markaicode.com/pricing/sourcegraph-cody-pricing/)) **[unverified]**. Cody Free/Pro were retired July 2025 ([SG blog](https://sourcegraph.com/blog/changes-to-cody-free-pro-and-enterprise-starter-plans)); Amp was spun out |
| **Cursor** | AI IDE, agent, codebase indexing, Bugbot PR review | Cross-repo index of uncloned repos, plan-scoped write gate. Code0 isn't supported in Cursor | Teams **$32 (annual) vs $40/user/mo** **[sources disagree]**; Bugbot moved to usage billing June 2026 ([Cursor](https://cursor.com/blog/may-2026-bugbot-changes)) |
| **GitHub Copilot** (agent, code review, code search) | Coding agent, PR review, org code search | Plan gate before writes, cross-repo feature trace with proof | Business $19, Enterprise $39/user/mo; AI Credits since June 2026 ([GitHub docs](https://docs.github.com/en/copilot/get-started/plans)) |
| **Greptile** | Graph index of repos; AI PR review | Interactive trace and agent execution; Greptile is review-focused | Credits at $1 each, no seat fee (Oct 2026 change) ([Greptile](https://greptile.com/pricing)) |
| **CodeSee** | Codebase maps (direct ancestor of Graph) | n/a | **Acquired by GitKraken, May 2024** ([GitKraken](https://gitkraken.com/press/gitkraken-acquires-codesee-launches-devex-platform)). A co-founder's post gives a Thursday 22 Feb shutdown, which I infer was 2024 **[inferred]** |
| **Swimm** | Code-coupled docs that flag when they go stale; onboarding | Live traces instead of hand-written docs; agent | Team $11 vs $39/user/mo **[sources disagree]** ([Toolradar](https://toolradar.com/tools/swimm)) |
| **Backstage / Port / Cortex** | Service catalog and ownership: "who owns what, what depends on what" | Code-level traces and agent. Catalogs are curated metadata, not code | Backstage is open source ([backstage.io](https://backstage.io)); Port is free up to 15 seats ([Port](https://getport.io/pricing)), paid tiers unclear; Cortex **[not verified]** |
| **Claude Code** | **Code0's own engine**: plan mode, permission rules, hooks | Org index, Functions, Graph, Tasks, plan-bound approval, Git UI | Pro/Max/Team premium seats ([Anthropic](https://www.anthropic.com/news/claude-code-on-team-and-enterprise)); prices **[not verified]** |
| **OpenAI Codex** | Agent with sandbox and approval modes | Cross-repo index, plan-scoped approval | Bundled with ChatGPT plans **[not verified]** |
| **Windsurf** (Cognition) | AI IDE; **Codemaps** (annotated code navigation) overlaps with Functions ([NxCode](https://www.nxcode.io/resources/news/cognition-windsurf-acquisition-swe-1-5-codemaps-2026)) | Cross-repo/uncloned scope (whether Codemaps works across repos is **[unverified]**), plan gate | Pro $20; Teams $40/user/mo ([CloudZero](https://www.cloudzero.com/blog/windsurf-pricing)) |
| **Augment Code** | Context Engine (large-codebase retrieval), MCP | Plan gate, visual traces | Standard $20 / Business $100 per month ([Augment](https://augmentcode.com/pricing)). **Harness acquired select assets on 8 Oct 2026** ([Harness](https://www.harness.io/press-and-news/harness-acquires-augment-code)), which puts a code context engine inside a CI/CD platform: a DevOps platform and so a closer competitor to Frigga than a pure coding tool |
| **Bloop** | AI code search (former) | n/a | Code search archived Jan 2025; company shut down Apr 2026 ([Real Python](https://realpython.com/ref/ai-coding-tools/bloop-ai/)) **[single source]** |
| **Unblocked** | Tribal knowledge from Slack, Jira, Confluence and code; **MCP GA (Apr 2026)** for Claude Code and Cursor ([Unblocked](https://getunblocked.com/blog/mcp-beta/)) | Code-structure traces and Graph, execution gate. Unblocked has more non-code context | ~$29/user/mo annual **[vendor text, not seen on pricing page]** |

**Pattern:** the market is moving context engines to MCP, so they can be sold to any agent, and putting review behind usage billing. Two of Code0's category peers (CodeSee, Bloop) died or were absorbed as standalone "understanding" tools. Understanding alone hasn't been a durable business. Pairing understanding with governed change is the more defensible position.

---

## 3. Opportunities and recommendation

The first-pass opportunity list and recommendation that were drafted here have been superseded. The final, re-scored list (17 items), the roadmap and the reasoning for the PRD pick are in [submission/02_opportunities.md](submission/02_opportunities.md).

---

## What I couldn't verify

- Code0's actual install-to-active conversion, the average rating, and which agents it really supports.
- Exact current pricing for Sourcegraph, Cursor Teams, Swimm, Port paid tiers, Cortex, Claude Code and Codex.
- The CodeSee shutdown year (inferred) and the Bloop shutdown date (single source).
- Whether Windsurf Codemaps or Copilot code search work across uncloned repos.
- Every RICE value, which is an assumption.

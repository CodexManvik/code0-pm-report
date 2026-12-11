# Code0 findings log

Each entry: what happened, the evidence, why it matters, and a suggested fix.

---

## 01. Sign-up drops a Code0 user into Vörr's AWS onboarding

- **When:** 2026-12-10, about 22:00 IST
- **Where:** `ai.frigga.cloud/setup/vorr/cloud`, page title "Connect Amazon Web Services, Step 1 of 2"
- **Evidence:** [01_signup_lands_on_vorr_aws.webp](01_signup_lands_on_vorr_aws.webp)

**What happened:** while signing up for a Frigga account to use the Code0 VS Code extension, the flow showed the onboarding for **Vörr**, Frigga's separate cloud-mapping product. It asks for a read-only IAM policy, an IAM user and an **access key ID + secret**. Code0 itself needs only a Frigga account, an organisation and a repository.

**Why it matters:**
- A developer who came for a coding tool is asked for cloud credentials before seeing the product. That's the highest-friction ask at the step where drop-off is most likely.
- **"Inside your instances" is checked by default.** It allows read-only commands on EC2 through Systems Manager. That reaches further than "read-only discovery" suggests, so someone skimming the page would likely miss it.
- There's no visible message saying "you came from Code0, you can skip this".


---

## 02. Extension sign-in silently never completes

- **When:** 2026-12-10, about 22:00 IST. Extension 2.3.0+48 (ba85fc0), VS Code 1.149, Windows 11, Firefox as default browser
- **Evidence:** the CodeZero output log shows repeated `auth: checking` followed by `auth: signedOut` about 30 ms later. No callback or token exchange is ever logged.

**What happened:** clicking Sign in and logging in on the website did not sign the extension in. It took several tries. The callback is `vscode://frigga.code0/auth`, and the browser never handed it back to VS Code. The extension showed no "waiting for sign-in" state, no timeout, and no hint about allowing the browser to open VS Code.

**Possible cause:** a blocked or dismissed Firefox prompt for `vscode://` links, or the website sending the user to Vörr setup (finding 01) instead of back to VS Code. I couldn't isolate which step fixed it.

**Suggestion:** show a pending state with a "Didn't work? Paste this code" fallback (a device-code flow), and log when the callback is received.

---

## 03. Agent chat dead-ends on "Not logged in, please run /login"

- **When:** 2026-12-10, after signing in to CodeZero

**What happened:** the first prompt in Code0's chat returned "Not logged in · Please run /login". Typing `/login` in the chat returned "/login isn't available in this environment". The cause was that the `claude` command-line tool wasn't signed in; the desktop app's sign-in doesn't carry over. The fix was running `claude auth login` in a terminal, and Code0 never says so.

**Why it matters:** this happens to every new user whose Claude Code CLI isn't signed in, at the exact moment they first try the product. The panel also accepted the prompt before checking whether the agent could run.

**Suggestion:** check `claude auth status` when the panel opens and show a "Sign in to Claude Code" button that opens a terminal with `claude auth login`. Never show the raw CLI message without guidance.

---

## 04 (minor). Repository requirements arrive one at a time

**What happened:** opening an empty folder showed "frigga_sde is not a git repository, so Code Zero cannot index it". After `git init`, it showed "This repository has no remote, so it cannot join your team's graph. Push it somewhere first."

**Suggestion:** list every requirement at once (git repository, remote, pushed) with one-click actions (Initialise, Publish to GitHub).

---

## 05. "This task was not committed" is wrong after the fact, and its check broke on `cd`

**What happened (Phase 1):** two tasks showed "This task was not committed. The work is still in your working tree." But their files had already gone into the next task's commit (`42d6ee4`), so the working tree was clean and "Commit anyway" had nothing to commit. The check that blocked them was the plan's own approved command, `cd server && npm test`. It failed because the agent's shell was already inside `server/`.

**Suggestion:** run approved commands from a fixed working directory (the repo root). Re-check the working tree before showing the warning, and say which commit the files ended up in.

---

## 06. Phase 2: install ran in the wrong folder and no commits were made

**What happened:** the approved `npm install mongoose@9 zod@4` ran in the repo root instead of `server/`. That created a stray root `package.json`, `package-lock.json` and `node_modules/` alongside the correct upgrade in `server/`. None of the 5 tasks were committed, though the plan said one commit per task. The work itself was correct: 10 tests passed and the production audit was clean. The stray files had to be removed by hand.

**Why it matters:** approved commands carry no working directory, so the same command means different things depending on where the shell happens to be. The approval says "npm install" but not *where*.

**Suggestion:** approval should bind each command to a directory (`server/ $ npm install ...`). Show that directory in the approval card, and block installs outside it.

## 07: Auto task-commits are off by one and sweep in unrelated files (Phase 4, 2026-12-11)

**What happened.** In Phase 4, CodeZero made a commit each time a task was marked complete: four commits for five tasks. Each commit holds the files of the *next* task, not the one in its title. For example, "Dependency service" (a2a5182) holds the service-layer changes, and "Controllers and routes" (54d3ab3) holds `dependencies.test.js`. Two files written by another tool in the same working tree (`PRODUCT.md` and `.impeccable/surfaces/client-src-app-jsx.md`) were swept into these commits because the commit stages everything, not just the task's files.

**Why it matters.** Commit history is how reviewers audit agent work. A commit whose title does not match its contents is worse than one big commit, because it misleads. Sweeping in unrelated files means a user working in parallel with the agent (the normal case) gets their half-finished edits committed under the agent's name.

**CodeZero's own account.** Its chat summary noticed the mismatch and listed it in a table, but said it could not fix it ("git isn't an approved command in this plan").

**Suggested fix.** Commit at task completion with only the paths that task touched (`git add -- <paths>`), and snapshot the paths before the next task starts. Show the per-task file list in the Tasks panel so the user can check it.

**Evidence.** `git show --stat 041d801 a2a5182 f824f61 54d3ab3` in CodexManvik/frigga_sde; screenshot of the CodeZero summary table.

## 08: Phase 7 client written against the wrong major version of its main library (2026-12-11)

**What happened.** CodeZero's plan installed `@xyflow/react` without pinning a version, so npm resolved 13.1.0. The code it then wrote used the v12 API: `colorMode`, the old default colour mode, and unitless `fitView` padding. The build passed and its curl checks passed, but in the browser:
- the map canvas rendered near-black on any machine set to dark mode (v13 follows the OS theme unless `forceColorMode` is set);
- the graph was cropped, because in v13 `padding: 0.12` means 0.12 pixels.

**Why it matters.** The plan's verification (build plus curl) could not see either failure, and CodeZero said so honestly ("I cannot click through the pages"). Still, the plan installs "latest" and writes from memory, with no step that checks the installed version's API.

**Suggested fix.** When a plan adds a dependency, either pin the version the agent knows or read the installed package's changelog or types before writing against it. Add a browser smoke check (screenshot plus console errors) to the verification of any UI plan.

## 09: Dev server left running after the plan finished (2026-12-11)

CodeZero started `npm --prefix client run dev` for its verification and left it running on port 5173 after the plan completed. The next `npm run dev` failed with the port taken, and the stale server kept serving until it was killed by hand. Plans that start long-running processes should stop them in their last step, or list them in the completion summary.

## 10: Chat is dead on Windows when VS Code starts from Git Bash, and the banner blames the wrong thing (2026-12-11)

**What happened.** VS Code was launched with `code <folder>` from Git Bash. Code0 opened and indexed both repos fine. But Chat showed: "CodeZero's tools are not connected, so nothing will be sent… That usually means a Claude Code too old to report its MCP servers — update it and reload the window." Retry did nothing.

**Real cause (from the CodeZero output log).** `Claude Code native binary not found at /c/Users/manvi/.local/bin/claude`. Code0 resolved the binary through the inherited Git Bash PATH. It got an MSYS-style path, which a Windows process can't open, and it also dropped the `.exe` (the file is `C:\Users\manvi\.local\bin\claude.exe`). Claude Code 2.1.332 was not too old. The same version worked the day before when VS Code was started from the Start menu. Relaunching VS Code normally fixed it.

**Why it matters.**
- The banner gives a confident, wrong fix ("update Claude Code"). A user who follows it changes nothing and concludes the product is broken.
- Git Bash is a common default shell for Windows developers.
- The correct cause was already in the log. The banner and the log disagree.

**Suggested fix.**
- Normalise MSYS/Cygwin paths (`/c/...` → `C:\...`) and try `.exe` on Windows.
- When the probe fails, show the probe's actual error, not a guessed cause.
- Offer a "Set Claude Code path" action. The SDK already supports `pathToClaudeCodeExecutable`.

**Evidence.** [10_banner.jpg](10_banner.jpg), [10_codezero_log.txt](10_codezero_log.txt). Extension 2.3.0+48 (ba85fc0), Windows 11.

## 11: Functions traces imports, not calls, so a microservice "feature" shows none of its services (2026-12-11, exploration)

**Repo.** GoogleCloudPlatform/microservices-demo @ cd7185d (Online Boutique: 11 services, 5 languages, gRPC).

**What happened.** Functions listed "11 FEATURES · ASP.NET". The repo is Go, C#, Node, Python and Java, and only cartservice is ASP.NET. The "features" were folders (`.`, `src`, `src/cartservice`, …). Selecting `src/checkoutservice` automatically started an agent run on Claude. It renamed the feature "Order Checkout Orchestration: Places orders by coordinating…" and used about 1.8k tokens, without being asked. The trace it drew was `main.go → money.go → demo.pb.go`.

**Checked against the code.** `PlaceOrder` (checkoutservice/main.go:230) has 8 gRPC call sites (9 calls per order, since `convertCurrency` runs from two places) to **6 services**: cart :325/:333, productcatalog :344, currency :360, shipping :314/:387, payment :370, email :380. **The trace shows 0 of 6.** The agent's own name for the feature ("coordinating…") describes exactly the edges the trace leaves out.

**Why it matters.** Code0's pitch is understanding how a request moves through a system. In a microservice repo the important edges are RPCs, not imports. A trace that stops at the generated stub (`demo.pb.go`) answers "which files", not "which services". That's the question a developer is actually asking.

**Suggested fix.** Resolve gRPC client constructors (`pb.NewXServiceClient(...).Method`) to the service that implements `rpc Method` in the `.proto`, and draw that as a call edge with file:line. Label stacks per folder, not per repo.

**Evidence.** [11_functions_checkout_trace.jpg](11_functions_checkout_trace.jpg)

## 12: Graph finds "no service-to-service edges" in a service mesh (2026-12-11, exploration)

**What happened.** The Graph tab, with both indexed repos, showed 29 nodes and 37 edges, "13 unconnected hidden", and "**no service-to-service edges found**, so repositories appear as separate clusters". In Online Boutique the only edges drawn were each service to its own `genproto` folder. "Verify inferred edges" showed nothing visible after about 10 s (I didn't confirm whether it runs in the background).

**Checked against the code.** There are 16 real service-to-service edges: 14 gRPC (frontend dials 7 services, frontend/main.go:141–147; checkout calls 6; recommendation → productcatalog, recommendation_server.py:73) and 2 HTTP (frontend → shoppingassistant, loadgenerator → frontend). The status line suggests Graph treats each repository as one service, so this monorepo collapses into one cluster. The address wiring is explicit in `kubernetes-manifests/*.yaml` (`CURRENCY_SERVICE_ADDR` etc.), and the contracts are all in one file, `protos/demo.proto`. One edge between application services is plain HTTP, frontend → shoppingassistant (handlers.go:464), so no proto-based method would find it.

**Same gap on ServiceMap.** The React client's `fetch('/api/…')` calls to the Express server don't appear as an edge either.

**Why it matters.** This is the cross-service view that justifies an org-wide index. Its absence is the gap the Blast Radius PRD builds on: we measured 0 detected out of 16 real edges.

**Evidence.** [12_graph_no_service_edges.jpg](12_graph_no_service_edges.jpg)

## Confirmed in the product (2026-12-11)

- AI Provider picker: Claude, Codex, Copilot, Cursor, OpenRouter, plus "Locate a CLI…" ([provider_picker.jpg](provider_picker.jpg)). The marketplace listing is right; the README's "Claude Code only" is stale.
- Organisation tier shown in the log: "free". Version 2.3.0+48.
- Indexing a public clone worked with no fork: 277 files and 2074 symbols in about 1 s, uploaded to the team graph.

## 13: Tasks panel mixes repos, names tasks after the chat, and shows agent-only instructions to the user (2026-12-11, exploration)

**What happened.** After a plan for a one-line fix in microservices-demo:
- In Tasks → Your work, the waiting task was titled "**Overview of Online Boutique microservices architecture**". That's the chat session's title from the first question, not the plan ("Pass the request context to CurrencyService.Convert").
- Below it were five identical rows, "Phase 1 server skeleton from spec", from a *different* repo (frigga_sde), with no repo label. You can't tell them apart or see which repo each belongs to.
- The chat showed tool output meant for the agent: "After approval do not call code0_tasks_create — the tree is already there. If you are asked to break the plan down, call code0_work_status…"

**Why it matters.** Tasks are pitched as shared at org level. In a team view, tasks named after chat sessions, with no repo label, don't work as a shared work log. Showing internal tool instructions erodes trust in a product whose selling point is control.

**Suggested fix.** Title tasks from the plan's H1, show the repo on each row, disambiguate same-named tasks (number or date), and hide tool-protocol text from the transcript.

**Evidence.** [13_tasks_panel.jpg](13_tasks_panel.jpg)

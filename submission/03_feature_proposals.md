# 3. Feature proposals

I chose three proposals, one from each horizon of the roadmap. Each one bundles opportunities that fail together and should ship together.

| | Proposal | Bundles | Why it's one of the three strongest |
|---|---|---|---|
| A | First run that reaches value | #2, #3, #4, #12 | Every user hits it; four first-run failures plus a misleading diagnosis |
| B | Service-aware blast radius (**PRD in Section 4**) | #9, #11, #16 | The biggest gap between what Code0's agent knows and what the product shows; it builds on the plan gate, which is Code0's moat |
| C | Exact execution | #5, #6, #7, #14 | Makes the gate's core promise true by construction |

---

## Proposal A: First run that reaches value

### Problem statement
A developer who installs Code0 hits several separate failures before getting a single useful answer. In my case it was four, then a fifth on day 2: sign-up routed into Vörr's AWS key form (F01); a silent sign-in loop (F02); "please run /login" where `/login` doesn't exist (F03); repo requirements revealed one at a time (F04); and a banner blaming an "old" Claude Code when the real cause was an unresolvable path that the log already named (F10). For a B2B tool the first user is usually the internal champion. If the champion stalls, the organisation never sees Code0.

### Target users
- **Evaluators and champions:** developers trying Code0 for the first time, often on a personal machine.
- **Windows developers using Git Bash:** a common setup that F10 breaks.

### Proposed solution
1. **Code0 sign-up path.** A sign-up started from the extension goes to "create org → connect repo". Vörr's cloud step is offered later as optional, and SSM is unticked by default.
2. **Preflight panel** shown when Code0 opens. It runs every check together and gives each one a fix button:
   - Frigga entitlement;
   - Claude CLI found, with its resolved path (MSYS `/c/…` paths normalised and `.exe` tried on Windows);
   - CLI signed in (`claude auth status`), with a fix that opens a terminal running `claude auth login`;
   - git repository, remote, pushed.
3. **True diagnostics.** When the agent probe fails, show the probe's actual error ("Claude Code not found at …"), with "Locate a CLI…" and "Copy diagnostics" buttons. Never show a guessed cause.
4. **Sign-in fallback.** A visible "Waiting for browser…" state, a timeout, and a device-code option.
5. **Ask before spending.** Functions doesn't start agent runs on click. A "Name features (~2k tokens)" button replaces the silent run.

### User workflow
Install → Code0 opens → Preflight shows 4 checks (3 green, 1 amber: "Claude Code isn't signed in") → click **Fix** (a terminal opens with `claude auth login`) → all green → the first chat answer arrives.

### Expected benefits
- Install → first answered question rises sharply. I'd set a target of 60% and measure the baseline first.
- Fewer support threads that start "Code0 doesn't work".
- Champions can demo Code0 on day one.

### Technical considerations and dependencies
- The checks use existing signals: the CodeZero output log already records the probe error, the auth state and the repo discovery.
- Path resolution is local, and needs a Windows test matrix: PowerShell, cmd, Git Bash, WSL.
- The sign-up change needs the Frigga web app team. The Vörr step becomes a separate, optional flow.
- Effort: about 6.5 person-weeks across the extension and the web app (the RICE efforts of #2, #3, #4 and #12).

---

## Proposal B: Service-aware blast radius

*(Summary. The full PRD is in Section 4.)*

### Problem statement
Code0's agent can explain exactly how services depend on each other. In my exploration it named all 9 of checkout's downstream calls, in order, with 38 correct citations. But Graph found **0 of 16** service edges, and the checkout trace in Functions showed **0 of 6** downstream services. So nothing the agent works out is kept, the structural views can't answer "what does this touch?", and the plan approval card shows *what will run* but never *what else is affected*.

### Target users
- **Reviewers and tech leads** approving agent plans and PRs.
- **Developers new to a system.**
- **Platform and SRE teams** who need impact across services.

### Proposed solution
1. **Edges from code**: gRPC clients resolved against the `.proto` that implements the method; HTTP clients matched to routes; `*_SERVICE_ADDR` wiring from manifests. Each edge carries file:line evidence.
2. **Keep verified findings**: when the agent cites a cross-service call, the user can pin it to the graph. Pinned edges are labelled "agent-found, verified by [person]".
3. **Blast radius at plan approval**: the approval card lists the services and files the plan affects, by hop distance, with evidence.
4. **On pull requests**: the same summary as a PR comment, for reviewers who never installed Code0.

### User workflow
A reviewer opens a plan's approval card → it reads "Affects 2 services: checkout, frontend · 1 hop" → they expand the impact panel and click an edge's evidence (`main.go:360`) → they approve. The PR then opens with the same summary as a comment, for reviewers who don't use Code0.

### Expected benefits
- Impact answers in under 2 seconds with no tokens, instead of about 40 seconds and 5k tokens per question.
- Safer approvals.
- PR comments carry Code0 to reviewers who don't use it, which turns a seat sale into an org sale.

### Technical considerations and dependencies
- Static resolution per language: Go, Java, Python, Node and C# all have standard gRPC codegen patterns.
- Precision risk on dynamic dispatch, which is why every edge has evidence and inferred edges are labelled.
- **Feasibility is demonstrated, not assumed:** a prototype, [callmap](https://github.com/CodexManvik/callmap), finds all 16 Online Boutique edges with file:line evidence and no extra application edge. See the PRD, Section 11.
- PR comments need a GitHub/GitLab app: a new permission surface.
- **Dependencies:** the existing index service and its per-language parsers; the plan-gate data model (declared files and commands); deployable-unit detection for monorepos; a GitHub app for PR comments; design partners among Frigga's DevOps customers.

---

## Proposal C: Exact execution

### Problem statement
The plan gate promises that approval opens exactly the commands the plan declared. In practice:
- commands carry no working directory, so the same approved `npm install` meant different things depending on where the shell was (F05, F06);
- task commits were off by one and swept in other tools' files (F07);
- a dev server was left running (F09);
- the Tasks list named a task after the chat and mixed repos with no labels (F13).

In P6 the agent avoided the directory problem by writing `go -C src/checkoutservice`, but that came from the agent's own care, not from the product.

### Target users
- **Developers using Planned or Coffee mode**, who leave the agent running.
- **Security-minded buyers and leads**, who audit what agents did.

### Proposed solution
1. **Directory-bound commands.** Each declared command is stored as `(cwd, argv)`. The approval card shows `src/checkoutservice $ go build ./...`, and running anything else, anywhere else, needs a new approval.
2. **Task-scoped commits.** Code0 snapshots the paths each task touches and commits only those (`git add -- <paths>`). The Tasks panel shows each task's file list and its commit hash.
3. **Plan-vs-actual report** at the end: commands run vs declared, files changed vs planned, processes still running. Cleanup offers to stop the ones the plan started.
4. **Tasks hygiene.** Titles come from the plan's heading, each row shows its repo, and tool-protocol text is hidden from the transcript.

### User workflow
Approve the plan (the card shows directories) → the agent runs; a command outside the declared directory pauses for re-approval → each task completes with its own commit and file list → the report shows "4/4 commands as declared, 9 files as planned, 1 process stopped".

### Expected benefits
- "Approved means exactly this" becomes true by construction.
- Commit history becomes auditable.
- It gives security reviewers a concrete control to point to.

### Technical considerations and dependencies
- The approval model already declares commands; this adds the `cwd` field and enforces it at the spawn point.
- Path tracking can use the agent's own file-write events instead of a diff, so it ignores edits by other tools.
- Process tracking: record the PIDs of commands the plan starts.
- Effort: about 10 person-weeks (#5, #6, #7 and #14). No external dependencies.

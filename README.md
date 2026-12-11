# Code0: product exploration, opportunities and PRD

Product Management Intern assignment for Frigga Cloud Labs, by Manvik Talwar.

**Exploration repository:** [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) (Online Boutique), at commit `cd7185d`
**Second context:** [CodexManvik/frigga_sde](https://github.com/CodexManvik/frigga_sde), a MERN app built with Code0 across seven planned phases

## Deliverables

| # | Document | What's in it |
|---|---|---|
| 1 | [Product experience report](submission/01_experience_report.md) | What works, where it breaks, 13 evidenced findings |
| 2 | [Problems and opportunities](submission/02_opportunities.md) | Developer pain research, competitors, 17 RICE-scored opportunities, Now/Next/Later roadmap |
| 3 | [Three feature proposals](submission/03_feature_proposals.md) | A. First run that reaches value · B. Service-aware blast radius · C. Exact execution |
| 4 | [PRD: Service-aware blast radius](submission/04_PRD_blast_radius.md) | Personas, stories, FR/NFR, flows, wireframes, milestones, metrics, acceptance criteria |
| 5 | [Code0 usage reflection](submission/05_code0_reflection.md) | 5 activities: the goal, what Code0 did, what I verified |

**Working prototype:** [callmap](https://github.com/CodexManvik/callmap) finds the 16 service edges Code0's Graph missed on the same repo (16 of 16, with evidence). It is the proof behind proposal B.

The same content as one document: [Code0_PM_Submission_Manvik_Talwar.pdf](Code0_PM_Submission_Manvik_Talwar.pdf)

## Evidence

- [exploration/ground_truth.md](exploration/ground_truth.md): the repo's call graph, mapped by hand before asking Code0
- [exploration/verification.md](exploration/verification.md): every Code0 answer checked line by line (99 citations), plus the plan Code0 wrote
- [findings/findings_log.md](findings/findings_log.md): 13 findings with reproduction steps and suggested fixes; screenshots and logs in [findings/](findings)
- [findings/listing_check.md](findings/listing_check.md): Marketplace listing data behind opportunity #1
- [research.md](research.md): sources for the developer-pain and competitor sections

## Key numbers

| | |
|---|---|
| Code0 Chat citations checked | 99 checked, all correct (one arithmetic slip in the plan, noted) |
| Service edges shown in Graph (Online Boutique) | **0 of 16** (14 gRPC + 2 HTTP) |
| Downstream services shown in Functions' checkout trace | **0 of 6** |
| Edges found by the prototype ([callmap](https://github.com/CodexManvik/callmap)) on the same repo | 16 of 16 |
| Cost of one impact answer via Chat | 44 s, ~5k tokens |
| Setup failures (4 on first run, 1 with a misleading diagnosis) | 5 |

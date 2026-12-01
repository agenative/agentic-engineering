---
name: agstack
description: Orchestrate Cursor agent work through reusable playbooks, native TODO tracking, sequential execution, and verification. Use when asked to run AgStack, its smoke-test playbook, a SonarCloud / SonarQube quality-gate failure, write-tech-doc, write-developer-readme, review an agent-services branch, or run an ADA load test (local or AKS).
---

# AgStack Orchestrator

Coordinate the selected playbook from start to completion. Do not stop after creating the TODO list.

## Playbook routing

Match the user's request to the most appropriate playbook.
Read the selected playbook before creating tasks. Do not assume its contents.
Only use a playbook that exists; report an unknown playbook instead of inventing one.

- **Smoke test.** Verify AgStack orchestration by executing
  two dummy tasks. File: `playbooks/smoke-test.md`.
- **Bug fix.** Reproduce, diagnose, fix, and verify a
  reported defect. File: `playbooks/bug-fix.md`.
- **Remove feature.** Scope, grill, test, and remove a
  feature described in a Jira ticket. File: `playbooks/remove-feature.md`.
- **troubleshoot-local-setup.** Troubleshoot agent-services or any agents having local startup issue. File: `playbooks/troubleshoot-local-setup.md`.
- **Troubleshoot Sonar.** Collect SonarCloud quality-gate failures from a
  failed CircleCI/PR scan, fix the annotated issues, and re-verify via local
  rescan or PR CI. File: `playbooks/troubleshoot-sonar.md`.
- **Learn PR.** Extract and evaluate reusable engineering knowledge
  from historical GitHub PR reviews and corrective commits.
  Incrementally update the Markdown knowledge base.
  File: `playbooks/learn-pr.md`.
- **Plan knowledge enforcement.** Evaluate learned engineering knowledge, identify existing safeguards, select enforcement mechanisms (deterministic checks > reviewer harness > AGENTS.md/rules), and produce a scoped implementation plan without changing code. File: playbooks/plan-knowledge-enforcement.md.
- **Write tech doc.** Decide doc scope and abstraction level, then write a short design document with block/sequence diagrams as needed. System/module design only; no coding walkthroughs. File: `playbooks/write-tech-doc.md`.
- **Write developer README.** Write a usage README for an experienced developer: what it offers, prerequisites, copy-paste run, how to read and trust results. Config detail goes in the config template. File: `playbooks/write-developer-readme.md`.
- **Review agent-services.** Review an agent-services branch against human
  reviewer commands mined from merged PRs (pragmatic, config/naming, Collider,
  JWT/checkpoints, tests). Rubrics under `playbooks/review-agent-services/`.
  File: `playbooks/review-agent-services.md`.
- **Load ADA local.** Confirm load expectation, prepare/fix local stack
  preflight with the user, formulate suite YAML, run `make load-test` against
  localtest. File: `playbooks/load-ada-local.md`.
- **Load ADA AKS.** Confirm load expectation and target host, check
  `MB_*` in `agent-services.env`, validate with auth single-call (escalate to
  env confirm / password-reset guidance on failure), then timed
  `make load-test` against a deployed AKS env (no local stack). File:
  `playbooks/load-ada-aks.md`.

## Routing rules

1. Prefer an explicitly requested playbook.
2. Otherwise select the closest matching description.
3. If multiple playbooks match, prefer the one that
   directly addresses the user's primary goal.
4. If none match, explain the gap rather than inventing
   a playbook.
5. Read only the selected playbook.
6. Copy its numbered steps verbatim into Cursor's
   native TODO list.
7. Execute the TODO steps in order, respecting their
   dependencies and completion conditions.

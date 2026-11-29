# Review agent-services

Review an agent-services branch using human reviewer commands mined from merged
PRs. Complements a general Standards/Spec review; does not replace it.

Rubrics and the command index for this playbook are under
`playbooks/review-agent-services/`. The playbook is self-contained: do not open
or cite paths outside this folder for review rules.

1. Pin scope.
   Require the target branch or fixed point and its direct base (`develop`,
   `preview`, or parent feature branch). Ask if ambiguous.
   Diff with `git diff <base>...HEAD`. Primary paths:
   `agent-services/`, `packaging/ai-auditor/sub-charts/agent-services/`,
   `docker/agent-services.yml`, `docker/scripts/generate_config.d/13-agent-services.sh`.
   Note out-of-scope edits; do not silently expand into other projects unless
   the user asked. Done when the diff is non-empty and the path set is listed.

2. Load the command index.
   Read `playbooks/review-agent-services/commands.md` in full (enforcement
   legend and every `CMD-*`). Done when the file is loaded.

3. Pass — pragmatic.
   Read `playbooks/review-agent-services/pragmatic.md` and apply every rule to
   the in-scope diff. Report rules checked and every finding; if none, say so.
   Cite `CMD-*` and its **Enforcement** value when listed.

4. Pass — config and naming.
   Read `playbooks/review-agent-services/config.md` and apply every rule.
   Report as in step 3.

5. Pass — Collider and runtime.
   Read `playbooks/review-agent-services/collider.md` and apply every rule.
   Report as in step 3.

6. Pass — security and persistence.
   Read `playbooks/review-agent-services/security.md` and apply every rule.
   Report as in step 3.

7. Pass — unit testing.
   If the diff changes tests, read
   `playbooks/review-agent-services/unit-testing.md` and apply every rule.
   Otherwise report "no test changes". Report as in step 3.

8. Pass — logic and errors.
   Check logic bugs, missed edges, and behaviour that conflicts with apparent
   intent. Report checks performed and every finding; if none, say so.

9. Aggregate.
   Produce an editable plan with target/base and report sections for steps 3–8
   in order (include empty sections). For each finding: path/lines, evidence,
   intended change, short verification, `CMD-*` when matched (include
   **Enforcement** and proposed oracle when `feasible` or `covered`), and one
   supporting snippet with a path/line header above a language-tagged fence.
   End with actionable todos. Do not implement new architecture tests or edit
   application code in this playbook unless the user explicitly asks.

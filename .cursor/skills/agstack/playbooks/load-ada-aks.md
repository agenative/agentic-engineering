# Load ADA AKS

Run the Analysis Designer Agent load harness against a deployed AKS target (e.g. `ada-dev`). Harness docs: `agent-services/load/README.md`. Terms: `agent-services/GLOSSARY.md`. Do **not** run `make local` / `make run` for this playbook.

1. **Confirm load expectation (HITL — stop here).** Ask the user for concurrency and measure window. Offer the default: **concurrency 10, measure 5 min** (`suites/ada_aks_5_min.yaml`). Also accept a custom pair. Confirm the target UI origin (default `https://ada-dev.mindbridge.ai` unless they name another deployed host). Do not write a suite or start load until they confirm or explicitly accept the defaults.

2. **Credentials env check.** In `agent-services/agent-services.env`, check that `MB_USERNAME` and `MB_PASSWORD` are both non-empty (presence only — never print values). If either is missing: **HITL — stop here** and ask the user to set both to an **app-admin account on the confirmed host that can sign in with email + password** (Microsoft/Google SSO alone is not enough for the harness), then reply when ready. If both are present, continue without stopping — validation is the next gate, not “keys look set.”

3. **Formulate the suite YAML.** From `agent-services/`:
   - Default on ada-dev → use `suites/ada_aks_5_min.yaml` as-is.
   - Custom concurrency/window and/or host → copy `suites/suite.template.yaml` (or nearest `ada_aks_*.yaml`) to `suites/ada_aks_<intent>.yaml`. Set `concurrency`, `timing.measure_sec` (minutes × 60), `case: ada_load_tra`, `target.ui_base_url` to the confirmed host, `verify_ssl: true`. Omit `max_runs_per_slot` for continuous load. Show the user the chosen `CONFIG=` path and key fields; adjust if they object.

4. **Preflight loop.** From `agent-services/`: `make load-preflight CONFIG=suites/<suite>.yaml`. Fix every hard `FAIL` with the user and re-run until green. A **warn** that feature flags are skipped on non-local tenants is expected when ADA already works in the browser on that host — do not treat it as blocking. Preflight only checks that cred keys exist; it does not prove IdP login works.

5. **Auth single-call gate (validate env creds).** Always run `make load-test CONFIG=suites/ada_aks_single_call.yaml` (or the same host with `max_runs_per_slot: 1`) before the timed suite. Success = IdP password login + one ADA session work; continue. On OAuth / login failure, escalate in order — do not start the timed suite:
   1. **HITL — confirm env keys.** Tell the user login failed against the confirmed host. Ask them to check that `MB_USERNAME` / `MB_PASSWORD` in `agent-services.env` are the intended app-admin for **this** tenant (not `localtest` / another env). They update the file themselves; never paste passwords into chat. Re-run this gate after they confirm.
   2. **If they say the keys are already correct and the gate still fails — password reset guidance.** Explain that the harness needs a **password** app-admin login; **SSO will not work**. Guide them to establish one: open the confirmed UI origin in a browser → on the MindBridge IdP sign-in page, do **not** use Microsoft/Google SSO → choose **Forgot password?** → enter the `MB_USERNAME` email → complete the reset from the email link → put the new password in `MB_PASSWORD` in `agent-services.env` → reply when ready. Re-run this gate.
   Skip this gate only if the user explicitly says these same env keys already succeeded on this host in a recent load run.

6. **Start the load test.** `make load-test CONFIG=suites/<suite>.yaml` (outside the sandbox). Keep the user informed while it runs (target URL, suite name, concurrency, measure window).

7. **Report.** When finished, give the printed `load/out/<run-id>/` path and summarize `report.md` (Workflows/min, Fail %, concurrency). For AKS, Mongo spot-check from the README is usually unavailable from the laptop — trust the report’s session list only as far as product UI / ops access allows; do not invent cluster queries.

# Load ADA local

Run the Analysis Designer Agent load harness against the local stack (`localtest`). Harness docs: `agent-services/load/README.md`. Terms: `agent-services/GLOSSARY.md`.

1. **Confirm load expectation (HITL — stop here).** Ask the user for concurrency and measure window. Offer the default: **concurrency 10, measure 5 min** (`suites/ada_local_5_min.yaml`). Also accept a custom pair (e.g. concurrency 4 for 1 min). Do not write a suite or start the stack until they confirm or explicitly accept the default.

2. **Formulate the suite YAML.** From `agent-services/`:
   - Default → use `suites/ada_local_5_min.yaml` as-is.
   - Custom → copy `suites/suite.template.yaml` (or nearest `ada_local_*.yaml`) to `suites/ada_local_<intent>.yaml` (name by intent, e.g. `ada_local_10_min_c20`). Set `concurrency`, `timing.measure_sec` (minutes × 60), `case: ada_load_tra`, `target.ui_base_url: https://localtest.mindbridge.ai`, `verify_ssl: false`. Omit `max_runs_per_slot` for continuous load. Show the user the chosen `CONFIG=` path and key fields; adjust if they object.

3. **Credentials.** Ensure `MB_USERNAME` / `MB_PASSWORD` exist in `agent-services/agent-services.env` (or the env). Read them from `.localenv/credentials` / that env file yourself. Never ask the user to paste secrets into chat.

4. **Prepare the local environment (HITL).** Prefer a warm stack that already runs ADA in the browser (workspace `agent-services/AGENTS.md` — Local ADA run through the frontend; harness notes in `agent-services/load/README.md`). Request full permissions for Docker/`make`. Do **not** drive `make local` non-interactively from the agent. When `az login`, wipe prompts, or init email appear, ask the user to finish them in their own terminal, then continue. Typical bring-up when cold: `make local` → `make seed-collider-workflow` → `JOB_POLLER_ENABLED=true make run` → `make run-agent-tools`.

5. **Preflight loop.** From `agent-services/`: `make load-preflight CONFIG=suites/<suite>.yaml`. Every `FAIL` line prints a fix — apply it with the user, re-run preflight, and keep engaging until all hard checks are green. Do not start load against a failing preflight. Expected non-local flag skips do not apply here.

6. **Optional single-call gate.** If the stack was just brought up or the user wants an e2e check first: `make load-test CONFIG=suites/ada_local_single_call.yaml`. Fix failures with the user before the timed suite.

7. **Start the load test.** `make load-test CONFIG=suites/<suite>.yaml` (outside the sandbox). Keep the user informed while it runs (suite name, concurrency, measure window, that preflight already passed).

8. **Report.** When finished, give the printed `load/out/<run-id>/` path, summarize `report.md` (Workflows/min, Fail %, concurrency), and point at the README validate checklist if they want Mongo spot-checks. Do not recompute rates by hand.

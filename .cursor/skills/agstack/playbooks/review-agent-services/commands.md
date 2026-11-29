# Review command index

Disclosed reference for the AgStack playbook
`playbooks/review-agent-services.md`. Each id is a human reviewer command mined
from merged agent-services-related PRs. Rubrics cite these ids so a finding can
be traced back to the original ask. Each command belongs to **exactly one**
rubric; do not re-check it under another pass.

**Enforcement** (`covered` | `feasible` | `partial` | `judgment`) says whether the
command can fail before push via architecture/unit tests:

| Value | Meaning |
|-------|---------|
| `covered` | Already fails in CI / equivalent unit coverage |
| `feasible` | Clear red/green oracle; candidate for a new architecture or focused unit test (needs approval before implement) |
| `partial` | Narrow slice can be asserted; rest stays playbook judgment |
| `judgment` | No reliable pre-push oracle; playbook only |

When a finding matches `feasible` or `covered`, cite the Enforcement value and
(if `feasible`) the proposed oracle so authors know CI could own it. Do not
implement new architecture tests in a review run unless the user explicitly asks.

Corpus: human inline/review comments on merged PRs including #19454, #19728,
#20159, #20423, #20639, #20661, #20733, #20848, #20903, #20913, #20935, #20942,
#20954, #21027, #21061, #21120, #21121, #21133, #21175 (bots excluded).

## Pragmatic

### CMD-DEFENSIVE-01 — drop guards the contract already satisfies
- **Command:** Remove defensive null/empty checks when upstream guarantees the value.
- **Said as:** “I don't think you need these defensive checks… guaranteed we'll set a safe SQL name” (@EduardoSilvaMb, #20159); “Can `findById` ever return null… drop the `analysis == null` check” (@ALukasMB, #21120); “if `uiConfig` is null we have worse problems… drop the null check” (@EduardoSilvaMb, #20733).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `judgment` — needs upstream contract knowledge; null-check bans thrash

### CMD-DEFENSIVE-02 — no redundant reshape helpers
- **Command:** Do not copy/stringify maps that `response.json()` already shaped.
- **Said as:** “Do we need `_string_key_map`… keys should already be strings” (@ALukasMB, #21121).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `judgment`

### CMD-DEFENSIVE-03 — invariant on the owning type
- **Command:** Normalize once on the model (compact constructor) instead of scattered helpers.
- **Said as:** “normalize `details` in a compact constructor… drop `normalizeDetails`” (@ALukasMB, #21120).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `judgment`

### CMD-DEAD-01 — delete unused params and unreachable helpers
- **Command:** Remove unused parameters and helpers that cannot fire. Dead Collider stage bindings are CMD-COL-03, not this rule.
- **Said as:** “Maybe `temperature` isn't needed” (@ms1111, #20913); “This might not be needed” cancel path (@ms1111, #20848).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `partial` — factory can drop unused kwargs for reasoning models; caller need stays judgment

### CMD-COMMENT-01 — name the consumer, not a caller pointer
- **Command:** Docstrings must name the real consumer/invariant, not “a downstream consumer” or a single caller.
- **Said as:** “Should not point to a caller in comments”; “refers to a downstream consumer without naming it” (@ALukasMB, #21027).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `judgment`

### CMD-OWN-01 — fix in the owning layer
- **Command:** Prefer fixing Analysis Designer / platform behaviour over agent-services-only juggling in Java on ADA’s behalf.
- **Said as:** “would it be good if we avoid applying fixes on behalf of agent-services” (@EduardoSilvaMb, #20733).
- **Rubric:** [pragmatic.md](pragmatic.md)
- **Enforcement:** `judgment`

## Config and naming

### CMD-CFG-01 — Settings baseline, Helm production
- **Command:** Defaults in Settings + Helm values; templates map them.
- **Said as:** AGENTS.md Good Practises; reinforced when reviewing values.yaml model defaults (#20661).
- **Rubric:** [config.md](config.md)
- **Enforcement:** `partial` — Settings adoption scans exist; Helm/docker delta correctness stays judgment

### CMD-CFG-02 — docker/env only deltas; trim alien comments
- **Command:** Compose/env carry overrides only; drop comments about absent “remote DSN” style concepts.
- **Said as:** “This is agentspeak, can probably trim it down… talking about things that aren't here” (@ms1111, #20639).
- **Rubric:** [config.md](config.md)
- **Enforcement:** `partial`

### CMD-CFG-03 — code defaults over regenerate-only keys
- **Command:** Prefer Settings defaults so generate_config need not re-emit stable keys.
- **Said as:** “Could potentially set these as defaults in the code so they don't need to be (re)generated” (@ms1111, #20942).
- **Rubric:** [config.md](config.md)
- **Enforcement:** `partial`

### CMD-CFG-04 — module-level Settings singleton
- **Command:** Instantiate Settings at import; do not reload per call / LRU-wrap.
- **Said as:** “we usually just load the settings at the module level… `example_settings = ExampleSettings()`” (@ms1111, #19454).
- **Rubric:** [config.md](config.md)
- **Enforcement:** `covered` — JWT verification settings cached; optional arch scan for other hot-path constructions

### CMD-NAME-01 — mirror three siblings
- **Command:** Copy format from three existing peers before naming DBs, collections, endpoints, workflows.
- **Said as:** “Could we call it `agent-services-checkpoints`… other database names… use hyphens” (@ms1111, #20942); “all the data we send over the wire should be in snake case” (@EduardoSilvaMb, #20159); “include a session identifier to this url path” (@EduardoSilvaMb, #20159).
- **Rubric:** [config.md](config.md)
- **Enforcement:** `judgment` — “three siblings” is precedent judgment

## Collider and runtime

### CMD-COL-03 — no dead stage bindings
- **Command:** Remove parsers / `next_stage` bindings for stages that never receive turns.
- **Said as:** “never get a turn for `done` on ada… dead code” (@EduardoSilvaMb, #20159).
- **Rubric:** [collider.md](collider.md)
- **Enforcement:** `judgment`

### CMD-COL-04 — run flags on the job, not always the session
- **Command:** Pass prepare-only (and similar) via Collider job data when persistence on the session entity is unnecessary.
- **Said as:** “bubble up via calls/collider job and not persist it along with the ADA session entity” (@EduardoSilvaMb, #20140).
- **Rubric:** [collider.md](collider.md)
- **Enforcement:** `judgment` — primary control is Java Collider job manager

### CMD-COL-05 — coarse cancel polling
- **Command:** Do not hit Collider report_progress per LLM call; minutes-scale is fine.
- **Said as:** “I don't think we should be calling the cancellation check… this often”; “only check the collider every 10 min” (@ms1111, #20848).
- **Rubric:** [collider.md](collider.md)
- **Enforcement:** `partial` — heuristic call-site frequency only; correct cancel interval policy stays judgment

### CMD-COL-06 — complete on cancel when required
- **Command:** Without auto_complete, still complete/fail so cancel does not stall the stage.
- **Said as:** “if it's not set, you might still have to call `complete()`… job will stuck… until it times out” (@ms1111, #20848).
- **Rubric:** [collider.md](collider.md)
- **Enforcement:** `partial` — agent-specific cancel unit tests; general design stays judgment

### CMD-COL-07 — cancel propagation is explicit product work
- **Command:** Leaving Python running after cancel may be OK short-term; stopping LLM mid-run is a tracked follow-up.
- **Said as:** “propagate the cancellation signal to the Python runner… Can be a separate ticket” (@Reza-Ghz, #20848).
- **Rubric:** [collider.md](collider.md)
- **Enforcement:** `judgment`

## Security and persistence

### CMD-JWT-03 — no bearer in checkpointed state
- **Command:** Tokens stay in runtime context, never ADAState.
- **Said as:** AGENTS.md Internal JWTs (session design).
- **Rubric:** [security.md](security.md)
- **Enforcement:** `judgment` — state-schema + runtime-context; brittle as AST ban

### CMD-CKPT-01 — large samples in blobs, not checkpoints
- **Command:** Do not checkpoint CSV/sample row payloads.
- **Said as:** “keep the CSV rows in a blob… When they're in the database they tend to drive a lot of oplog” (@ms1111, #20942); “Does this sample data needs to be part of the checkpoint?” (@tarzzz-mb, #20942).
- **Rubric:** [security.md](security.md)
- **Enforcement:** `judgment`

### CMD-CKPT-02 — tenant cleanup awareness
- **Command:** Know whether checkpoints are tenant-keyed and how tenant drop deletes them.
- **Said as:** “Does the checkpointer schema have the notion of a tenant ID?… delete rows when dropping a tenant” (@ms1111, #20942).
- **Rubric:** [security.md](security.md)
- **Enforcement:** `judgment`

### CMD-EXC-01 — narrow exception types
- **Command:** Catch the narrowest type the callee raises; broad handlers need approval.
- **Said as:** Workspace agent-services convention; “I don't think we should do this double catch-all… Only catch `AnalysisConfigException`” (@EduardoSilvaMb, #20903).
- **Rubric:** [security.md](security.md)
- **Enforcement:** `partial` — allowlisted ban is noisy; compensatory cleanup often Java/OOS

### CMD-EXC-02 — one purposeful catch
- **Command:** Avoid nested catch-alls that hide removal/cleanup bugs.
- **Said as:** Same #20903 thread as CMD-EXC-01.
- **Rubric:** [security.md](security.md)
- **Enforcement:** `partial`

## Unit testing

### CMD-TEST-01 — `make test` is the gate
- **Command:** Full ruff/ty/pytest via Makefile unless the user narrows scope.
- **Said as:** AGENTS.md Testing.
- **Rubric:** [unit-testing.md](unit-testing.md)
- **Enforcement:** `partial` — N/A as an architecture test; `make test` *is* the gate

### CMD-TEST-02 — public API, not private methods
- **Command:** Do not unit-test `_private` helpers directly.
- **Said as:** “Test should not be calling private method directly… higher level service happy path” (@ALukasMB, #21027).
- **Rubric:** [unit-testing.md](unit-testing.md)
- **Enforcement:** `judgment`

### CMD-TEST-03 — avoid overkill parameterization
- **Command:** One representative case beats matrices of impossible product combos.
- **Said as:** “Might be overkill to have the 3 parameterized tests… just use one value” (@ms1111, #20809).
- **Rubric:** [unit-testing.md](unit-testing.md)
- **Enforcement:** `judgment`

### CMD-TEST-04 — max 7-word test names
- **Command:** Short behaviour labels, ≤7 words.
- **Said as:** “shorten this test name… 7-word naming guideline” (@ALukasMB, #21121, #21061).
- **Rubric:** [unit-testing.md](unit-testing.md)
- **Enforcement:** `judgment`

### CMD-TEST-05 — skip tautological settings/constant asserts
- **Command:** Do not unit-test Pydantic defaults as literals or assert constant==constant.
- **Said as:** Learned from #20844 / #20312 testing hygiene.
- **Rubric:** [unit-testing.md](unit-testing.md)
- **Enforcement:** `judgment` — guidance only; brittle as a hard lint

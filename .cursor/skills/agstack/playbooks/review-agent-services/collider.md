# Rubric: Collider and runtime (agent-services)

Owns Collider job binding, cancel/progress, and stage wiring. Command ids:
`playbooks/review-agent-services/commands.md`.

## Job binding

- Drop dead `next_stage` / stage parsers for stages ADA never receives
  (`CMD-COL-03`). Unused non-stage helpers are `CMD-DEAD-01` in
  [pragmatic.md](pragmatic.md).
- Flags that only steer one Collider run (e.g. prepare-only) belong on the job
  payload, not necessarily on the persisted session entity (`CMD-COL-04`).

## Cancel and progress

- Do not call Collider `report_progress` on every LLM call. Check an internal
  flag cheaply; poll Collider on a coarse interval (minutes, not per-request)
  (`CMD-COL-05`).
- On cancel without `auto_complete`, still `complete()` or report failure so
  the job does not sit until timeout (`CMD-COL-06`).
- Cancellation that leaves partial results should be intentional and visible to
  users; propagating cancel into the Python runner can be a follow-up ticket
  (`CMD-COL-07`).

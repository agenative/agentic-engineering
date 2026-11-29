# Rubric: pragmatic (agent-services)

Prefer the direct call the types and callees already allow. Command ids:
`playbooks/review-agent-services/commands.md`. Owns defensive sugar, unused
params/helpers, comments, and ownership. Collider stage bindings belong in
[collider.md](collider.md).

## Defensive sugar

- Do not add null/empty/`isinstance` guards that prevent no real problem when the
  callee or upstream contract already guarantees the value (`CMD-DEFENSIVE-01`).
- Drop redundant copies or key-stringify helpers when JSON/`response.json()`
  already yields the needed shape (`CMD-DEFENSIVE-02`).
- Prefer one invariant at the owning type (compact constructor / model validator)
  over scattered normalize helpers (`CMD-DEFENSIVE-03`).

## Dead and speculative code

- Delete unused parameters, overloads, and helpers that cannot fire
  (`CMD-DEAD-01`). Dead Collider stage parsers are `CMD-COL-03`.

## Ownership and comments

- Do not point comments at a single caller; name the consumer or state the
  invariant (`CMD-COMMENT-01`).
- Prefer fixing types/behaviour in the owning service over applying
  agent-services-only workarounds in platform-services on its behalf
  (`CMD-OWN-01`).

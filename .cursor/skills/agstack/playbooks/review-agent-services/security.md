# Rubric: security and persistence (agent-services)

Owns checkpoint payload/tenant hygiene and exception catching. Command ids:
`playbooks/review-agent-services/commands.md`.

## Internal JWTs

- Never store bearer tokens in LangGraph/`ADAState` (checkpoint replay after
  expiry). Carry them in runtime context only (`CMD-JWT-03`).

## Checkpoints

- Do not checkpoint large CSV/sample tables; keep them in blob storage and load
  on demand to avoid Mongo oplog/WAL blowups (`CMD-CKPT-01`).
- Ask whether checkpoint docs are tenant-scoped and how tenant drop cleans them
  (`CMD-CKPT-02`).

## Exceptions

Catch the narrowest type the callee raises; read its source. Broad
`except Exception` / `BaseException`, `noqa: BLE001`, and `NOSONAR` on handlers
need explicit approval in-chat (`CMD-EXC-01`). Prefer one purposeful catch over
nested catch-alls that hide bugs (`CMD-EXC-02`).

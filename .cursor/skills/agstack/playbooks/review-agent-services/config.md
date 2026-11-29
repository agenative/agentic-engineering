# Rubric: config and naming (agent-services)

Owns Settings layering and persistent/public naming. Command ids:
`playbooks/review-agent-services/commands.md`.

## Settings layering

- Baseline fallbacks live in Pydantic Settings; production defaults in Helm
  `packaging/ai-auditor/sub-charts/agent-services/values.yaml`, mapped through
  the deployment templates (`CMD-CFG-01`).
- `docker/agent-services.yml` and `agent-services.env` list only values that
  **deviate** from production. Trim comments that describe absent remote
  concepts (`CMD-CFG-02`).
- Prefer code defaults over regenerate-only keys in
  `docker/scripts/generate_config.d/13-agent-services.sh` when the value is
  stable (`CMD-CFG-03`).
- Load Settings once at module level (`settings = FooSettings()`), not per
  request and not behind an LRU “just in case” (`CMD-CFG-04`).

## Naming mirrors precedent

Before naming anything persistent or public (Mongo collection/field, settings
key, env var, endpoint, Collider workflow, database), find three existing
siblings, copy their format, and cite them (`CMD-NAME-01`).

| Kind | Shape | Example |
|------|--------|---------|
| Mongo collection | snake_case plural | `analysis_designer_agent_sessions` |
| Mongo / app DB name | hyphenated | `agent-services-checkpoints` |
| On-the-wire JSON | snake_case | ADA ↔ Java payloads |
| Endpoint path | resource nouns, session-scoped when authz needs it | `/sessions/{id}/.../metrics` |

Schema changes go through `db-financial-audit/migrations_v2/`.

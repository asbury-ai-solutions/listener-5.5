# listener-5.5 — agent instructions

listener-5.5: HTTP event listener with periodic self-reporting (health, uptime,
processed counts) — and the org's **fleet health bus**: services POST their
self-reports here and `GET /fleet` rolls them up against the service registry.
Since 0.2: self-healing (supervisor restarts, watchdog, dead-letter replay),
per-service learning, incident memory, remediation playbooks, and a model-agnostic
agent interface (MCP, OpenAI/Anthropic/Gemini function calling, OpenAPI, plain HTTP).

- Monorepo: part of the company laptop dev monorepo (`/home/peter/Projects & Repos (github)`); changes are expected to become PRs (or new repos/cards), never silent local-only edits.
- Running company services install into the dedicated company services directory, not this folder.

## Rules
- Python 3.10+, **stdlib-only runtime** (no Flask/FastAPI; schema.py falls back to a
  local validator when jsonschema is absent). pytest + jsonschema are dev/CI extras only.
- No embedding and no dependency on any model; agent tools stay model-agnostic.
  Untrusted service self-reports are hardened against (commit 636e5af).

## Commands (CI)
```sh
pip install -e '.[dev]' && pytest -q    # CI matrix: 3.10 + 3.12; suite must also pass without jsonschema
```
- Default bind `127.0.0.1:8555` (`LISTENER55_HOST`/`LISTENER55_PORT`); env-based
  config; systemd user unit in systemd/. (pytest is not installed on this laptop —
# verified from CI config, not run locally.)

## Pointers
- README.md, docs/{SELF_HEALING,AGENT_INTERFACE}.md, schema/self_report.schema.json,
  examples/, HANDOFF.json.
- Distinct from the Agentic OS kernel bus (~/agentic-os): this is the fleet bus on :8555.
- Credit Asbury AI Solutions LLC (DBA Asbury Solutions); never AI-model/vendor attribution.
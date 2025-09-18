# Python MCP Agent Workshop – Progress Snapshot

Summary
- Repository purpose: MCP server exposing a keyword_search tool plus an example agent for keyword analysis.
- Current state: Code compiles, tests pass, MCP server entrypoint works, config files are wired correctly.

Verification completed
- Poetry: installed (Poetry 2.2.0)
- Tests: 15 passed in ~0.24s via `poetry run pytest -v --tb=long`
- MCP server: available as `poetry run workshop-mcp-server`, stdio transport
- mcp.json: configured to launch with Poetry in this repo cwd
- Agent configs: agent.toml imports agents/keyword_analysis.toml (execution_strategy=act)

Auth and CLI status
- Qodo CLI: installation and login steps documented; not yet confirmed authenticated (earlier errors observed: missing API key, idToken).
- Next steps: either run `qodo login` (or `qodo login --device`) or set `QODO_API_KEY` at user level.

Security posture
- Repo scan: no secrets found (QODO_API_KEY/sk-… patterns not present)
- .gitignore: includes .env and .vscode; suggests adding `.env.*`, `.secrets.*`, `secrets.*` for extra safety (not yet applied)
- Recommended: add pre-commit secret scanning (detect-secrets) and CI scanning (gitleaks/detect-secrets)

How to run
- Start MCP server only:
  - `poetry run workshop-mcp-server`
- Run agent (requires qodo and auth):
  - `qodo -c agent.toml keyword_analysis --set keyword="async"`
  - Output: structured analysis + writes `sum_response.json`
- Direct tool (no MCP client needed):
  - `poetry run python -c "import asyncio,json; from workshop_mcp.keyword_search import KeywordSearchTool as T; async def r(): print(json.dumps(await T().execute('async', ['src','tests']), indent=2)); asyncio.run(r())"`

Reusable across repos
- Option A (reuse from this repo): In target repo, create mcp.json pointing here (cwd to this repo); run qodo agent with desired keyword.
- Option B (install as dependency): Add this repo as a Poetry git dependency in target repo; run server/agent from target repo (portable, CI-friendly).
- Option C (CI/script): Call `KeywordSearchTool` directly to produce JSON artifacts; no qodo needed.

Planned next actions
- Confirm qodo authentication or set `QODO_API_KEY`.
- Optionally harden .gitignore and add pre-commit + CI secret scanning.
- Prepare Verity repository analysis:
  - Decide usage mode (qodo agent vs direct Python call)
  - Provide local path or Git URL for Verity to run scans (e.g., keyword hotspots, TODO density, churn heuristics)
- Optional: package/version pinning if reusing as a dependency across repos.

Troubleshooting references
- qodo login issues: update CLI, use `qodo login --device`, clear cache, ensure Node >= 18.
- If `poetry run pytest` appears silent: rerun with `-v --tb=long`.
- MCP server uses stdio; it will wait for an MCP client when started manually.

Checkpoint created to capture current status before proceeding with cross-repo integration and Verity analysis.

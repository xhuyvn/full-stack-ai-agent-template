# Handoff: Agent Factory (AI-employee management) on this template

Status: ready for development. Last reviewed: 2026-12-15.

## 1. What this repo is

A **generator**, not an app. `fastapi-fullstack` (Click CLI in `fastapi_gen/`)
renders `template/` through Cookiecutter/Jinja2 into a FastAPI + Next.js
project. You develop the **generated project** for the agent factory and treat
this repo as the upstream scaffold (and keep it for `upgrade`).

Two codebases to keep in mind:

| Layer | Path | You edit it when |
|---|---|---|
| Generator | `fastapi_gen/`, `template/` | changing what gets scaffolded for everyone |
| Generated app | output dir (e.g. `agent-factory/`) | building the product (almost all work) |

Recommendation: generate once, commit the output to your own repo, and do all
product work there. Only touch the generator if you want to regenerate many
projects.

## 2. Security and cleanup review (done)

Scope: Python generator, post-gen hook, CI workflows, Dockerfile, and the
frontend/backend template sources.

**Found no malicious code.** Checked for: `eval`/`exec`/`os.system`,
`shell=True`, base64/obfuscated payloads, `curl | sh`, `atob`, `new Function`,
install/postinstall scripts, hidden network calls, ad/analytics SDKs
(AdSense, GTM, GA, Hotjar, Clarity, Facebook pixel, PostHog, Mixpanel, Segment).

Only legitimate findings:

- `dangerouslySetInnerHTML` in `frontend/src/components/seo/json-ld.tsx`: JSON-LD
  only, passed through `safeStringify`. OK.
- `__import__` in `backend/app/services/channels/slack.py`: lazy import of
  `slack_sdk`. Harmless; could be a normal import.
- `backend/Dockerfile` pipes the NodeSource setup script into `bash` (only when
  LiteParse/all PDF parsers are enabled). Not malicious but a supply-chain
  risk. **Action:** pin Node via a `node:20` multi-stage copy, or avoid
  LiteParse (use PyMuPDF).
- Upgrade tooling (`fastapi_gen/upgrade/fetch.py`) downloads the generator wheel
  from PyPI and verifies the sha256 against PyPI's digest. Acceptable.
- Telemetry is opt-in only: Logfire/OTel (`enable_logfire`), LangSmith, Sentry,
  Prometheus. Nothing phones home by default.

**Removed (vendor promotion / "ads"):**

- README top banner and tagline promoting AgenticOS (+ `assets/agenticos-banner-light.png`)
- README "Vstorm OSS Ecosystem" table and promo callouts
- `docs/index.md` "Related Projects" promo line
- `.github/workflows/add-to-project.yml` (pushed your issues/PRs to the
  vendor's org board using a `pull_request_target` workflow and a PAT; it has
  no use for your project and is a needless trust surface)

**Left in place on purpose** (not ads, but review before shipping):

- Upstream attribution/links to `vstorm-co/full-stack-ai-agent-template`
  (`fastapi_gen/upgrade/manifest.py` uses it as the upgrade source; README
  badges, `mkdocs.yml`, `SECURITY.md` contact, issue templates). MIT license
  requires keeping `LICENSE`. When you fork to your own repo, update
  `SECURITY.md`, `.github/ISSUE_TEMPLATE/*`, `pyproject.toml` authors, and
  `TEMPLATE_URL` if you want upgrades from your fork.
- Optional marketing features in generated apps, all **off by default**:
  `enable_marketing_site`, `enable_newsletter_signup`, `enable_affiliate_program`,
  `enable_changelog`, community page. For an internal agent factory, leave them
  off.

## 3. Mapping the template to "agent factory"

Your product: create, configure, run, and govern AI agents as "employees".

| Need | Template capability | Where |
|---|---|---|
| Agent runtime | 5 frameworks: Pydantic AI, Pydantic Deep Agents, LangChain, LangGraph, DeepAgents | `backend/app/agents/` |
| LLM providers | OpenAI, Anthropic, Gemini, OpenRouter, OpenAI-compatible | `llm_provider` option |
| Tools per agent | web search/fetch, charts, code execution, skills, deep research, todo, subagents | `agents/tools/` |
| External tools | MCP client, per-user MCP connections + OAuth | `agents/mcp.py`, `routes/v1/me_mcp_connections.py` |
| Agent memory | persistent per-user memory | `agents/memory.py`, `routes/v1/me_memory.py` |
| Knowledge | RAG: Milvus/Qdrant/Chroma/pgvector, Drive/S3 sync | `backend/app/rag/`, `routes/v1/knowledge_bases.py` |
| Workspaces / org structure | Teams, invitations, members, projects | `routes/v1/organizations.py`, `members.py`, `projects.py` |
| Channels | Slack, Telegram bots | `routes/v1/channels.py`, `services/channels/` |
| Cost control | Stripe billing, credits, usage dashboard, anomaly detection | `routes/v1/billing.py` |
| Governance | audit log, message ratings, admin panel, conversation share | `db/models/audit_log.py`, `routes/v1/admin_*.py` |
| Background jobs | Celery / Taskiq / ARQ | `backend/app/worker/` |
| Auth | JWT, password reset, magic link, OAuth, or delegated auth | `routes/v1/auth.py` |

### Gap analysis (what you must build)

The template has **conversations with one assistant**, not a first-class
"agent as employee" entity. Build these on top, following the existing
Repository + Service pattern (routes never touch the DB directly):

1. **`Agent` model** (org-scoped): name, role/title, avatar, system prompt,
   framework, model/provider, enabled tools, MCP connections, knowledge bases,
   budget limits, status (active/paused/retired), owner, created/updated.
   Add Alembic migration, repository, service, schemas, `routes/v1/agents.py`.
2. **Agent selection in chat**: today `agents/assistant.py` builds one agent.
   Refactor to construct the agent from an `Agent` row (prompt, tools, model)
   per conversation.
3. **Versioning**: store prompt/config revisions so changes are auditable and
   reversible.
4. **Task assignment**: model a `Task`/`Run` (agent, input, status, output,
   cost, trace id) executed via the task queue; surface in UI.
5. **Per-agent budgets and permissions**: tie credits/usage to agent id; add
   tool allow-lists and approval gates for risky tools (code execution,
   web fetch, MCP).
6. **Roster UI**: Next.js pages under `frontend/src/app/[locale]/` for agent
   list, detail/config, performance (runs, cost, ratings), and an org chart if
   wanted.
7. **Observability per agent**: tag Logfire/LangSmith traces with agent id.

## 4. Recommended generation command

```bash
uv sync
uv run fastapi-fullstack create agent_factory \
  --database postgresql \
  --ai-framework pydantic_ai \
  --llm-provider all \
  --frontend nextjs \
  --redis --task-queue celery \
  --rag --vector-store pgvector \
  --mcp-client --memory --skills --web-search \
  --teams --admin-panel --websockets \
  --ci github
```

Notes: flags were checked against `uv run fastapi-fullstack create --help`.
Docker is on by default. Presets such as `production-saas`, `b2b-multi-tenant`, and
`internal-tool` exist; see `fastapi-fullstack templates`.
Leave marketing, newsletter, affiliate, billing/credits off until you need them.
Skip `--code-execution` until the sandboxing plan (below) is decided.

## 5. Dev setup

Generator repo:

```bash
uv sync
uv run pytest          # slow (template rendering integration tests)
uv run ruff check . --fix && uv run ruff format .
uv run ty check
```

Generated project: follow its own `README.md` (uv for backend, bun/npm for
frontend, `docker compose` for Postgres/Redis). Copy `.env.example` to `.env`
and set at minimum: LLM API keys, `SECRET_KEY`, DB URL, `FIRST_ADMIN_EMAIL`
(auto-promotes the first admin at startup).

## 6. Pre-production checklist

- [ ] Rotate/set all secrets; never commit `.env`.
- [ ] Decide code-execution sandboxing (Docker/Daytona) before enabling `run_python`.
- [ ] Add tool allow-lists + human approval for destructive tools.
- [ ] Pin the Node install in the backend Dockerfile (see section 2).
- [ ] Enable rate limiting and set CORS origins explicitly.
- [ ] Per-agent cost caps and alerting (anomaly detection requires credits).
- [ ] Update `SECURITY.md`, author metadata, issue templates for your org.
- [ ] Run `uv run pytest` in the generator and the generated project's tests in CI.
- [ ] Backup/restore plan for Postgres and the vector store.

## 7. Suggested first milestones

1. Generate project, boot locally, confirm chat + auth + admin work.
2. `Agent` entity + CRUD API + migration + tests.
3. Chat bound to a chosen agent; per-agent tools/knowledge.
4. Roster UI + run history + cost per agent.
5. Task queue runs, budgets, approvals, audit trail.
6. Channels (Slack/Telegram) per agent; hardening; deploy.

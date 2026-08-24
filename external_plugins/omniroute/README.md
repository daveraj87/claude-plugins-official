# OmniRoute

[OmniRoute](https://github.com/diegosouzapw/OmniRoute) is an open-source AI gateway that puts many model providers behind a single OpenAI-compatible endpoint, with automatic provider fallback and token compression. This plugin exposes the gateway's own control surface to Claude Code over MCP, so Claude can inspect routing, quotas, providers, and costs.

No API keys are required to install or start it.

## Prerequisites

- **Node.js** — the `omniroute` package declares `>=22.22.2 <23 || >=24.0.0 <27`. Check with `node -v`; the plugin will fail to start on an unsupported version.
- Roughly **1 GB of free disk** — `npx` downloads the full package on first run, so expect the first start to take a few minutes.

## Install

```
/plugin install omniroute@claude-plugins-official
```

The plugin declares a single stdio MCP server and runs it via `npx -y omniroute --mcp`. It registers no hooks, skills, agents, or commands, and adds no always-on tokens to your context — tool schemas are resolved at runtime.

## Configuration

None required. On first run OmniRoute provisions its own config:

- `~/.omniroute/.env` — created on first start, with a generated `STORAGE_ENCRYPTION_KEY`
- `~/.omniroute/storage.sqlite` — local SQLite store, migrated automatically
- A `.env` inside the installed package, generated from its `.env.example` with a random `JWT_SECRET` and `API_KEY_SECRET`

Provider credentials are only needed for providers you actually want to route to, and are added through the dashboard rather than through this plugin.

> **Before exposing OmniRoute beyond localhost**, change the shipped defaults: `INITIAL_PASSWORD=CHANGEME`, `AUTH_COOKIE_SECURE=false`, and `REQUIRE_API_KEY=false`.

## What Claude gets

Around 107 tools covering the gateway's control plane, including:

- **Routing** — `omniroute_route_request`, `omniroute_explain_route`, `omniroute_simulate_route`, `omniroute_set_routing_strategy`
- **Combos** — `omniroute_list_combos`, `omniroute_switch_combo`, `omniroute_best_combo_for_task`, `omniroute_test_combo`
- **Quota & cost** — `omniroute_check_quota`, `omniroute_cost_report`, `omniroute_set_budget_guard`, `omniroute_sync_pricing`
- **Health & metrics** — `omniroute_get_health`, `omniroute_get_provider_metrics`, `omniroute_db_health_check`
- **Catalog & cache** — `omniroute_list_models_catalog`, `omniroute_cache_stats`, `omniroute_cache_flush`

## Optional: the gateway server

The MCP server is self-contained, but OmniRoute also ships a dashboard and an OpenAI-compatible API. Start it separately:

```bash
npx -y omniroute        # dashboard on http://localhost:20128, API at /v1
```

Verify it is up:

```bash
curl http://localhost:20128/v1/models
```

`/api/health` and `/api/mcp/stream` return `401` without credentials — that is expected, not a failure.

`npx -y omniroute doctor` reports ports, providers, and native dependencies. Warnings about CLIs you have not installed (Codex, Cline, and so on) are informational.

## Known issues

**`omniroute --mcp` fails to start on `omniroute@3.8.49`.** The published bundle contains a non-async esbuild module initializer whose body uses top-level `await`, which is a parse error:

```
dist/open-sse/mcp-server/server.js:61751
    await init_auth();
SyntaxError: Unexpected reserved word
```

Because the plugin resolves `omniroute` at `latest`, this affects new installs until a fixed release is published. Tracked upstream at [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute/issues).

To unblock locally, mark that one initializer `async` in the installed package and await it at its single call site — matching how every other awaiting initializer in the same bundle is emitted:

```js
// dist/open-sse/mcp-server/server.js
async "src/sse/services/googApiKeyAuth.ts"() {   // was: "src/sse/services/googApiKeyAuth.ts"() {
    await init_auth();

async "src/sse/services/auth.ts"() {
    await init_googApiKeyAuth();                 // was: init_googApiKeyAuth();
```

The edit lives in `node_modules` (or the `npx` cache), so it must be reapplied after each reinstall.

## Links

- [Source](https://github.com/diegosouzapw/OmniRoute) · [Website](https://omniroute.online) · [npm](https://www.npmjs.com/package/omniroute)
- License: MIT

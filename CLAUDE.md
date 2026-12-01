# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Course API

A small Express API used as the working project throughout the Claude Code course.

## Commands
- `npm run dev` — start the API locally on port 3000
- `npm test` — run the test suite (Node's built-in test runner)
- `npm run lint` — lint `server.js`, `routes`, `db`, and `tests` with ESLint
- `node --test tests/users.test.js` — run a single test file (add `--test-name-pattern="<name>"` for one test)
- CI (`.github/workflows/ci.yml`) runs `npm ci`, `npm run lint`, then `npm test` on Node 20; keep all three green

## Architecture
- `server.js` — entry point; creates the Express app, mounts the routers, and listens
- `routes/` — one file per resource (`users.js`, `health.js`), each exporting an Express router
- `db/store.js` — the in-memory data helper that every route reads and writes through
- `tests/` — supertest tests that import the app directly; `server.js` only calls `listen` when run directly (`require.main === module`), so importing it never opens a port
- `docs/api.md` — API documentation; update it when endpoints change
- Data resets on restart. Tests call `store.reset()` in `beforeEach` to restore the seed data, so new store state needs to be covered by `seed()`/`reset()`

## Conventions
- One route file per resource; mount it in `server.js` under its base path
- All data access goes through `db/store.js` — routes never hold state directly
- Validate input in the route and return `400` on bad input, `404` when a record is missing
- Error responses are JSON in the shape `{ "error": "message" }`

## Claude wiring
- `.mcp.json` — project-scoped `fetch` MCP server (`uvx mcp-server-fetch`, requires `uv`); `mcp__fetch__fetch` is pre-approved in `.claude/settings.json`
- `.claude/skills/audit-routes` — read-only skill (`/audit-routes`) that checks routes against the conventions above

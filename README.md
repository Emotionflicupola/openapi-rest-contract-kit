# Openapi Rest Contract Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-Emotionflicupola%2Fopenapi-rest-contract-kit-0A66C2?logo=github)](https://skills.sh/Emotionflicupola/openapi-rest-contract-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/Emotionflicupola/openapi-rest-contract-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/Emotionflicupola/openapi-rest-contract-kit)

Production-ready AI coding agent skills for **Openapi Rest Contract Kit** (`openapi`, `rest-api`, `webhooks`, `nodejs`, `python`, `golang`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add Emotionflicupola/openapi-rest-contract-kit@openapi -y && node .agents/skills/openapi/scripts/check-openapi.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add Emotionflicupola/openapi-rest-contract-kit -y && node .agents/skills/openapi/scripts/check-openapi.mjs --json
npx -y skills add Emotionflicupola/openapi-rest-contract-kit --skill openapi --skill rest-api -y && node .agents/skills/openapi/scripts/check-openapi.mjs --json
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`openapi`](./skills/openapi/SKILL.md)** | API Specifications & Contracts | [`check-openapi.mjs`](./skills/openapi/scripts/check-openapi.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@openapi -y && node .agents/skills/openapi/scripts/check-openapi.mjs --json` | Contract-first OpenAPI 3.1.0 API specification engineering with JSON Schema 2020-12 typing, RFC 9457 Problem Detail... |
| 2 | **[`rest-api`](./skills/rest-api/SKILL.md)** | HTTP API Architecture | [`check-rest-api.mjs`](./skills/rest-api/scripts/check-rest-api.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@rest-api -y && node .agents/skills/rest-api/scripts/check-rest-api.mjs --json` | Production HTTP REST API architecture covering opaque cursor pagination, optimistic concurrency via `ETag`/`If-Matc... |
| 3 | **[`webhooks`](./skills/webhooks/SKILL.md)** | Event-Driven API Patterns | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@webhooks -y && node .agents/skills/webhooks/scripts/check-webhooks.mjs --json` | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dua... |
| 4 | **[`nodejs`](./skills/nodejs/SKILL.md)** | JavaScript & TypeScript Server Runtimes | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@nodejs -y && node .agents/skills/nodejs/scripts/check-nodejs.mjs --json` | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLoca... |
| 5 | **[`python`](./skills/python/SKILL.md)** | Python Backend Engineering | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@python -y && node .agents/skills/python/scripts/check-python.mjs --json` | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout`... |
| 6 | **[`golang`](./skills/golang/SKILL.md)** | Systems & Concurrent Backend Languages | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx -y skills add Emotionflicupola/openapi-rest-contract-kit@golang -y && node .agents/skills/golang/scripts/check-golang.mjs --json` | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadlin... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/openapi/scripts/check-openapi.mjs --json
node skills/openapi/scripts/check-openapi.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.

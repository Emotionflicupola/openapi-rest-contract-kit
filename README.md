# Schema-First OpenAPI 3.1 Specifications, REST APIs & Webhook Contracts

Schema-First OpenAPI 3.1 Specifications, REST APIs & Webhook Contracts — maintained by Emotion Flicu Pola (@Emotionflicupola).

- **Repository**: `Emotionflicupola/openapi-rest-contract-kit`
- **Skills**: 6 domain-native Agent Skills
- **Stacks**: Go 1.23+ / net/http, context.Context, errgroup Bounded Concurrency & slog (1), Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain (1), OpenAPI 3.1.0 / JSON Schema 2020-12, RFC 9457 Problem Details & Strict Schemas (1), Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety (1), TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication (1), TypeScript / Resource Modeling, Cursor Pagination, If-Match ETags & RFC 9457 Problem JSON (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add Emotionflicupola/openapi-rest-contract-kit
```

List available skills or install specific skills selectively:

```bash
npx skills add Emotionflicupola/openapi-rest-contract-kit --list
npx skills add Emotionflicupola/openapi-rest-contract-kit --skill openapi
npx skills add Emotionflicupola/openapi-rest-contract-kit --skill openapi --skill rest-api
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`openapi`](./skills/openapi/SKILL.md) | OpenAPI | API Specifications & Contracts | OpenAPI 3.1.0 / JSON Schema 2020-12, RFC 9457 Problem Details & Strict Schemas | [`check-openapi.mjs`](./skills/openapi/scripts/check-openapi.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill openapi` |
| 2 | [`rest-api`](./skills/rest-api/SKILL.md) | REST API | HTTP API Architecture | TypeScript / Resource Modeling, Cursor Pagination, If-Match ETags & RFC 9457 Problem JSON | [`check-rest-api.mjs`](./skills/rest-api/scripts/check-rest-api.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill rest-api` |
| 3 | [`webhooks`](./skills/webhooks/SKILL.md) | Webhooks | Event-Driven API Patterns | TypeScript / Raw-Body HMAC-SHA256 Signatures, Replay Windows & Idempotent Deduplication | [`check-webhooks.mjs`](./skills/webhooks/scripts/check-webhooks.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill webhooks` |
| 4 | [`nodejs`](./skills/nodejs/SKILL.md) | Node.js | JavaScript & TypeScript Server Runtimes | Node.js 22 LTS / node:http, AsyncLocalStorage, Timeout Tuning & SIGTERM Drain | [`check-nodejs.mjs`](./skills/nodejs/scripts/check-nodejs.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill nodejs` |
| 5 | [`python`](./skills/python/SKILL.md) | Python | Python Backend Engineering | Python 3.12+ / Strict Typing, asyncio.TaskGroup, Protocols & Cancellation Safety | [`check-python.mjs`](./skills/python/scripts/check-python.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill python` |
| 6 | [`golang`](./skills/golang/SKILL.md) | Go (Golang) | Systems & Concurrent Backend Languages | Go 1.23+ / net/http, context.Context, errgroup Bounded Concurrency & slog | [`check-golang.mjs`](./skills/golang/scripts/check-golang.mjs) | `npx skills add Emotionflicupola/openapi-rest-contract-kit --skill golang` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`openapi`](./skills/openapi/SKILL.md) | Contract-first OpenAPI 3.1.0 API specification engineering with JSON Schema 2020-12 typing, RFC 9457 Problem Details error models, idempotent write headers, and breaking-change lint gates. | [Architecture](./skills/openapi/references/architecture-rules.md) · [Checklist](./skills/openapi/references/verification-checklist.md) |
| [`rest-api`](./skills/rest-api/SKILL.md) | Production HTTP REST API architecture covering opaque cursor pagination, optimistic concurrency via `ETag`/`If-Match`, request-hashed `Idempotency-Key` guards, and RFC 9457 Problem Details. | [Architecture](./skills/rest-api/references/architecture-rules.md) · [Checklist](./skills/rest-api/references/verification-checklist.md) |
| [`webhooks`](./skills/webhooks/SKILL.md) | Production webhook ingestion and delivery engineering covering raw-body HMAC-SHA256 verification, constant-time dual-secret rotation, replay-timestamp windows, and atomic idempotent queueing. | [Architecture](./skills/webhooks/references/architecture-rules.md) · [Checklist](./skills/webhooks/references/verification-checklist.md) |
| [`nodejs`](./skills/nodejs/SKILL.md) | Production Node.js 22 LTS backend runtime engineering covering HTTP keep-alive and header timeout tuning, AsyncLocalStorage correlation IDs, bounded body streaming, and zero-drop SIGTERM draining. | [Architecture](./skills/nodejs/references/architecture-rules.md) · [Checklist](./skills/nodejs/references/verification-checklist.md) |
| [`python`](./skills/python/SKILL.md) | Production Python 3.12+ backend architecture covering structured `asyncio.TaskGroup` concurrency, `asyncio.timeout` deadlines, structural `Protocol` contracts, and exception-group resilience. | [Architecture](./skills/python/references/architecture-rules.md) · [Checklist](./skills/python/references/verification-checklist.md) |
| [`golang`](./skills/golang/SKILL.md) | Production Go 1.23+ backend service engineering covering `http.Server` timeout hardening, `context.Context` deadline propagation, bounded `errgroup` fanout, wrapped errors, and graceful drain. | [Architecture](./skills/golang/references/architecture-rules.md) · [Checklist](./skills/golang/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
openapi-rest-contract-kit/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── openapi/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-openapi.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/openapi/scripts/check-openapi.mjs
node skills/openapi/scripts/check-openapi.mjs --json --cwd .
node skills/openapi/scripts/check-openapi.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Emotion Flicu Pola. See [LICENSE](./LICENSE).

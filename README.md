# Mehdi Rezaei

Full-stack developer with about six years of experience, working mostly with TypeScript. Most of my work has been on business software such as ERP, travel booking (CRS/OTA) and accounting systems, usually from the PostgreSQL schema and the NestJS API to the React/Next.js interface and the deployment.

### Featured projects

- **[inventory-booking-engines](https://github.com/imehdi79/inventory-booking-engines)**: an ERP inventory engine and a hotel booking engine in one TypeScript monorepo. PostgreSQL row-level security, row locks in a fixed order, idempotency keys and a transactional outbox, backed by 266 tests and k6 contention runs. Live demos: [inventory](https://inventory.mehdify.com) · [booking](https://booking.mehdify.com)
- **[ap-invoice-automation](https://github.com/imehdi79/ap-invoice-automation)**: an accounts payable pipeline. Supplier invoices are read with Claude, matched against the purchase order and the goods receipt, sent to a person for approval when something does not fit, and exported as a DATEV Buchungsstapel. NestJS and PostgreSQL with a job queue on `SKIP LOCKED`, a small Python (FastAPI) extractor, and evals on sample invoices.
- **[inventory-booking-mcp](https://github.com/imehdi79/inventory-booking-mcp)**: an MCP server that lets AI agents check stock and search hotel availability in those two engines, with the engines' permissions intact. It is also a worked example of building with coding agents: AGENTS.md rules, a custom Claude Code skill, hooks, 44 tests and tool-selection evals.
- **[editor-backend](https://github.com/imehdi79/editor-backend)**: the NestJS + Prisma API behind Construct Editor, a browser-based 2D/3D floor-plan editor ([live](https://editor-v2.mehdify.com)).
- **[flow-ledger](https://github.com/imehdi79/flow-ledger)**: a multi-tenant, append-only financial ledger with row-level security, idempotent writes and a tamper-evident export.
- **[rate-guard](https://github.com/imehdi79/rate-guard)**: a multi-tenant rate-limiting gateway with an atomic Redis sliding window (Lua) and an audit trail.

Client work: [fliesen-aman.de](https://fliesen-aman.de) (website and infrastructure for a German tile company) · [Saldo](https://saldo.mehdify.com) (offline-first accounting app for a construction company in Italy)

**Stack:** TypeScript, Node.js, NestJS, Next.js, React, PostgreSQL, Drizzle, Prisma, Redis, Python (FastAPI), Docker, Traefik, Turborepo

**AI tooling:** Claude API (tool use, PDF extraction), MCP servers, Claude Code (skills, hooks, AGENTS.md), LLM evals

[Portfolio](https://mehdify.com) · [LinkedIn](https://www.linkedin.com/in/imehd-i79/)

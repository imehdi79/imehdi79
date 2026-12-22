# Mehdi Rezaei

Full-stack developer with about six years of experience, working mostly with TypeScript. Most of my work has been on business software such as ERP, travel booking (CRS/OTA) and accounting systems, usually from the PostgreSQL schema and the NestJS API to the React/Next.js interface and the deployment.

### Featured projects

- **[energy-telemetry-pipeline](https://github.com/imehdi79/energy-telemetry-pipeline)**: readings from simulated heat pumps, solar inverters, meters and EnOcean sensors travel through MQTT and Kafka into TimescaleDB, with NestJS services, a Python anomaly detector and a React dashboard. CI kills the services and Kafka while data arrives and compares every stored value afterwards: none lost, none stored twice. It ships with a Helm chart and a Terraform module, both installed on a k3s cluster in CI. Written largely with coding agents. [Dashboard demo](https://mehdify.com/energy-telemetry-pipeline/) (data generated in the browser)
- **[inventory-booking-engines](https://github.com/imehdi79/inventory-booking-engines)**: an ERP inventory engine and a hotel booking engine in one TypeScript monorepo. PostgreSQL row-level security, row locks in a fixed order, idempotency keys and a transactional outbox, backed by 266 tests and k6 contention runs. Live demos: [inventory](https://inventory.mehdify.com) · [booking](https://booking.mehdify.com)
- **[ap-invoice-automation](https://github.com/imehdi79/ap-invoice-automation)**: an accounts payable pipeline. Supplier invoices and receipt photos (German, Italian, English) are read with Claude or OpenAI, matched against the purchase order and the goods receipt, sent to a person for approval when something does not fit, and exported as a DATEV Buchungsstapel. A second endpoint, `POST /receipts`, turns up to 10 receipt photos into purchases, with a category from the caller's own list. The model only records what is printed and code does the arithmetic; every reading logs its tokens, cost and latency. NestJS and PostgreSQL with a job queue on `SKIP LOCKED`, a Python (FastAPI) extractor, and evals on 13 sample invoices and 5 receipt photos.
- **[inventory-booking-mcp](https://github.com/imehdi79/inventory-booking-mcp)**: an MCP server that lets AI agents check stock and search hotel availability in those two engines, and hold and confirm rooms when the operator allows it, with the engines' permissions intact. It includes a booking assistant that works in English, German and Persian, in which the code, not the model, decides when a booking is confirmed, with 38 conversation evals (13 of them red-team cases). It is also a worked example of building with coding agents: AGENTS.md rules, a custom Claude Code skill, hooks, 379 tests and tool-selection evals.
- **[editor-backend](https://github.com/imehdi79/editor-backend)**: the NestJS + Prisma API behind Construct Editor, a browser-based 2D/3D floor-plan editor ([live](https://editor-v2.mehdify.com)).
- **[flow-ledger](https://github.com/imehdi79/flow-ledger)**: a multi-tenant, append-only financial ledger with row-level security, idempotent writes and a tamper-evident export.
- **[rate-guard](https://github.com/imehdi79/rate-guard)**: a multi-tenant rate-limiting gateway with an atomic Redis sliding window (Lua) and an audit trail.

Client work: [fliesen-aman.de](https://fliesen-aman.de) (website and infrastructure for a German tile company) · [Saldo](https://saldo.mehdify.com) (offline-first accounting app for a construction company in Italy; workers photograph receipts on site, the app reads them, and a manager approves them)

**Stack:** TypeScript, Node.js, NestJS, Next.js, React, PostgreSQL, Drizzle, Prisma, Redis, Python (FastAPI), Docker, Traefik, Turborepo

**From project work:** Kafka, MQTT, TimescaleDB, Kubernetes (Helm), Terraform, Prometheus, Grafana

**AI tooling:** Claude and OpenAI APIs (tool use, structured output, reading PDFs and photos), MCP servers, guardrails for agents that write, Claude Code (skills, hooks, AGENTS.md), LLM evals with cost and latency tracking

[Portfolio](https://mehdify.com) · [LinkedIn](https://www.linkedin.com/in/imehd-i79/)

<a href="https://inventory.mehdify.com">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/header-small-dark.svg">
    <source media="(max-width: 600px)" srcset="assets/header-small-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img src="assets/header-light.svg" width="100%" alt="Mehdi Rezaei, full-stack developer. Fifty requests arrive for the last ten units: ten get through, forty are refused.">
  </picture>
</a>

I'm a full-stack developer with about six years of experience, mostly in TypeScript. Most of my work has been on business software such as ERP, travel booking and accounting systems, usually from the PostgreSQL schema and the NestJS API to the React or Next.js interface and the deployment.

I'm available for remote and project-based work: [its.mehdirezaei@gmail.com](mailto:its.mehdirezaei@gmail.com)

[Portfolio](https://mehdify.com) &nbsp;|&nbsp; [Résumé (PDF)](https://mehdify.com/Mehdi_Rezaei_CV.pdf) &nbsp;|&nbsp; [LinkedIn](https://www.linkedin.com/in/imehd-i79/)

The dots above are a real run of the race demo in the [inventory engine](https://inventory.mehdify.com): 50 requests at the same moment for the last 10 units. You can run it yourself.

## Demos

<a href="https://mehdify.com/energy-telemetry-pipeline/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/energy-dark.webp"><img src="assets/energy-light.webp" width="340" alt="Energy telemetry: a dashboard for simulated heat pumps, solar inverters and meters"></picture></a>
<a href="https://mehdify.com/near-miss/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/near-miss-dark.webp"><img src="assets/near-miss-light.webp" width="340" alt="Near miss: a coding task for AI agents that comes with ten wrong fixes"></picture></a>
<a href="https://mehdify.com/vehicle-clearance/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/vehicle-clearance-dark.webp"><img src="assets/vehicle-clearance-light.webp" width="340" alt="Vehicle clearance: trucks and cars on their way through customs, in Persian"></picture></a>
<a href="https://mehdify.com/silver-stock/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/silver-stock-dark.webp"><img src="assets/silver-stock-light.webp" width="340" alt="Silver stock: stock and pricing for a silver gallery, in Persian"></picture></a>

Apart from Near miss, these run on made-up data. The last two are in Persian.

## Code

- **[inventory-booking-engines](https://github.com/imehdi79/inventory-booking-engines)**: ERP stock and hotel booking in one monorepo: row-level security, ordered row locks, idempotency keys, a transactional outbox and 266 tests. Demos: [inventory](https://inventory.mehdify.com), [booking](https://booking.mehdify.com)
- **[inventory-booking-mcp](https://github.com/imehdi79/inventory-booking-mcp)**: An MCP server that lets AI agents use those two engines within their permissions, and a booking assistant in English, German and Persian. The code decides when a booking is confirmed, not the model.
- **[near-miss](https://github.com/imehdi79/near-miss)**: A repository-level coding task for AI agents. Its grader has to accept the right fix and turn down ten plausible wrong ones.
- **[energy-telemetry-pipeline](https://github.com/imehdi79/energy-telemetry-pipeline)**: MQTT and Kafka into TimescaleDB. CI kills the services and Kafka while data arrives, then checks that no reading was lost or stored twice. Written largely with coding agents.
- **[ap-invoice-automation](https://github.com/imehdi79/ap-invoice-automation)**: Reads supplier invoices and receipt photos with Claude or OpenAI, matches them to the order and the delivery, and exports DATEV bookings.
- **[flow-ledger](https://github.com/imehdi79/flow-ledger)**: An append-only, multi-tenant ledger with a tamper-evident export.
- **[rate-guard](https://github.com/imehdi79/rate-guard)**: A rate-limiting gateway on an atomic Redis sliding window.

Smaller ones, with Persian interfaces: [access-engine](https://github.com/imehdi79/access-engine) for paid Telegram channels, [trade-journal](https://github.com/imehdi79/trade-journal) for MetaTrader 5, and [game-hub](https://github.com/imehdi79/game-hub), where the server recomputes every score.

## Live projects

- [fliesen-aman.de](https://fliesen-aman.de): website and infrastructure for a tile and natural stone company in Germany
- [Saldo](https://saldo.mehdify.com): offline-first accounting for a construction company in Italy, with receipts photographed on site
- [Construct Editor](https://editor-v2.mehdify.com): floor plans in 2D and 3D in the browser ([API code](https://github.com/imehdi79/editor-backend))

## Tools

**Most days:** TypeScript, Node.js, NestJS, React, Next.js, PostgreSQL, Drizzle, Prisma, Redis, Docker, Traefik

**In projects:** Python (FastAPI), Kafka, MQTT, TimescaleDB, Kubernetes with Helm, Terraform, Prometheus, Grafana

**With AI:** Claude and OpenAI APIs, MCP servers, evals with cost and latency tracking, Claude Code

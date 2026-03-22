# horizon-event-indexer

> A HorizonForge primitive — production-grade Soroban contract event indexer
> with GraphQL API, real-time subscriptions, webhook dispatch, and a developer dashboard.

## Overview

`horizon-event-indexer` solves one of the biggest pain points in Soroban development:
**querying historical and real-time contract events**. Point it at any deployed
contract, and it indexes every event into PostgreSQL, exposes them via GraphQL
(with subscriptions), and fires webhooks to your backend on configurable triggers.

---

## 🏗️ Technical Architecture

### Indexer Engine (`/indexer`)
- **Node.js** listener using `@stellar/stellar-sdk` Soroban RPC streaming
- `sorobanListener.ts` — connects to RPC, emits raw events
- `eventProcessor.ts` — decodes XDR, normalizes events into typed records
- `contractFilter.ts` — per-contract filter config (event types, topics)
- **Prisma ORM** + **PostgreSQL** — stores events, contracts, webhook configs

### GraphQL API (`/indexer/src/api`)
- **Apollo Server 4** with full schema: `Event`, `Contract`, `Webhook` types
- Queries: `getEvents(contractId, fromLedger)`, `getContract(address)`
- Subscriptions: `onEvent(contractId)` — real-time push via WebSocket
- Webhook dispatcher with exponential backoff retry (`webhooks/retry.ts`)

### Developer Dashboard (`/dashboard`)
- **Next.js 14** + **Tailwind CSS** + **Apollo Client**
- `EventFeed`: live scrolling event log with XDR decode preview
- `ContractSearch`: look up any indexed contract by address
- `WebhookManager`: register, test, and monitor webhook endpoints

---

## 🌊 Drips Wave Program

`horizon-event-indexer` participates in the **[Drips Wave Program](https://www.drips.network/)**
under the **HorizonForge** organization — rewarding contributors who resolve
open GitHub issues with streamed token compensation.

### How to Earn Rewards

1. **Register** at [drips.network](https://www.drips.network/) — connect your wallet
2. **Find this project**: search `HorizonForge / horizon-event-indexer`
3. **Pick a labeled issue** from the [Issues tab](../../issues):
   - 🟢 `drips:trivial` — Schema doc fixes, minor type corrections, test helpers (~$25–$50)
   - 🟡 `drips:medium` — New GraphQL resolver, dashboard component, retry logic (~$100–$250)
   - 🔴 `drips:high` — Multi-contract indexing, WebSocket subscriptions, performance (~$300–$800)
4. **Comment `/claim`** on the issue — wait for maintainer approval before coding
5. **PR merged = reward streamed** — automatic, trustless, on-chain

---

## 📁 Project Structure
```
horizon-event-indexer/
├── indexer/src/
│   ├── index.ts                    # Bootstrap
│   ├── listeners/
│   │   ├── sorobanListener.ts      # RPC event stream
│   │   └── horizonListener.ts      # Horizon fallback
│   ├── processors/
│   │   ├── eventProcessor.ts       # XDR decode + normalize
│   │   └── contractFilter.ts       # Per-contract config
│   ├── db/
│   │   ├── prisma.ts
│   │   └── queries.ts
│   ├── webhooks/
│   │   ├── dispatcher.ts
│   │   └── retry.ts
│   └── api/
│       ├── resolvers/
│       └── schema/
├── dashboard/
│   ├── components/
│   │   ├── EventFeed/
│   │   ├── ContractSearch/
│   │   └── WebhookManager/
│   ├── hooks/
│   └── lib/
├── prisma/schema.prisma
├── tests/
├── scripts/
├── docker/
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Getting Started
```bash
# Start PostgreSQL via Docker
docker-compose up -d postgres

# Run Prisma migrations
npx prisma migrate dev

# Register a contract to index
npx ts-node scripts/register_contract.ts --address CXXX --network testnet

# Start the indexer + GraphQL API
npx ts-node indexer/src/index.ts

# Launch the dashboard
cd dashboard && npm run dev

# Test a webhook
npx ts-node scripts/test_webhook.ts --url https://your-endpoint.com/hook
```

## Docker Deployment
```bash
docker-compose up --build
# Runs: PostgreSQL + Indexer + GraphQL API + Dashboard
```

## License
Tidebuilders

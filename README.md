# CampusShelf

**Give textbooks a second life. Help students access the books they need.**

CampusShelf is a donation-first book-sharing platform designed for college communities, starting with the idea of a small campus pilot in Tezpur, Assam. Rather than leaving textbooks unused after a semester, students can list them, find books from peers and arrange a campus handover.

> **Project status:** In-development portfolio prototype. CampusShelf is not yet a live, production-ready service.

## The problem

Students often have textbooks they no longer need, while others struggle to find affordable course materials. Informal WhatsApp groups and word of mouth make availability, requests and handovers difficult to track.

CampusShelf organizes that process into a single workflow:

**Discover a book → Request it → Donor reviews the request → Arrange a handover → Confirm receipt**

The platform prioritizes donations over sales. A donation is counted as complete only after its handover is confirmed, rather than when a listing is created.

## Features

The repository contains prototype implementations of:

- **Campus onboarding:** campus directory, student profiles and invite-code membership.
- **Book discovery and listings:** browse and search books, create donation listings and manage availability.
- **Request management:** submit and cancel requests, review incoming requests, and prevent invalid or duplicate active requests.
- **Handover workflow:** donor/recipient confirmation, request state transitions and dispute handling.
- **Community features:** notifications, donation history, campus impact, reports and moderation.
- **Book-sharing extensions:** partner directory, campaign needs, semester book drives and peer exchanges.

## Architecture

```mermaid
flowchart LR
    U[Student browser] --> W[React / Vite web app]
    W -->|REST API| A[Express API]
    W -. Shared types .-> C[Zod contracts]
    A -. Shared validation .-> C
    A --> S[Feature modules & domain logic]
    S --> D[Prototype data stores]
    S -. Planned persistent integration .-> P[Prisma / PostgreSQL]
```

The monorepo separates the frontend, API and shared data contracts to keep feature boundaries clear and reduce mismatches between client and server.

| Layer | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | Node.js, Express, TypeScript, REST |
| Shared contracts | Zod schemas and TypeScript types |
| Planned persistence and identity | Prisma schema, PostgreSQL / Supabase |
| Testing | Vitest, Supertest, React Testing Library |
| Workspace & CI | pnpm workspaces, GitHub Actions |

## Repository structure

```text
apps/
  api/                Express API, feature modules, tests and Prisma schema
  web/                React frontend, components and tests
packages/
  contracts/          Shared Zod schemas and TypeScript types
docs/
  product/prd.md      Product requirements and technical blueprint
.github/workflows/    CI checks
```

## Getting started locally

Prerequisites: Node.js 22 and pnpm 9 (matching the CI configuration).

```bash
git clone https://github.com/mrChetri/CampusShelf.git
cd CampusShelf
pnpm install
```

Start the API:

```bash
pnpm --filter @campusshelf/api dev
```

In a separate terminal:

```bash
pnpm --filter @campusshelf/web dev
```

By default, the API runs on `http://localhost:4000` and Vite serves the web app on `http://localhost:5173`. The API has a health endpoint at `/api/health`. The environment template is [`.env.example`](.env.example); use local development values and never commit real secrets.

The current Vite configuration does not include an API proxy. Use a local proxy or equivalent development configuration when exercising browser-to-API integration. The project still contains local/demo data and development authentication flows.

### Quality checks

Run from the workspace root:

```bash
pnpm type-check
pnpm test
pnpm build
```

The repository includes unit, API integration and frontend component tests. See [GitHub Actions](https://github.com/mrChetri/CampusShelf/actions) for current CI results rather than assuming a passing build.

## Engineering decisions

- **Feature-first API modules:** requests, listings, campus onboarding and handovers are separated by domain.
- **Shared contracts:** request and response shapes are expressed in Zod and shared across frontend and backend.
- **Explicit business rules:** for example, users must belong to the relevant campus and cannot request their own listing or create duplicate active requests.
- **Workflow over CRUD:** requests and handovers have meaningful state transitions instead of treating a donation as only a database record.

For a concrete implementation example, see [PR #5 — donated-book request flow](https://github.com/mrChetri/CampusShelf/pull/5).

## Roadmap

Before a real campus pilot:

- Complete verified authentication, authorization and production-safe session handling.
- Replace prototype stores with persistent PostgreSQL-backed data and migrations.
- Resolve outstanding CI and local integration issues.
- Add end-to-end tests for donation, request and handover flows.
- Conduct a small, consent-based student pilot and document actual results.

CampusShelf's [product requirements document](docs/product/prd.md) describes the original product vision and planned scope.

## Author & license

Built by [Gopal Chetri](https://github.com/mrChetri), BCA student at Darrang College.

See [LICENSE](LICENSE) and [ATTRIBUTION.md](ATTRIBUTION.md) for licensing and upstream development-tool attribution.

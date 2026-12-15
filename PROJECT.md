# Project Specification: GroWealth

## Goal
Personal investment portfolio tracker, custom charting dashboard, and stock fair-value valuation engine.
- **Personal purpose:** Immediately usable tool to track my real Trading 212 portfolio with custom charts and valuation models.
- **Career purpose:** Production-grade modern .NET backend portfolio project (GitHub) demonstrating clean code, testing, Docker, CI/CD, and external API integrations.

## Tech Stack
- **Backend (`/src/GroWealth.Api`):** .NET 10 (LTS), ASP.NET Core Web API, Entity Framework Core (Code-First Migrations)
- **Database:** PostgreSQL (running locally via Docker Compose)
- **Testing (`/tests/GroWealth.Tests`):** xUnit (Unit tests + Integration tests with Testcontainers later)
- **CI/CD (from Phase 1):** GitHub Actions (automated build, unit tests, and code formatting check on every PR/push to `main`)
- **Frontend (`/frontend`):** React + Vite + TypeScript + Tailwind CSS + Recharts (AI-generated in Full Agent Mode per `GEMINI.md` Zone 2)
- **Cloud (Phase 4):** Microsoft Azure (Container Apps + managed PostgreSQL)

## Architecture: Feature (Vertical Slice) Architecture
Single backend project (`GroWealth.Api`) organized by business features to avoid unnecessary boilerplate while keeping strict separation of concerns:
- `Domain/` – Core entities (`Portfolio`, `Asset`, `Transaction`, `ValuationModel`), enums, and pure financial math/valuation logic (`decimal` precision, UTC dates).
- `Database/` – `AppDbContext`, EF Core entity configurations (`IEntityTypeConfiguration`), and migrations.
- `Features/` – Self-contained vertical slices (each folder holds its Endpoint/Controller, Request/Response DTOs, Validator, and Handler/Service):
  - `Features/Transactions/` (manual CRUD + CSV import)
  - `Features/Portfolio/` (holdings, average buy price, allocation, P&L)
  - `Features/Brokers/Trading212/` (API sync client)
  - `Features/Valuations/` (DCF & multiples engine)
- `Common/` – Shared middleware (`ProblemDetails`), exceptions, and helpers.

## Data Strategy
1. **Broker Transactions (Hybrid):**
   - **Primary (Phase 2):** CSV statement importer for Trading 212 using an extensible `ITransactionImporter` interface (allows adding XTB/IBKR later) with idempotency (preventing duplicate imports).
   - **Secondary (Phase 3):** Trading 212 Public API (v0 beta) integration for automated syncing of open positions, orders, and dividends (handling HTTP Basic Auth, cursor pagination, and strict per-account rate limits; tested against Trading 212 Demo environment first).
2. **Market & Fundamental Data (Phase 3):**
   - External financial data provider (e.g., Finnhub / Financial Modeling Prep / Yahoo Finance) via typed `HttpClient` with resilience (Polly) and caching for live prices and DCF inputs.

## Development Roadmap

### Phase 1: Foundation, CI/CD & First Visual Slice (Weeks 1–2)
- [ ] Create `.NET` solution (`GroWealth.Api` + `GroWealth.Tests`) and `docker-compose.yml` for PostgreSQL
- [ ] Set up **GitHub Actions CI pipeline** (restore, build, `dotnet test` on every PR and push)
- [ ] Configure EF Core (Npgsql), create core entities (`Asset`, `Transaction`), run first migration
- [ ] Build initial `Features/Transactions` endpoints (GET/POST) + Swagger/OpenAPI
- [ ] Bootstrap `/frontend` (React + Vite + Recharts) connected to local API (with CORS configured) to display transactions and a basic portfolio allocation chart

### Phase 2: Real Portfolio Data & Analytics (Weeks 3–5)
- [ ] Implement **Trading 212 CSV Importer** (`Features/Transactions/ImportCsv`) with duplicate detection
- [ ] Build `Features/Portfolio` analytics (cost basis, average buy price, position weights, dividend totals, realized/unrealized P&L)
- [ ] Write thorough **xUnit unit tests** covering financial math and CSV parsing edge cases
- [ ] Expand `/frontend` dashboard with custom charts (sector/asset allocation, dividend timeline, portfolio value over time)

### Phase 3: External APIs & Valuation Engine (Weeks 6–9)
- [ ] Integrate **Trading 212 Public API** (Demo -> Live) with `BackgroundService` sync, cursor pagination, and rate-limit handling
- [ ] Integrate external market price API with caching (`HybridCache` / Redis)
- [ ] Build **Valuation Engine** (`Features/Valuations`): DCF and P/E models with Bear / Base / Bull scenarios + unit tests
- [ ] Add integration tests using **Testcontainers** (PostgreSQL) wired into GitHub Actions CI

### Phase 4: Production Readiness & Azure Cloud (Weeks 10–12)
- [ ] Add JWT authentication, FluentValidation, global `ProblemDetails` error handling, Serilog, and `/health` endpoint
- [ ] Add `Dockerfile` and GitHub Actions CD workflow for automated deployment to **Microsoft Azure**
- [ ] Finalize English `README.md` with architecture overview, live demo link, and Architectural Decision Records (ADRs)
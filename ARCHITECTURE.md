# Design Architecture: Medical Procurement Open Data Dashboard

This document outlines the proposed architecture for the Medical Procurement PoC, focusing on a zero-cost, scalable, and high-performance stack.

## 1. System Overview
The system follows a classic 3-tier architecture designed for read-optimized analytics.

- **Frontend:** React-based dashboard for stakeholders.
- **Backend:** NestJS REST API for data orchestration.
- **Database:** PostgreSQL for relational data storage.
- **Infrastructure:** Managed via CI/CD (GitHub -> Vercel/Render).

---

## 2. Database Design (Relational Schema)
Using **PostgreSQL** with **Prisma ORM**. The schema is designed to normalize data from inconsistent Excel sources.

### Proposed Entities:
- **`Region`**: Geographic categorization.
  - `id`, `name`.
- **`Facility` (Заклад)**: The hospital or storage location.
  - `id`, `name`, `regionId` (FK).
- **`Drug` (Медичний виріб)**: Catalog of medical supplies.
  - `id`, `genericName` (Назва позиції), `tradeName` (Торгова назва), `unit`.
- **`StockBalance` (Залишки)**: The core fact table.
  - `id`, `drugId` (FK), `facilityId` (FK), `quantity`, `expirationDate`, `updatedAt`.

---

## 3. Backend Architecture (NestJS)
The backend is structured into domain-driven modules.

### Components:
- **`PrismaModule`**: Provides a singleton client for DB access.
- **`ReportsModule`**:
  - `GET /api/balances`: Supports searching by drug name and filtering by region.
  - `GET /api/balances/expiring`: Specialized endpoint for the "Killer Feature" (expiration alerts).
- **`ImportService` (Local)**:
  - Uses `exceljs` to parse raw XLSX files.
  - Maps rows to the relational schema using Prisma.
  - Handles basic data cleaning (trimming strings, parsing dates).

---

## 4. Frontend Architecture (React + Vite)
Focuses on "Time to Insight" for the user.

### Stack:
- **Styling**: Tailwind CSS for rapid UI development.
- **Data Grid**: `TanStack Table` for high-performance sorting and filtering.
- **State Management**: `TanStack Query` (React Query) for caching API responses and handling "stale-while-revalidate" logic.

### Views:
- **Analytics Dashboard**:
  - **Search Bar**: Debounced global search.
  - **Region Filter**: Multi-select or dropdown.
  - **Highlighted Table**: Rows color-coded by expiration risk (e.g., Red for <30 days).

---

## 5. Infrastructure & DevOps
Utilizing free-tier PaaS for zero-cost hosting.

| Tier | Provider | Responsibility |
| :--- | :--- | :--- |
| **Database** | Neon.tech | Serverless Postgres (Auto-scaling). |
| **Backend** | Render.com | Node.js hosting with GitHub integration. |
| **Frontend** | Vercel | Static hosting and Edge Network. |
| **VCS** | GitHub | Source control and automated deployment triggers. |

---

## 6. Data Flow
1. **Source**: Raw Excel files (3 files).
2. **Ingestion**: Local NestJS seed script parses and pushes to Neon DB.
3. **API**: NestJS fetches data via Prisma, applying filters.
4. **Consumption**: React Dashboard fetches data and renders interactive visualizations.

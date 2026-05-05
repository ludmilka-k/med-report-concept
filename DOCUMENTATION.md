# Technical Requirements & Implementation Plan: Medical Procurement Dashboard

## 1. Technical Requirements

### 1.1 Functional Requirements (FR)
- **FR1: Data Ingestion (Seed Script):** A local CLI script to parse XLSX files and populate the PostgreSQL database.
- **FR2: Centralized Dashboard:** A single-page view displaying medical supply balances across facilities.
- **FR3: Advanced Filtering:** Ability to filter data by `Region` (Регіон) via dropdown.
- **FR4: Global Search:** Real-time search by `Drug Name` (Назва позиції) or `Trade Name` (Торгова назва).
- **FR5: Visual Alerts:** Automated highlighting of rows for items expiring within 30 days (Expiration Risk).
- **FR6: REST API:** Backend endpoints to serve data to the frontend:
  - `GET /api/balances`: Fetch all balances with support for search and region filters.
  - `GET /api/balances/expiring`: Fetch only items meeting expiration risk criteria.

### 1.2 Non-Functional Requirements (NFR)
- **NFR1: Zero-Cost Infrastructure:** The entire stack must run on free tiers (Neon, Render, Vercel).
- **NFR2: Performance:** Search and filter operations must return results in under 2 seconds.
- **NFR3: Scalability:** The database schema must be normalized to support future expansions beyond the initial 3 Excel sources.
- **NFR4: Security:** Basic environment variable management for database credentials.
- **NFR5: Maintainability:** Use Prisma ORM for type-safety and structured migrations.

### 1.3 Technology Stack
- **Database:** PostgreSQL (Hosted on Neon.tech).
- **ORM:** Prisma.
- **Backend:** NestJS (Node.js framework).
- **Frontend:** React + Vite + Tailwind CSS.
- **State Management & Data Fetching:** TanStack Query (React Query).
- **Data Visualization:** TanStack Table.
- **Excel Processing:** `exceljs` or `xlsx` library.

---

## 2. Step-by-Step Implementation Tasks

### Phase 1: Infrastructure & Database Layer
- [ ] **Task 1.1: Database Provisioning**
  - Create a project on Neon.tech.
  - Generate connection string and save to `.env`.
- [ ] **Task 1.2: Prisma Initialization**
  - Install `@prisma/client` and `prisma` CLI.
  - Run `npx prisma init`.
- [ ] **Task 1.3: Schema Definition**
  - Define `Region`, `Facility`, `Drug`, and `StockBalance` models in `schema.prisma`.
  - Establish relations (Region -> Facility -> StockBalance, Drug -> StockBalance).
- [ ] **Task 1.4: Database Migration**
  - Run `npx prisma migrate dev --name init` to create tables.

### Phase 2: Data Ingestion Engine
- [ ] **Task 2.1: Excel Parser Setup**
  - Install `exceljs` library.
  - Create `ImportService` in NestJS.
- [ ] **Task 2.2: Mapping Logic**
  - Develop a mapping function to normalize raw Excel columns to Prisma entities.
  - Handle data cleaning (trimming, date parsing).
- [ ] **Task 2.3: Seed Script Execution**
  - Implement a `seed.ts` file that uses `ImportService` to populate the DB from sample XLSX files.
  - Verify data integrity via Prisma Studio.

### Phase 3: Backend REST API
- [ ] **Task 3.1: Core Module Setup**
  - Create `PrismaModule` to share the Prisma client across the app.
- [ ] **Task 3.2: Reports Module Development**
  - Generate `ReportsController`, `ReportsService`, and `ReportsModule`.
- [ ] **Task 3.3: Implement `GET /api/balances`**
  - Add logic for `where` filters (search string, region ID).
  - Include related entities (Facility, Drug, Region) in the response.
- [ ] **Task 3.4: Implement Expiration Logic**
  - Develop the `GET /api/balances/expiring` endpoint with date-based filtering.

### Phase 4: Frontend Development
- [ ] **Task 4.1: Frontend Scaffolding**
  - Initialize React with Vite.
  - Install Tailwind CSS and configure `tailwind.config.js`.
- [ ] **Task 4.2: API Integration**
  - Setup `axios` instance and TanStack Query provider.
  - Create hooks for fetching balances.
- [ ] **Task 4.3: UI Components**
  - Build `SearchBar` with debouncing.
  - Build `RegionFilter` dropdown.
  - Implement the main data grid using `TanStack Table`.
- [ ] **Task 4.4: Conditional Styling**
  - Implement Tailwind logic to color rows red if `expirationDate` is < 30 days from now.

### Phase 5: Deployment & Final Polish
- [ ] **Task 5.1: Backend Deployment**
  - Push code to GitHub.
  - Deploy to Render.com and configure `DATABASE_URL`.
- [ ] **Task 5.2: Frontend Deployment**
  - Deploy to Vercel.
  - Set `VITE_API_URL` environment variable.
- [ ] **Task 5.3: Verification**
  - Perform end-to-end testing on the live environment.
  - Finalize documentation and user guide.

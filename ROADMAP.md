# Proof of Concept (PoC) Strategy: Medical Procurement Open Data Dashboard

**Goal:** Build a zero-cost, high-impact functional prototype to validate the idea, demonstrate value to stakeholders, and secure grant funding for full-scale development.

---

## 1. The "Pitch" Strategy
For this PoC, the focus is not on generating revenue, but on **Proof of Value**. The objective is to secure a grant (e.g., USAID, Renaissance Foundation, or other civic tech funds).

* **The Hook:** Show the audience the 3 messy Excel files. Ask: *"How long does it take to find out how much Ibuprofen in the Kyiv region expires next month?"* (Answer: Hours of manual work).
* **The Solution:** Open the live PoC dashboard. Type "Ibuprofen", filter by "Kyiv" and "Expires < 30 days". Get the answer in **2 seconds**.
* **The Ask:** Use this demonstration to pitch for seed funding to cover professional hosting, security audits, and full-time development.

---

## 2. Zero-Cost Infrastructure Stack
We will utilize generous free-tier Platform-as-a-Service (PaaS) providers to host the chosen tech stack at $0 cost for the prototype phase.

| Component | Technology              | Free Hosting Provider | Free Tier Limits (Perfect for PoC) |
| :--- |:------------------------| :--- | :--- |
| **Database** | PostgreSQL              | **Neon.tech** or **Supabase** | 500 MB limit (Text data from sample Excel files will use <20 MB). |
| **ORM** | Prisma                  | *Built into Backend* | N/A (Runs inside the NestJS app). |
| **Backend** | NestJS                  | **Render.com** | Free Web Service. *(Note: Spins down after 15 mins of inactivity; takes ~30s to wake up on first load).* |
| **Frontend** | React + Vite + Tailwind | **Vercel** or **Netlify** | Completely free, high bandwidth, seamless GitHub CI/CD integration. |

---

## 3. Laser-Focused Features (Scope limitation)
To move fast, **do not build** user authentication, complex admin panels, or automated web scrapers yet. Focus entirely on **Read-Only Analytics**.

### Step 1: The "Seed" Script (Local Execution)
Instead of building a file-upload UI, write a one-time local NestJS script using the `xlsx` or `exceljs` library:
1. Parse a small sample of the 3 XLSX files (e.g., one region or one quarter).
2. Use Prisma to normalize and map the data.
3. Push the clean data to the free PostgreSQL database.

### Step 2: The "Killer" Frontend Views
Build only two screens to prove your point during the presentation:
1. **The "Live Balances" Table (Залишки):**
    * A clean React table displaying `Торгова назва`, `Заклад`, and `Залишок на дату`.
    * **Highlight Feature:** A sorting button for `Термін придатності` (Expiration date) that highlights expiring drugs in red using Tailwind classes.
2. **The Search & Filter Bar:**
    * Global search by `Назва позиції` (Drug Name).
    * Dropdown filter by `Регіон` (Region).

---

## 4. Implementation Roadmap (2 Weeks)

### Week 1: Data & Backend
- [ ] Set up a free **Neon.tech** Postgres database and get the connection string.
- [ ] Initialize **NestJS** and **Prisma**; configure the `.env` file.
- [ ] Create the Prisma Schema mapping the 3 Excel tables into relational entities.
- [ ] Run the local seed script to populate the database.
- [ ] Write a REST endpoint (e.g., `GET /api/drugs/expiring`) with basic Prisma queries.
- [ ] Deploy the NestJS app to **Render.com** via GitHub repository connection.

### Week 2: Frontend & Polish
- [ ] Initialize a **React** app (using Vite) and install **Tailwind CSS**.
- [ ] Fetch data from the live Render NestJS API.
- [ ] Display the data using standard HTML tables styled with Tailwind (or a lightweight library like `TanStack Table`).
- [ ] Deploy the React app to **Vercel**.
- [ ] Test the live URL and prepare the presentation flow.

---
*Document prepared for Civic Tech Initiative - Medical Logistics Transparency.*

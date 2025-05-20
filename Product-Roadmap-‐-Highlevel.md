# Treasury Trove – Product Roadmap

## Phase 1: MVP – Core Expense Tracking & Usability
**Timeline:** Months 1–3  
**Goal:** Deliver core value to early users: track income/expenses, view summaries, and replace spreadsheets.

### Microservices in Scope:
- Auth Service (JWT / Keycloak / Firebase Auth)
- User & Group Service
- Transaction Service
- Export Service
- API Gateway / BFF

### Key Features:
- **User registration and login**
  - Secure signup, login, and logout
  - Join/create a group on first login
- **Group creation and role management**
  - Invite others by email
  - Roles: Treasurer (edit), Viewer (read-only)
- **Expense & income entry**
  - Amount, date, category, description, receipt (optional)
- **Transaction history**
  - Table view with filter/sort by category/date
- **Monthly summaries**
  - Display totals by month and category
- **CSV/PDF export**
  - Downloadable reports for date ranges

### Success Metrics:
- 90% of users log at least 3 transactions within first 30 days
- 70%+ adoption of PDF export feature

---

## Phase 2: Collaboration, Compliance & Customisation
**Timeline:** Months 4–6  
**Goal:** Deepen functionality to support collaboration, accountability, and continuity.

### New/Extended Microservices:
- Audit Log Service (event-driven from core services)
- Notification Service
- Settings & Preferences Service
- Extend Group Service for deeper role/permission logic

### Key Features:
- **Multi-user collaboration**
  - Add multiple treasurers, view team activity
- **Audit logs**
  - Track who added/edited what and when
- **Email notifications**
  - Invites, monthly summary reports, export confirmations
- **Custom transaction categories**
  - User-defined categories for tracking specific budgets
- **Default templates**
  - Prebuilt templates for common activities (e.g., “Bake Sale”)

### Success Metrics:
- 30% of groups have >1 active user
- 80% of edits and exports are logged in audit trail

---

## Phase 3: Scaling, Automation & Insights
**Timeline:** Months 7–12  
**Goal:** Reduce manual overhead, add automation, and support larger or more sophisticated groups.

### New Services:
- Budget Service
- Bank Feed Integration Service (Open Banking/Plaid)
- Analytics/Telemetry Service
- Permission/Role Management Service (if not embedded in Auth)

### Key Features:
- **Budgets & spend tracking**
  - Set budget by category or term; compare vs actuals
- **Recurring entries**
  - Automatically log repeated items (e.g., monthly subscriptions)
- **Bank feed sync (opt-in)**
  - Auto-import transactions and flag unmatched entries
- **Spending insights dashboard**
  - Charts for top expense categories, net surplus trends, etc.
- **Custom permissions**
  - Fine-grained role control: approve-only, export-only, etc.

### Success Metrics:
- 50% of active groups use budgets or insights
- 2,000 groups onboarded
- Exported reports used in >75% of year-end handovers

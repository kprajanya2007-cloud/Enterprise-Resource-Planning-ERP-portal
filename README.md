NexusERP — Enterprise Resource Planning Portal

 Problem Statement
Small and mid-sized enterprises in India often rely on disconnected spreadsheets and fragmented tools to manage inventory, procurement, finance, and human resources. This leads to delayed approvals, stockouts, manual reconciliation errors, and limited real-time visibility across branches. **NexusERP** unifies core business operations into a single, responsive web portal tailored for Indian legal entities, INR (`₹`) currency formatting, and GST compliance.

---

 Features
Executive Dashboard:
  - Live-calculated KPI cards (Revenue, Inventory Valuation, Open Purchase Orders, Active Workforce).
  - Interactive **6 Months / 1 Year** Revenue vs. Expenses comparison chart with hover tooltips.
  - Actionable **Approval Queue** to approve or reject pending Purchase Orders in real time.
  Inventory & Warehouse Management:
  - Real-time stock tracking across SKUs, categories, and warehouse locations.
  - Instant `+` / `-` stock adjustments and modal form to add new inventory items with automatic low-stock threshold alerts.
  Procurement & Vendor Management
  - Create and track Purchase Orders (POs) with vendor details and GST metadata.
  - **Goods Receipt Note (GRN)** workflow: Marking a PO as *Received* automatically replenishes the linked inventory SKU and posts a debit entry to the Finance General Ledger.
- **Finance & General Ledger**:
  - Live tracking of total receivables, payables, and net cash flow in INR (`Lakhs` / `Crores`).
  - Automated double-entry ledger updates triggered by GRN completions and payroll runs.
- **HR & Payroll**:
  - Employee directory with department, role, attendance, and CTC details.
  - One-click **Run Monthly Payroll** workflow that disburses pending salaries and logs the payroll batch in the General Ledger.
- **Global Search & Multi-Entity Support**:
  - Top search bar that filters records across modules simultaneously.
  - Switch between Indian branch entities (Bengaluru, Pune, Kochi).

---

Tech Stack
- **Frontend**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: Tailwind CSS (via CDN)
- **Icons & Typography**: Lucide Icons / Font Awesome & Inter Google Font

live
https://enterprise-resource-planning-erp-po.vercel.app

## How to Run Locally
1. Clone or download the repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/nexus-erp.git

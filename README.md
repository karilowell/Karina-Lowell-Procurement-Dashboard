# Procurement Dashboard (Zip/Ariba-style)

## Context
This workspace (`cprocurement.md`) is set up as an AI procurement agent environment for reviewing PRs, POs, invoices, and contracts, with output meant to land in an `output/` folder. The user wants a visual, interactive procurement dashboard — similar to Zip or Ariba — with spend/category tiles and browsable catalogs (Software, Hardware, Professional Services, etc.), aimed at procurement operations and sourcing staff. The repo is currently empty (no app scaffold, no framework chosen), so this is a greenfield build.

Per the clarifying questions, the user wants:
- **Delivery**: a single self-contained interactive Artifact (not a full codebase/project scaffold)
- **Data**: realistic mock data, hardcoded into the page
- **Scope**: dashboard tiles + catalog browsing **and** a requisition workflow (cart → submit request) **and** approvals / PO / invoice tracking views

## Approach

Build one self-contained HTML file (vanilla HTML/CSS/JS — no external CDN/frameworks allowed in Artifacts) with four views switched via top navigation tabs, all sharing in-memory state on the page:

1. **Dashboard** — KPI stat tiles (Total spend YTD, Open POs, Pending approvals, Active requisitions, Budget utilization, Avg cycle time) plus a grid of category tiles (Software, Hardware, Professional Services, Marketing, Facilities, IT Services, Travel, Office Supplies), each showing spend vs. budget, # active vendors, # catalog items, and a small trend sparkline. Clicking a category tile jumps to Catalog filtered to that category.

2. **Catalog** — grid of catalog items (name, vendor, category, unit price, icon/badge) with a category filter and search box. Each item has an "Add to request" control with quantity. A persistent cart drawer/badge shows item count and subtotal.

3. **Requests & Approvals** — cart review → submit form (requester, cost center, justification) creates a new requisition that appears in a requests table alongside pre-seeded mock requests, each with status (Pending / Approved / Rejected) and an approval stage indicator.

4. **POs & Invoices** — table views of mock Purchase Orders (status: open/partially received/closed) and Invoices (status: pending/matched/paid), with status filters, tied loosely to categories/vendors used elsewhere for consistency.

Design/build process:
- Load the `dataviz` skill before building the KPI tiles, sparklines, and category charts, so stat tiles and colors follow the validated system.
- Load the `artifact-design` skill before writing the HTML, to calibrate layout, typography, and light/dark theming.
- State (cart contents, newly submitted requests) lives in plain JS variables + DOM re-rendering — no backend, no persistence capability needed (single-session demo/prototype).
- All mock data (categories, catalog items, vendors, requests, POs, invoices) defined as JS arrays/objects at the top of the script for easy future editing.

## Files
- Create `output/` folder (per this workspace's stated convention for deliverables) and write the dashboard to `output/procurement-dashboard.html`.
- Publish that file via the Artifact tool (favicon, title, description) once built.
- After publishing, open the resulting Artifact URL in the user's default browser (e.g. `Start-Process <url>`) so they can see it immediately without extra steps.

## Verification
- Open the published artifact and manually click through all four tabs.
- Confirm category tile click filters the Catalog view correctly.
- Add 2–3 catalog items to the cart, adjust quantity, submit a requisition, and confirm it appears in the Requests table with "Pending" status.
- Filter POs and Invoices by status and confirm counts/tiles update accordingly.
- Toggle OS light/dark mode (or check both `prefers-color-scheme` branches) to confirm theming holds up.
- Check responsive behavior (resize artifact width) — tiles/tables should reflow without horizontal page scroll.

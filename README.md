# SaaS Admin and Workspace

A multi-tenant B2B SaaS administration and workspace shell built with vanilla HTML, CSS, and JavaScript, bundled with Vite. It includes a welcome landing page, collapsible sidebar shell, organization switcher, 11 interactive admin views, command palette, keyboard navigation, and client-side `localStorage` persistence.

> **Note:** All data is seeded locally in the browser and persists under the `localStorage` key `workspace.admin.v2`. No backend server or API keys are required, and you can reset to the default seed state anytime from the sidebar.

---

## Features & Views

The app opens on a welcome landing page (`#/`, `#/welcome`, or `#/landing`). Entering the app launches the main workspace shell with hash-based routing across 11 views:

| Section | View | Route | Key Capabilities |
| :--- | :--- | :--- | :--- |
| **Workspace** | Overview | `#/overview` | Health KPIs, active seats, API/storage quota meters, 14-day API throughput chart, recent activity feed, and onboarding checklist |
| **Workspace** | Analytics | `#/analytics` | Interactive SVG donut, grouped bar, and multi-series line charts with scope/range filters, hover tooltips, series toggles, and CSV export |
| **Workspace** | Organizations | `#/tenants` | Filterable and sortable tenant directory, plan/MRR/status management, bulk actions, saved filter views, 4-step provisioning wizard, and Tenant Impersonation Drawer |
| **Workspace** | Billing | `#/billing` | Current plan details, interactive seat/billing-cycle estimator, payment profile management, metered usage breakdown, invoice history, Invoice Receipt Drawer, and CSV export |
| **Delivery** | Feature Flags | `#/flags` | Environment toggle matrix (`dev` / `staging` / `prod`), percentage rollout sliders (with 25% quick rollout), tenant-level overrides, and automatic audit recording |
| **Delivery** | API & Webhooks | `#/developers` | Scoped API key lifecycle with one-time secret reveal, webhook endpoint registry, HMAC secret rotation, test pings, and delivery logs with payload inspector and replay |
| **Delivery** | Integrations | `#/integrations` | Filterable B2B connector directory with slide-over configuration drawer and SCIM external group-to-RBAC role mapping matrix |
| **Governance** | Users & Access | `#/rbac` | Member table with bulk actions, pending invitations with copyable invite links, custom role creator, and live `Read` / `Write` / `Admin` / `Billing` permission matrix |
| **Governance** | Audit Log | `#/audit` | Multi-facet filtering (category, outcome, scope, actor, date range), saved filter views, density/column toggles, JSON before/after Diff Viewer Drawer, RFC-4180 CSV export, and natural-language Audit Assist |
| **Governance** | Alerts & Rules | `#/alerts` | Threshold rule builder with live test triggers, channel routing matrix (`in_app`, `email`, `chat`, `webhook`), and filterable alert history with acknowledge/resolve actions |
| **System** | Workspace Settings | `#/settings` | General branding, domain/subdomain config, security policies (SSO/2FA, session timeout, IP allowlist, audit retention), and Danger Zone with typed-name confirmation modals |

### Additional Shell Capabilities
- **Org Switcher & Impersonation**: Switch between 4 seeded workspaces (`Workspace Alpha`, `Workspace Beta`, `Workspace Gamma`, `Workspace Delta`) or launch a support impersonation session with a persistent banner.
- **Command Palette & Drawers**: Quick navigation and actions via `Cmd/Ctrl + K`, Notification Center drawer, Account & active sessions drawer, 4-step tenant onboarding wizard, and keyboard shortcuts modal.
- **Local Natural-Language Audit Query (`js/ai_audit.js`)**: Parses free-text queries (outcome, category, environment, time window, tenant, and actor) into structured filters over live audit logs and flags anomalies such as denied RBAC mutations, `prod`/`staging` flag parity drift, high quota utilization, and disabled MFA. *(Runs entirely client-side using deterministic parsing; no external LLM requests are made.)*
- **Responsive Layout**: Collapsible left sidebar on desktop and a sticky top bar with slide-out navigation drawer on mobile.

---

## Keyboard Shortcuts

Inside the workspace shell (ignored when typing in form fields):

| Shortcut | Action |
| :--- | :--- |
| `Cmd + K` / `Ctrl + K` | Open Command Palette |
| `[` | Collapse / expand left sidebar |
| `?` | Open keyboard shortcuts guide |
| `Esc` | Close active modal, drawer, dropdown, popover, or mobile nav |
| `G` then `O` | Go to Overview |
| `G` then `N` | Go to Analytics |
| `G` then `T` | Go to Organizations |
| `G` then `B` | Go to Billing |
| `G` then `F` | Go to Feature Flags |
| `G` then `D` | Go to API & Webhooks |
| `G` then `I` | Go to Integrations |
| `G` then `U` | Go to Users & Access |
| `G` then `A` | Go to Audit Log |
| `G` then `R` | Go to Alerts & Rules |
| `G` then `S` | Go to Workspace Settings |

---

## Getting Started

### Prerequisites
- Node.js (or Bun)

### Install & Run

```bash
npm install
npm run dev
```

The development server starts on `http://localhost:3000` (bound to `0.0.0.0`).

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts Vite dev server on port `3000` |
| `npm run build` | Builds the application into `dist/` (copies static CSS/JS files via custom Vite plugin) |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs `tsc --noEmit` to type-check `vite.config.ts` |

---

## Project Structure

```text
.
├── css/
│   ├── tokens.css             # Design tokens (palette, typography, spacing, radii, motion)
│   └── app.css                # Component, layout, table, drawer, and responsive styles
├── js/
│   ├── store.js               # Reactive client store, seed data, and localStorage persistence
│   ├── ai_audit.js            # Client-side natural-language audit parser & anomaly analyzer
│   ├── ui.js                  # Shared UI primitives, sidebar/mobile chrome, drawers, Cmd+K, CSV export
│   ├── app.js                 # Hash router, shell chrome bindings, and global keyboard shortcuts
│   ├── views_landing.js       # Welcome landing page
│   ├── views_overview.js      # Overview dashboard
│   ├── views_analytics.js     # Interactive SVG telemetry charts
│   ├── views_tenants.js       # Organizations / tenant directory & impersonation
│   ├── views_billing.js       # Billing, estimator, and invoice receipts
│   ├── views_flags.js         # Feature flags & staged rollouts
│   ├── views_developers.js    # API keys & webhooks
│   ├── views_integrations.js  # Integrations catalog & SCIM mappings
│   ├── views_rbac.js          # Users, invitations & RBAC matrix
│   ├── views_audit.js         # Audit log, AI assist overlay & JSON diff viewer
│   ├── views_alerts.js        # Alert rules, routing matrix & history
│   └── views_settings.js      # Workspace settings, security policies & danger zone
├── index.html                 # Entry point loading fonts, stylesheets, and module scripts
├── index.css                  # Empty root stylesheet placeholder
├── metadata.json              # App name and description metadata
├── package.json               # Scripts and dependencies
├── tsconfig.json              # TypeScript config for Vite configuration
└── vite.config.ts             # Vite MPA config with static asset copy plugin
```

---

## Architecture & State

- **Global Namespaces**: Scripts are loaded in order in `index.html` and attach their APIs to `window`:
  - `window.LoamStore` — State management, subscriptions, audit recording, and CRUD actions for every module.
  - `window.LoamAI` — Natural-language audit query parser (`runNaturalQuery`) and anomaly detector (`analyzeAnomalies`).
  - `window.LoamUI` — Shared rendering helpers, SVG icons, modals/drawers, Command Palette, notifications, onboarding wizard, and RFC-4180 CSV exporter.
  - `window.LoamLanding` & `window.LOAM_VIEWS` — View renderers keyed by route ID.
  - `window.LoamApp` — Hash router (`navigate`, `rerender`, `getCurrentRoute`).
- **Persistence & Hydration**: `store.js` reads/writes JSON to `localStorage.getItem('workspace.admin.v2')` with a safe in-memory fallback. When loading an older saved object with `version === 2`, any missing top-level collections are automatically hydrated from `createSeedState()`.
- **Build Pipeline**: `vite.config.ts` uses `appType: 'mpa'` and `base: './'`. Its `aisSyncStaticAndImportmapPlugin` copies non-HTML/non-TS files (including `css/` and `js/`) into `dist/` after bundling so relative `<link>` and `<script>` references continue working in production builds.

---

## Design System (`css/tokens.css`)

The UI uses a flat, high-contrast design language with **zero gradients**, **zero blur/glass effects**, and **zero drop-shadow separators**:

- **Surfaces & Palette**: Soil `#1E2A27`, Moss `#2C382F`, Paper `#EEEBE4`, Sand `#E8E1D0`, Bone `#E0E0D6`, Chartreuse `#D4E07D`, Terracotta `#DD7339`, Lilac `#E0C0D9`, Oxblood `#764135`, Hairline `#545F5C`, Sub-footer `#24302A`, Muted `#414D37`.
- **Typography**: `Urbanist` (UI/headings), `Newsreader` (editorial accents), and `IBM Plex Mono` (JSON diffs, tokens, and IP addresses).
- **Geometry**: Uniform `20px` radius on cards, slabs, callouts, and drawers; `9999px` pill radius for capsules, chips, and inputs.

---

## Dependencies

- `vite` (`^8.3.0`) — Development server and production bundler.
- `@google/genai` (`^2.4.0`) — Installed in `package.json` (not currently imported by the client-side scripts).
- `typescript` (`^7.0.2`) & `@types/node` (`^22.14.0`) — Dev dependencies for `vite.config.ts` type checking.

---

## Resetting Demo Data

To restore the default organizations, members, flags, invoices, webhooks, alerts, and audit logs, click the reset control in the sidebar or clear the `workspace.admin.v2` key from browser `localStorage`.

# LifeLink — Blood Donation Management System

A complete, frontend-only blood donation platform built for **CSCI426**. LifeLink connects
voluntary donors, hospitals, blood banks and patients in one place: donors register once,
hospitals publish requests, coordinators match donations, and blood bank inventory is visible
across the network.

The project is a React single-page application with a public website and a multi-page
coordinator dashboard. All data is stored in the browser, so every action survives a refresh.

---

## Quick start

```bash
npm install
npm run dev
```

Open **http://localhost:5173**.

```bash
npm run build     # production build into dist/
npm run preview   # preview the production build
```

Requires Node.js 18+.

---

## Tech stack

| Concern        | Choice                                            |
| -------------- | ------------------------------------------------- |
| UI library     | React 18 (function components + hooks)            |
| Build tool     | Vite 6                                            |
| Styling        | Tailwind CSS 3.4 (custom design tokens)           |
| Routing        | React Router DOM 6                                |
| Icons          | Lucide React                                      |
| Charts         | Hand-built SVG donut chart + CSS progress bars    |
| State          | React Context + `useReducer`                      |
| Persistence    | `localStorage` (no backend, no auth, no database) |

---

## Pages and routes

### Public website

| Route             | Page            | What it does                                                                 |
| ----------------- | --------------- | ---------------------------------------------------------------------------- |
| `/`               | Home            | Hero with live inventory, stats, process steps, blood types, latest requests |
| `/about`          | About           | Mission, vision, objectives, impact metrics                                  |
| `/services`       | Services        | Six services, audiences, emergency call-to-action                            |
| `/find-blood`     | Find Blood      | Search and filter open requests, ABO/Rh compatibility toggle                 |
| `/become-a-donor` | Become a Donor  | Validated registration form, eligibility guide, donor directory              |
| `/requests`       | Blood Requests  | Full request board with filters, create/fulfil/delete actions                |
| `/contact`        | Contact         | Validated contact form, contact cards, location panel, social links          |
| `*`               | Not Found       | Styled 404 with helpful links                                                |

### Coordinator dashboard

| Route                     | Page         | Highlights                                                                     |
| ------------------------- | ------------ | ------------------------------------------------------------------------------ |
| `/dashboard`              | Overview     | KPI cards, inventory bars, donor donut chart, recent requests/donors, urgent alerts, upcoming appointments |
| `/dashboard/donors`       | Donors       | Searchable directory, filters, table + mobile cards, CSV export, delete        |
| `/dashboard/requests`     | Requests     | Stats, filters, table + cards, create request modal, fulfil/reopen, delete, CSV export |
| `/dashboard/inventory`    | Inventory    | Units per type, stock thresholds, +/− controls, restock actions, distribution  |
| `/dashboard/appointments` | Appointments | Schedule visits, mark completed/cancelled, filter, delete                      |

Dashboard routes are wrapped in `DashboardLayout` (persistent sidebar, top bar, mobile drawer).
Public routes are wrapped in `PublicLayout` (top info bar, navbar, footer).

---

## Features

**Donors**
- Registration with full client-side validation (name, email, phone, age 18–65, blood type,
  city, address, donation history, consent).
- First-time donor option skips the last-donation date.
- Generated donor IDs (`DNR-1001`, `DNR-1002`, …) and a registration success card.
- Donor directory with search, show-more, and removal confirmation.

**Requests**
- Create requests with patient, blood type, units, urgency, hospital, city, needed-by date and
  contact details. Critical requests are surfaced first everywhere.
- Fulfil, reopen, and delete requests with toast feedback and confirmation dialogs.
- Public request board and Find Blood page share the same live data.
- Compatibility toggle shows every patient type a donor's blood can help.

**Inventory**
- Per-type units with healthy / low / critical thresholds (≤ 20 low, ≤ 8 critical, 60 target).
- Increment/decrement, restock to target, and "restock all low stock" actions.
- Inventory changes propagate instantly to the public site and dashboard.

**Appointments**
- Schedule a visit for a registered donor at a partner donation center.
- Statuses: scheduled, completed, cancelled; sorted by next visit.
- Validation blocks empty or past-dated appointments.

**Platform**
- Toast notifications for success, info and error states.
- Accessible modals (Escape to close, focus handling, backdrop click), confirm dialogs.
- CSV export for donors and requests.
- Sticky navbar, mobile menu, dashboard drawer, scroll restoration, per-page document titles.
- Fully responsive: verified with no horizontal overflow at 390 px, 768 px and 1440 px.
- Demo data seeded relative to today's date, so the dashboard always looks current.

---

## Folder structure

```
src/
├── assets/                 # logo.svg
├── components/
│   ├── blood/              # BloodTypeBadge, RequestCard, RequestDetailsModal
│   ├── dashboard/          # InventoryBars, DonutChart, tables, urgent + appointment panels
│   ├── donors/             # DonorCard
│   ├── forms/              # DonorForm, RequestForm, AppointmentForm, ContactForm
│   ├── home/               # Hero, StatsStrip, ProcessSteps, BloodTypesSection, LatestRequests, CTASection
│   ├── layout/             # Navbar, Footer, Logo, ScrollToTop
│   └── ui/                 # Button, Input, Select, Textarea, FormField, Card, Modal, Badge,
│                           # SearchBar, EmptyState, SectionHeading, PageHero, StatCard, Toaster, …
├── context/                # AppDataContext (all data + actions), ToastContext
├── dashboard/              # Overview, Donors, Requests, Inventory, Appointments
├── data/                   # constants, seed donors/requests/inventory/appointments
├── hooks/                  # useDocumentTitle, useLockBodyScroll, useClickOutside
├── layouts/                # PublicLayout, DashboardLayout (+ Sidebar, Topbar)
├── pages/                  # Home, About, Services, FindBlood, BecomeDonor, BloodRequests, Contact, NotFound
├── utils/                  # cn, ids, format, storage, validators, bloodCompatibility, inventory, csv
├── App.jsx                 # Route table
├── index.css               # Tailwind layers + design tokens/utilities
└── main.jsx                # BrowserRouter → ToastProvider → AppDataProvider → App
```

---

## Data and persistence

A single `AppDataProvider` owns the application state. On first load it hydrates from
`localStorage`; if a key is missing it writes the seed data. Every mutation is persisted
immediately, so the public pages and dashboard always agree.

| Key                | Contents                                                        |
| ------------------ | --------------------------------------------------------------- |
| `bdms:donors`      | Donor profiles (id, name, contact, blood type, city, availability, donation history) |
| `bdms:requests`    | Blood requests (id, patient, blood type, units, urgency, hospital, status, dates) |
| `bdms:appointments`| Donation visits (id, donor, center, date, time, status, notes)  |
| `bdms:inventory`   | Units available per blood type                                  |
| `bdms:messages`    | Contact form submissions                                        |

Seed data: 24 donors (`DNR-1001`–`DNR-1024`), 14 requests (`REQ-2001`–`REQ-2014`),
7 appointments (`APT-3001`–`APT-3007`), inventory across all eight blood types.

**Reset the demo data** — open DevTools → Console and run:

```js
Object.keys(localStorage)
  .filter((key) => key.startsWith('bdms:'))
  .forEach((key) => localStorage.removeItem(key));
location.reload();
```

Derived statistics (available donors, pending/critical/fulfilled requests, units available,
lives saved) are computed from the stored records, never hard-coded. Lives saved is calculated
as lifetime donations × 3, reflecting that one donation can support up to three patients.

---

## Design system

- **Primary:** `#B91C1C` (crimson) — actions, alerts, brand accents.
- **Secondary:** `#172554` (navy) — headings, dark surfaces, dashboard sidebar.
- **Surfaces:** white and `slate-50`, with `slate-200` borders and soft layered shadows.
- **Typography:** Plus Jakarta Sans for headings, Inter for body text.
- **Shape:** 12–28 px radii, pill badges, subtle borders; no harsh shadows.
- **Charts:** custom SVG donut and CSS bars keep the bundle small and match the palette.

Custom tokens live in `tailwind.config.js` (`primary`, `navy`, `shadow-soft`, `shadow-lift`,
`shadow-glow`, `animate-pulse-soft`), and shared classes in `src/index.css`
(`.container-x`, `.section`, `.card`, `.hero-glow`, `.bg-grid-dark`).

---

## Accessibility notes

- Every input is paired with a label; validation errors are announced inline and via toast.
- Modals trap attention with a labelled dialog, close on Escape and backdrop click.
- Icon-only buttons include `aria-label`s; toasts use a polite live region.
- Visible focus rings on all interactive elements; colour is never the only status cue
  (badges always include text).
- Tables scroll horizontally inside their card instead of overflowing the page.

---

## Notes for the viva

- There is intentionally **no backend**: the project demonstrates the complete UI/UX, state
  management and data flow required by the brief. Swapping `localStorage` for REST calls only
  requires changing the reducer's persistence layer in `AppDataContext.jsx`.
- Blood compatibility uses the standard donor → recipient matrix in
  `src/utils/bloodCompatibility.js`.
- All dates in seed data are generated relative to "today", so urgency labels ("Needed today",
  "in 2 days") remain realistic whenever the project is presented.
#   b l o o d - a p p  
 
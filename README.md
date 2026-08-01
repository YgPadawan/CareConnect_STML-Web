# CareConnect — STML Web

**CareConnect** is an accessible, responsive, offline-capable Progressive Web App for people living with **short-term memory loss (STML)** and the people who care for them.

It covers account creation, sign-in, password reset, a caregiver dashboard, and authenticated sections (My Day, Medications, Reminders, Mail, Care Team, Ask AI, Settings). Built for **SWEN 661** as a coursework prototype — **not a medical device**.

**Live demo:** [care-connect-stml-web.vercel.app](https://care-connect-stml-web.vercel.app)

---

## Table of contents

1. [Quick start](#quick-start)
2. [Prerequisites](#prerequisites)
3. [Setup instructions](#setup-instructions)
4. [Available scripts](#available-scripts)
5. [Tech stack](#tech-stack)
6. [Architecture overview](#architecture-overview) → [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
7. [Code structure](#code-structure) → [docs/CODE_STRUCTURE.md](docs/CODE_STRUCTURE.md)
8. [Client API (no backend)](#client-api-no-backend) → [docs/CLIENT_API.md](docs/CLIENT_API.md)
9. [Testing](#testing) → [docs/TESTING.md](docs/TESTING.md)
10. [Deployment](#deployment) → [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)
11. [Accessibility & PWA notes](#accessibility--pwa-notes)
12. [Security disclaimer](#security-disclaimer)

---

## Quick start

```bash
git clone https://github.com/sganesan0414/CareConnect_STML-Web.git
cd CareConnect_STML-Web
npm install
npm run dev
```

Open **http://localhost:5173** (Vite opens the browser automatically).

---

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| **Node.js** | 20+ recommended (18+ minimum) | Includes `npm` |
| **Git** | Any recent | Clone the repository |
| **Browser** | Chrome / Edge / Firefox / Safari | Chromium required for Playwright E2E |
| **Optional** | Playwright browsers | Installed via `npx playwright install` before E2E |

No backend, database, or API keys are required. All data lives in the browser (`localStorage`).

---

## Setup instructions

### 1. Clone the repository

```bash
git clone https://github.com/sganesan0414/CareConnect_STML-Web.git
cd CareConnect_STML-Web
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

- Default URL: `http://localhost:5173`
- To test on a phone on the same network:

```bash
npm run dev -- --host
```

Then open the **Network** URL Vite prints (for example `http://192.168.x.x:5173`).

### 4. (Optional) Enable the service worker in development

PWA registration is **off** in dev by default (cleaner console). Opt in when testing install/offline:

```bash
# Windows PowerShell
$env:VITE_ENABLE_PWA_DEV="true"; npm run dev

# macOS / Linux
VITE_ENABLE_PWA_DEV=true npm run dev
```

### 5. Production preview locally

```bash
npm run build
npm run preview
```

Use preview for Lighthouse audits and Playwright (Playwright starts preview itself).

### 6. Install Playwright browsers (first E2E run)

```bash
npx playwright install chromium
npm run test:e2e:chrome
```

---

## Available scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Vite dev server (opens browser on `/`) |
| `npm run build` | Type-check (`tsc -b`) then production build to `dist/` |
| `npm run preview` | Serve `dist/` locally |
| `npm test` | Vitest unit/component suite (single run) |
| `npm run test:watch` | Vitest watch mode |
| `npm run test:coverage` | Vitest + V8 coverage (`coverage/lcov-report/`) |
| `npm run test:e2e` | Playwright E2E |
| `npm run test:e2e:chrome` | Playwright E2E — Chromium only |
| `npm run test:all` | Coverage tests + Chromium E2E |
| `npm run lint` | oxlint |
| `npm run typecheck` | TypeScript project build check |
| `npm run check` | typecheck → lint → coverage → build |

---

## Tech stack

| Concern | Choice |
| --- | --- |
| Build | Vite 8 |
| UI | React 19 + TypeScript |
| Routing | React Router 7 (`createBrowserRouter`) |
| State | React Context (one provider per domain) |
| Persistence | `localStorage` (client-only) |
| PWA | `vite-plugin-pwa` (Workbox `generateSW`) |
| Unit tests | Vitest + Testing Library |
| E2E | Playwright (Chromium) |
| Lint | oxlint |

**There is no server and no network API.** Feature modules in `src/lib/` are the application “API.”

---

## Architecture overview

High-level flow:

```mermaid
flowchart TB
  Browser["Browser / PWA shell"]
  Vite["Vite + React"]
  Router["React Router"]
  Auth["AuthProvider + RequireAuth"]
  Features["Feature providers\n(Meds, MyDay, Mail, …)"]
  Lib["src/lib/* modules"]
  LS["localStorage"]
  SW["Service Worker\n(Workbox)"]

  Browser --> Vite
  Vite --> Router
  Router --> Auth
  Auth --> Features
  Features --> Lib
  Lib --> LS
  Browser -.-> SW
  SW -.-> Browser
```

Full diagrams (routing tree, auth sequence, provider nesting, PWA caching): **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## Code structure

```
CareConnect_STML-Web/
├── e2e/                    Playwright critical flows
├── public/                 Static assets, icons, _redirects (Netlify)
├── src/
│   ├── components/         Shell, nav, auth UI pieces
│   ├── context/            React providers
│   ├── hooks/              Media query, dismiss, title, online
│   ├── lib/                Domain logic + localStorage
│   ├── pages/              Route screens (+ settings sections)
│   ├── test/               Vitest setup + app tests
│   ├── index.css           Global styles / tokens
│   ├── main.tsx            App bootstrap
│   └── router.tsx          Route table
├── docs/                   Architecture, API, testing, deployment
├── package.json
├── vite.config.ts
├── playwright.config.ts
├── vercel.json             SPA rewrite for Vercel
└── README.md
```

Folder-by-folder explanation: **[docs/CODE_STRUCTURE.md](docs/CODE_STRUCTURE.md)**

---

## Client API (no backend)

This app exposes **no REST/GraphQL endpoints**. Documentation covers the **client module API** used by pages and providers:

- Auth: `createAccount`, `verifyCredentials`, `resetPassword`, session helpers
- Domain stores: meds, my-day, reminders, mail, care team, settings, assistant

See **[docs/CLIENT_API.md](docs/CLIENT_API.md)**

---

## Testing

```bash
npm test                     # unit / component
npm run test:coverage        # + HTML coverage report
npx playwright install chromium
npm run test:e2e:chrome      # E2E against production preview
npm run check                # full gate
```

Details, what each suite covers, and manual a11y checks: **[docs/TESTING.md](docs/TESTING.md)**

---

## Deployment

| Platform | Status / notes |
| --- | --- |
| **Vercel** | Primary — `vercel.json` SPA rewrites; live app linked above |
| **Netlify** | Supported via `public/_redirects` |
| **GitHub Pages** | Possible with base path + SPA 404 trick (see guide) |
| **Any static host** | Serve `dist/` and rewrite all routes to `index.html` |
| **Local / LAN** | `npm run build && npm run preview` or `--host` in dev |

Step-by-step for each: **[docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)**

---

## Accessibility & PWA notes

- Semantic HTML, visible focus, labeled forms, polite live announcements (`AnnouncerProvider`)
- Touch targets ≥ 44×44px (`--tap`)
- `prefers-reduced-motion` and `prefers-color-scheme` respected
- Installable PWA with offline shell precache; update flow uses `registerType: 'prompt'`
- Lighthouse Accessibility score **100** recorded on production preview (2026-07-26)

---

## Security disclaimer

**This is not real authentication.** Accounts and sessions live in `localStorage`. Anyone with access to the browser can read or edit them. `RequireAuth` is a **navigation guard**, not a security boundary.

Passwords and recovery codes are hashed with **PBKDF2-SHA256** (210k iterations, per-account salt) and compared in constant time to demonstrate good *shape* — do **not** store real clinical credentials here.

---

## License / coursework

SWEN 661 Team 8 CareConnect prototype. For educational use.

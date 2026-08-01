# Code structure — CareConnect STML Web

Guide to folders and important files in the repository.

---

## Top-level layout

```
CareConnect_STML-Web/
├── docs/                   Project documentation (this folder)
├── e2e/                    Playwright end-to-end tests
├── public/                 Copied as-is to dist/ (icons, robots, redirects)
├── src/                    Application source
├── index.html              Vite HTML entry
├── package.json            Scripts and dependencies
├── vite.config.ts          Vite + PWA plugin
├── vitest.config.ts        Unit test config
├── playwright.config.ts    E2E config (preview on :4173)
├── vercel.json             SPA rewrites for Vercel
├── tsconfig*.json          TypeScript project references
└── README.md               Setup and overview
```

---

## `src/` breakdown

### `src/main.tsx`

Application entry. Mounts:

- Global CSS (`index.css`)
- `AnnouncerProvider` → `AuthProvider` → `SupportProvider` → `RouterProvider`

### `src/router.tsx`

Single source of truth for routes. Exports:

- `routes` — `RouteObject[]` (also used by tests)
- `router` — `createBrowserRouter(routes)`

Contains lazy imports for heavier authenticated pages and nested settings/mail routes.

### `src/index.css`

Design tokens, layout, light/dark via `prefers-color-scheme`, focus styles, tap target sizing (`--tap`), reduced motion.

### `src/components/`

Reusable UI and shell pieces, including:

| Area | Examples |
| --- | --- |
| App chrome | `AppLayout`, `PrimaryNav`, `AccountMenu` |
| Auth gating | `RequireAuth`, `AuthShell` |
| PWA | `PwaStatus` (SW registration + banners) |
| Feature widgets | Cards, lists, and section-specific controls used by pages |

`PrimaryNav` switches between hamburger and horizontal nav from one link list (`appNavItems`).

### `src/context/`

React Context providers (domain state for the signed-in shell):

| Provider | Role |
| --- | --- |
| `AuthProvider` | Session user, sign-in / sign-out |
| `AnnouncerProvider` | Polite live region announcements |
| `SupportProvider` | Support UI state |
| `CareTeamProvider` | Care team members |
| `MyDayProvider` | Daily plan / tasks |
| `MedsProvider` | Medications + dose actions |
| `MailProvider` | Conversations / messages |
| `RemindersProvider` | Reminders |
| `SettingsProvider` | User preferences |
| `AssistantProvider` | Ask AI chat state (reads other contexts) |

### `src/lib/`

Pure(ish) TypeScript modules: persistence, validation, hashing, seed/demo data.

| Module | Responsibility |
| --- | --- |
| `auth.ts` | Accounts, PBKDF2 hashes, recovery codes, session |
| `storage.ts` | Shared localStorage helpers |
| `validation.ts` | Email / input helpers |
| `meds.ts` | Medication records |
| `myDay.ts` | Daily schedule items |
| `reminders.ts` | Reminder records |
| `mail.ts` | Mail threads |
| `careTeam.ts` | Care team members |
| `settings.ts` | Preference persistence |
| `dashboardData.ts` | Aggregations for dashboard widgets |
| `assistant.ts` | Client-side Q&A against local data |
| `*.test.ts` | Unit tests colocated with libs |

### `src/pages/`

Route-level screens:

| Page | Path |
| --- | --- |
| `SignInPage` | `/` |
| `CreateAccountPage` | `/create-account` |
| `ForgotPasswordPage` | `/forgot-password` |
| `DashboardPage` | `/dashboard` |
| `MyDayPage` | `/my-day` |
| `MedicationsPage` | `/meds` |
| `RemindersPage` | `/reminders` |
| `MailPage` (+ index / conversation views) | `/mail` |
| `CareTeamPage` | `/care-team` |
| `AskAiPage` | `/ai` |
| `SettingsPage` + `settings/*` sections | `/settings/...` |
| `ErrorPage` / `NotFoundPage` | errors / unknown |

Settings children include Account, Notifications, Privacy, Accessibility, Care Preferences, About.

### `src/hooks/`

| Hook | Use |
| --- | --- |
| `useMediaQuery` / `useIsWideLayout` | Responsive nav breakpoint |
| `useDismiss` | Escape + outside click for overlays |
| `useDocumentTitle` | Per-route `<title>` |
| `useOnlineStatus` | Online/offline for PWA banner |

### `src/test/`

| File | Role |
| --- | --- |
| `setup.ts` | Vitest setup, `matchMedia` stub, Testing Library |
| `renderApp.tsx` | Shared render helper with providers/router |
| `app.test.tsx` | Large integration-style UI suite |
| `coverage-gaps.test.tsx` | Extra coverage targets |
| `pwa-register-stub.ts` | Stub virtual PWA register module in tests |

---

## `public/`

| Asset | Purpose |
| --- | --- |
| `icons/` | PWA icons (192, 512, maskable) |
| `_redirects` | Netlify SPA fallback (`/* /index.html 200`) |
| `robots.txt`, favicons | SEO / branding basics |

---

## `e2e/`

| File | Purpose |
| --- | --- |
| `critical-flows.spec.ts` | Chrome critical journeys (signup, session, reset, nav, meds) |

Playwright builds the app and serves preview on `127.0.0.1:4173` automatically.

---

## Config files worth knowing

| File | Why it matters |
| --- | --- |
| `vite.config.ts` | React plugin, PWA manifest/workbox, `open: '/'` |
| `vercel.json` | Rewrite all paths → `index.html` |
| `playwright.config.ts` | `webServer` build+preview, Chromium project |
| `vitest.config.ts` | jsdom environment, coverage, setup file |

---

## Conventions

1. **Query by accessibility** in tests (`getByRole`, `getByLabelText`).
2. **Keep secrets out of the repo** — there are none; still don’t commit real PHI.
3. **Prefer extending `lib/` + provider** over stuffing logic into page components.
4. **Add routes in `router.tsx` only** so tests stay aligned with production routing.
5. **Lazy-load large authenticated sections** when adding new heavy pages.

---

## Related docs

- [ARCHITECTURE.md](ARCHITECTURE.md)  
- [CLIENT_API.md](CLIENT_API.md)  
- [TESTING.md](TESTING.md)  
- [DEPLOYMENT.md](DEPLOYMENT.md)  

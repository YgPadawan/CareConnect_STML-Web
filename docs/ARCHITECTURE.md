# Architecture overview — CareConnect STML Web

This document describes how the CareConnect web PWA is structured at runtime. There is **no backend server**; the browser is the runtime, and `localStorage` is the persistence layer.

---

## 1. System context

```mermaid
flowchart LR
  User["Caregiver / patient user"]
  Browser["Web browser or installed PWA"]
  App["CareConnect React SPA"]
  Storage["Browser localStorage"]
  Cache["Service Worker cache\n(Workbox)"]

  User --> Browser
  Browser --> App
  App --> Storage
  Browser --> Cache
  Cache --> Browser
```

| Layer | Responsibility |
| --- | --- |
| **UI (React pages/components)** | Render screens, collect input, announce status |
| **Providers (Context)** | Hold feature state in memory for the signed-in shell |
| **lib modules** | Business rules, hashing, CRUD against `localStorage` |
| **Service worker** | Precache shell; cache images/fonts; offline navigation fallback |

---

## 2. Application bootstrap

```mermaid
sequenceDiagram
  participant HTML as index.html
  participant Main as main.tsx
  participant Auth as AuthProvider
  participant Ann as AnnouncerProvider
  participant Sup as SupportProvider
  participant RR as RouterProvider

  HTML->>Main: mount #root
  Main->>Ann: wrap
  Ann->>Auth: wrap
  Auth->>Sup: wrap
  Sup->>RR: createBrowserRouter(routes)
  RR-->>HTML: render matching route
```

Root providers (always mounted):

1. `AnnouncerProvider` — polite ARIA live region  
2. `AuthProvider` — session user + `signIn` / `signOut`  
3. `SupportProvider` — support/help surface state  

Signed-in feature providers nest **inside** `RequireAuth` (see routing diagram).

---

## 3. Routing architecture

Routes are declared once in [`src/router.tsx`](../src/router.tsx) and reused by tests.

```mermaid
flowchart TB
  subgraph public [Signed-out]
    SignIn["/ SignInPage"]
    Create["/create-account"]
    Forgot["/forgot-password"]
  end

  subgraph guarded [RequireAuth + AppLayout]
    Dash["/dashboard"]
    MyDay["/my-day"]
    Meds["/meds lazy"]
    Rem["/reminders lazy"]
    Mail["/mail/* lazy"]
    Care["/care-team lazy"]
    AI["/ai lazy"]
    Settings["/settings/*"]
    NF["* NotFound inside shell"]
  end

  SignIn --> guarded
  Create --> SignIn
  Forgot --> SignIn
  guarded -->|no session| SignIn
```

### Route summary

| Path | Page | Auth |
| --- | --- | --- |
| `/` | Sign in | Public |
| `/create-account` | Create account (+ recovery code) | Public |
| `/forgot-password` | Reset password | Public |
| `/dashboard` | Caregiver dashboard | Required |
| `/my-day` | Daily schedule / tasks | Required |
| `/meds` | Medications | Required (lazy) |
| `/reminders` | Reminders | Required (lazy) |
| `/mail`, `/mail/:conversationId` | Care mail | Required (lazy) |
| `/care-team` | Care team | Required (lazy) |
| `/ai` | Ask AI assistant | Required (lazy) |
| `/settings/*` | Settings sections | Required |
| `*` (under shell) | In-app 404 | Required |

**SPA hosting note:** Real URLs (not hash routes) require the host to rewrite unknown paths to `index.html` (`vercel.json`, `public/_redirects`). After install, Workbox `navigateFallback: '/index.html'` also covers offline navigations.

---

## 4. Signed-in provider nesting

Feature state is shared across the authenticated shell so navigation does not wipe domain data.

```mermaid
flowchart TB
  RA[RequireAuth]
  AL[AppLayout]
  CT[CareTeamProvider]
  MD[MyDayProvider]
  ME[MedsProvider]
  MA[MailProvider]
  RE[RemindersProvider]
  SE[SettingsProvider]
  AS[AssistantProvider]
  OUT[Outlet / page]

  RA --> AL --> CT --> MD --> ME --> MA --> RE --> SE --> AS --> OUT
```

`AssistantProvider` is innermost because Ask AI reads meds, schedule, and care-team context to answer from live local data (rule-based client assistant — not a remote LLM API).

Heavy pages (`CareTeam`, `Medications`, `Reminders`, `Mail`, `Ask AI`) are **code-split** with `React.lazy` + `Suspense`.

---

## 5. Auth sequence

```mermaid
sequenceDiagram
  participant UI as CreateAccount / SignIn page
  participant AuthLib as lib/auth.ts
  participant LS as localStorage
  participant Prov as AuthProvider
  participant Guard as RequireAuth

  UI->>AuthLib: createAccount / verifyCredentials
  AuthLib->>AuthLib: PBKDF2-SHA256 derive + compare
  AuthLib->>LS: careconnect.accounts.v1 / session.v1
  AuthLib-->>UI: ok + user | recoveryCode
  UI->>Prov: signIn → writeSession
  Prov-->>Guard: session present
  Guard-->>UI: allow /dashboard
```

Password reset requires the **recovery code** issued at signup. A successful reset retires the old code and issues a new one.

---

## 6. Data flow (feature example: medications)

```mermaid
flowchart LR
  Page["MedicationsPage"]
  Ctx["MedsProvider"]
  Lib["lib/meds.ts"]
  Store["localStorage key"]

  Page -->|useMeds / actions| Ctx
  Ctx -->|load / save| Lib
  Lib -->|JSON read/write| Store
```

The same pattern applies to My Day, Reminders, Mail, Care Team, and Settings via their `lib/*` + `*Provider` pairs.

---

## 7. PWA / caching architecture

Configured in [`vite.config.ts`](../vite.config.ts) via `vite-plugin-pwa`:

| Concern | Behavior |
| --- | --- |
| Registration | `registerType: 'prompt'` — user chooses when to reload |
| Precache | JS/CSS/HTML/SVG/PNG/ICO/WOFF2 in the build |
| Navigation | `navigateFallback: '/index.html'` |
| Images | Runtime `CacheFirst` (`careconnect-images`) |
| Fonts | Runtime `CacheFirst` (`careconnect-fonts`) |
| Dev SW | Disabled unless `VITE_ENABLE_PWA_DEV=true` |

`PwaStatus` registers the service worker and shows install / update / offline banners when relevant.

---

## 8. Responsive shell

```mermaid
flowchart TB
  MQ["useMediaQuery / useIsWideLayout"]
  Nav["PrimaryNav"]
  Wide["≥768px: horizontal nav links"]
  Narrow["<768px: hamburger + disclosure panel"]

  MQ --> Nav
  Nav --> Wide
  Nav --> Narrow
```

One link definition list backs both presentations so assistive tech never sees duplicate navigation. Panel dismiss: Escape, outside click, route change (`useDismiss`).

---

## 9. Design principles

1. **Offline-first prototype** — no network dependency for core flows  
2. **Accessibility-first queries** — tests use roles/labels; UI uses semantic HTML  
3. **Thin pages, fat libs** — persistence and rules stay in `src/lib`  
4. **One provider per concern** — avoids a monolithic global store  
5. **Honest demo security** — hashing for pedagogy; storage is still local and inspectable  

---

## Related docs

- [CODE_STRUCTURE.md](CODE_STRUCTURE.md)  
- [CLIENT_API.md](CLIENT_API.md)  
- [TESTING.md](TESTING.md)  
- [DEPLOYMENT.md](DEPLOYMENT.md)  

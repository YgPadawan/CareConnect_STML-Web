# Client API documentation — CareConnect STML Web

## Scope

CareConnect STML Web **does not expose a network API** (no REST, GraphQL, or WebSocket backend).  

This document describes the **client-side TypeScript module API** in `src/lib/` that pages and providers call. Think of these functions as the application service layer.

All persistence uses **`window.localStorage`**. Keys are versioned (for example `careconnect.accounts.v1`).

---

## Auth — `src/lib/auth.ts`

### Storage keys

| Key | Contents |
| --- | --- |
| `careconnect.accounts.v1` | Array of `StoredAccount` |
| `careconnect.session.v1` | Current `SessionUser` JSON or absent |

### Types

```ts
interface StoredAccount {
  email: string          // lower-cased identity
  fullName: string
  caringFor?: string
  passwordSalt: string
  passwordHash: string
  recoverySalt: string
  recoveryHash: string
  createdAt: string      // ISO timestamp
}

interface SessionUser {
  email: string
  fullName: string
  caringFor?: string
}
```

### `createAccount(input)`

```ts
createAccount({
  fullName: string
  email: string
  password: string
  caringFor?: string
}): Promise<
  | { ok: true; recoveryCode: string }
  | { ok: false; reason: 'email-taken' }
>
```

- Hashes password + recovery code with **PBKDF2-SHA256** (210 000 iterations).
- Returns a one-time **recovery code** (`XXXX-XXXX-XXXX`) shown to the user at signup.

### `verifyCredentials(email, password)`

```ts
Promise<
  | { ok: true; user: SessionUser }
  | { ok: false; reason: 'invalid-credentials' }
>
```

- Constant-time hash compare.
- Does **not** reveal whether the email exists.

### `resetPassword(email, recoveryCode, newPassword)`

```ts
Promise<
  | { ok: true; recoveryCode: string }   // new code issued
  | { ok: false; reason: 'invalid-recovery' }
>
```

- Validates recovery code, sets new password hash, **retires** the old recovery code.

### Session helpers

| Function | Behavior |
| --- | --- |
| `readSession()` | `SessionUser \| null` |
| `writeSession(user)` | Persist session |
| `clearSession()` | Remove session |
| `accountExists(email)` | Boolean check |
| `normaliseEmail(email)` | Trim + lower-case |
| `normaliseRecoveryCode(code)` | Uppercase alphanumerics only |

### React façade — `AuthProvider`

| API | Description |
| --- | --- |
| `user` | Current `SessionUser \| null` |
| `signIn(email, password)` | Calls `verifyCredentials` + `writeSession` |
| `signOut()` | Clears session and navigates to `/` |

`RequireAuth` redirects unsigned users to `/` and preserves the intended destination in location state.

---

## Domain modules

Each module typically exposes load/save helpers and CRUD-style operations consumed by its matching `*Provider`. Data is scoped to the browser profile.

### Medications — `src/lib/meds.ts`

- Load/save medication list and dose status.
- Support “mark dose taken” flows used by `MedicationsPage` and E2E test 5.

### My Day — `src/lib/myDay.ts`

- Daily plan / schedule items for `/my-day` and dashboard widgets.

### Reminders — `src/lib/reminders.ts`

- Reminder records for `/reminders`.

### Mail — `src/lib/mail.ts`

- Conversations and messages for `/mail` and `/mail/:conversationId`.

### Care team — `src/lib/careTeam.ts`

- Care team member list for `/care-team`.

### Settings — `src/lib/settings.ts`

- Preference object for `/settings/*` sections (notifications, accessibility, privacy, care preferences, etc.).

### Dashboard aggregation — `src/lib/dashboardData.ts`

- Derived summary data for dashboard cards/stats from other local stores.

### Assistant — `src/lib/assistant.ts`

- Client-side “Ask AI” responses based on **local** meds / schedule / care-team context.
- **Not** an external LLM HTTP API.

### Validation — `src/lib/validation.ts`

- Helpers such as `isPlausibleEmail` used by auth forms.

### Storage — `src/lib/storage.ts`

- Shared safe JSON get/set wrappers used by domain modules.

---

## Announcer — `AnnouncerProvider`

| API | Description |
| --- | --- |
| `announce(message: string)` | Updates a polite `aria-live` region for status/validation |

Used after form errors and successful auth actions so screen readers hear feedback without focus traps.

---

## PWA virtual module

At runtime, `vite-plugin-pwa` injects a virtual register module used by `PwaStatus`. In Vitest this is stubbed (`src/test/pwa-register-stub.ts`).

There is no HTTP API for PWA updates — the service worker talks to the same origin’s static assets.

---

## Error / result conventions

Auth and several flows use discriminated unions:

```ts
{ ok: true, ... } | { ok: false, reason: '...' }
```

UI layers map `reason` codes to accessible error text (never “email not found” on sign-in).

---

## Future backend mapping (optional)

If this prototype were wired to a real API later, a natural mapping would be:

| Client today | Future HTTP |
| --- | --- |
| `createAccount` | `POST /api/accounts` |
| `verifyCredentials` | `POST /api/sessions` |
| `resetPassword` | `POST /api/password-resets` |
| `lib/meds` CRUD | `GET/PATCH /api/meds` |
| session in localStorage | HttpOnly cookie / token |

Until then, treat `src/lib/*` as the contract surface for features and tests.

---

## Related docs

- [ARCHITECTURE.md](ARCHITECTURE.md)  
- [CODE_STRUCTURE.md](CODE_STRUCTURE.md)  
- [TESTING.md](TESTING.md)  

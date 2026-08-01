# Testing instructions — CareConnect STML Web

## Overview

| Layer | Tool | Location |
| --- | --- | --- |
| Unit / component / integration | Vitest + Testing Library | `src/test/`, `src/lib/*.test.ts` |
| End-to-end | Playwright (Chromium) | `e2e/critical-flows.spec.ts` |
| Full gate | npm script | `npm run check` |

Tests prefer **accessibility-tree queries** (`getByRole`, `getByLabelText`, `toHaveAccessibleDescription`) so regressions that break screen readers fail the build.

---

## Prerequisites

```bash
npm install
```

For E2E (first time on a machine):

```bash
npx playwright install chromium
```

---

## Unit & component tests (Vitest)

### Run once

```bash
npm test
```

### Watch mode

```bash
npm run test:watch
```

### Coverage

```bash
npm run test:coverage
```

Open the HTML report:

```text
coverage/lcov-report/index.html
```

### What the suite covers

Primary files:

- `src/test/app.test.tsx` — account journey, validation, reset, auth guard, dashboard, responsive nav (desktop/mobile via `matchMedia` stub)
- `src/test/coverage-gaps.test.tsx` — additional coverage targets
- `src/lib/utilities.test.ts`, `src/lib/dashboardData.test.ts` — lib unit tests

Setup (`src/test/setup.ts`):

- Testing Library matchers
- Stubbed `matchMedia` for responsive nav tests
- PWA register stub

Render helper: `src/test/renderApp.tsx` mounts the real router + providers.

### Example focus

```bash
npx vitest run src/lib/utilities.test.ts
npx vitest run src/test/app.test.tsx -t "sign in"
```

---

## End-to-end tests (Playwright)

Config: `playwright.config.ts`

- Starts `npm run build && vite preview` on `http://127.0.0.1:4173`
- Project: **chromium** (Desktop Chrome device profile)
- Traces on first retry; screenshots on failure
- HTML report → `playwright-report/`

### Run Chromium E2E

```bash
npm run test:e2e:chrome
```

Or:

```bash
npm run test:e2e
```

### Critical flows covered (`e2e/critical-flows.spec.ts`)

1. **Create account → recovery code → sign in → dashboard**  
2. **Auth guard** redirects signed-out users; session survives reload; sign out works  
3. **Forgot password** with recovery code unlocks a new password  
4. **Dashboard navigation** to My Day, Medications, Settings  
5. **Mark medication dose taken** and confirm UI updates  

### View Playwright report

```bash
npx playwright show-report
```

### Run against an already-running preview

If preview is already up on 4173 and you are not in CI, Playwright reuses it (`reuseExistingServer: !process.env.CI`).

---

## Combined gates

```bash
# Coverage + E2E
npm run test:all

# Typecheck + lint + coverage + production build
npm run check
```

Recommended before opening a PR or deploying.

---

## Manual verification checklist

jsdom cannot validate real layout, contrast painting, or screen readers. Manually verify:

| Check | How |
| --- | --- |
| Keyboard-only | Tab / Shift+Tab through auth + shell; Escape closes menus |
| Focus visible | 3px outline on interactive controls |
| Screen reader | NVDA (Windows) or VoiceOver (macOS) on sign-in + dashboard |
| Responsive | DevTools 375 / 768 / 1440 widths; hamburger vs row nav |
| PWA | `npm run build && npm run preview`, then Lighthouse + install prompt |
| Offline | DevTools → Application → Service Workers / Network offline |

Enable SW in dev when needed:

```bash
VITE_ENABLE_PWA_DEV=true npm run dev
```

---

## Debugging tips

| Problem | Fix |
| --- | --- |
| E2E timeout on webServer | Ensure port 4173 is free; increase patience on slow machines (config timeout 180s) |
| Flaky unique emails | E2E already uses `prefix.${Date.now()}@example.com` |
| Stale localStorage in Vitest | Prefer isolated renders; clear keys in `beforeEach` when testing auth |
| PWA module errors in Vitest | Confirm `pwa-register-stub` is wired in Vitest config/aliases |

---

## CI suggestion (optional)

```yaml
- run: npm ci
- run: npm run check
- run: npx playwright install --with-deps chromium
- run: npm run test:e2e:chrome
```

---

## Related docs

- [ARCHITECTURE.md](ARCHITECTURE.md)  
- [DEPLOYMENT.md](DEPLOYMENT.md)  
- [CLIENT_API.md](CLIENT_API.md)  

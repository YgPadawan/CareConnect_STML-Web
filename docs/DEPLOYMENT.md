# Deployment guide — CareConnect STML Web

CareConnect is a **static SPA + PWA**. Deploy the `dist/` folder produced by `npm run build` to any static host that can:

1. Serve static files over HTTPS (required for service workers / installability in production)
2. **Rewrite all unknown paths to `index.html`** (client-side React Router)

There is no Node server, database, or environment API key to configure for the default demo.

---

## Build artifact

```bash
npm ci          # or npm install
npm run build   # runs tsc -b && vite build
```

Output: **`dist/`** (HTML, hashed JS/CSS chunks, PWA service worker + manifest, icons).

Verify locally:

```bash
npm run preview
```

---

## Platform matrix

| Platform | SPA rewrite | Notes |
| --- | --- | --- |
| [Vercel](#1-vercel-recommended) | `vercel.json` | Current production host |
| [Netlify](#2-netlify) | `public/_redirects` | Drop-in |
| [GitHub Pages](#3-github-pages) | `404.html` trick or Actions | Needs `base` if project site |
| [Cloudflare Pages](#4-cloudflare-pages) | `_redirects` or dashboard | Similar to Netlify |
| [Any static / nginx / IIS](#5-generic-static-host-nginx-apache-iis-s3) | Server config | See snippets |
| [Local / LAN demo](#6-local-and-lan-demo) | N/A | Dev `--host` or preview |

---

## 1. Vercel (recommended)

Repo already includes:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

### Deploy via dashboard

1. Import `sganesan0414/CareConnect_STML-Web` in Vercel  
2. Framework preset: **Vite**  
3. Build command: `npm run build`  
4. Output directory: `dist`  
5. Deploy  

Current live app: [care-connect-stml-web.vercel.app](https://care-connect-stml-web.vercel.app)

### Deploy via CLI

```bash
npm i -g vercel
vercel login
vercel            # preview
vercel --prod     # production
```

---

## 2. Netlify

`public/_redirects` is copied into `dist/`:

```text
/*    /index.html   200
```

### Dashboard

1. New site from Git → select this repo  
2. Build command: `npm run build`  
3. Publish directory: `dist`  
4. Deploy  

### CLI

```bash
npm i -g netlify-cli
netlify login
netlify init
netlify deploy --build
netlify deploy --prod --build
```

Optional `netlify.toml`:

```toml
[build]
  command = "npm run build"
  publish = "dist"
```

---

## 3. GitHub Pages

### Option A — User/org site or custom domain (root)

If the app is served from the domain root:

1. Add a GitHub Action to build and publish `dist/` to the `gh-pages` branch (or Pages from Actions artifact).  
2. Copy `dist/index.html` to `dist/404.html` so deep links fall back to the SPA (GitHub Pages serves `404.html` for missing paths).

Example workflow sketch:

```yaml
name: Deploy GitHub Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build
      - run: cp dist/index.html dist/404.html
      - uses: actions/upload-pages-artifact@v3
        with:
          path: dist
      - uses: actions/deploy-pages@v4
```

### Option B — Project pages (`https://user.github.io/repo/`)

Set Vite base before building:

```ts
// vite.config.ts
export default defineConfig({
  base: '/CareConnect_STML-Web/',
  // ...
})
```

Rebuild and publish. Keep SPA fallback (`404.html`) as above.

---

## 4. Cloudflare Pages

1. Connect the GitHub repo in Cloudflare Pages  
2. Build command: `npm run build`  
3. Output directory: `dist`  
4. Add a redirect rule equivalent to Netlify, or place `_redirects` in `public/` (already present)

Dashboard “Single-page application” / rewrite to `/index.html` also works.

---

## 5. Generic static host (nginx, Apache, IIS, S3)

Upload contents of `dist/`.

### nginx

```nginx
server {
  listen 443 ssl;
  server_name careconnect.example.com;
  root /var/www/careconnect/dist;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }
}
```

### Apache (`.htaccess` in `dist/`)

```apache
RewriteEngine On
RewriteBase /
RewriteRule ^index\.html$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.html [L]
```

### IIS (web.config)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <rewrite>
      <rules>
        <rule name="SPA" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/index.html" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

### Amazon S3 + CloudFront

1. Upload `dist/` to an S3 bucket (static website hosting)  
2. CloudFront error pages: map 403/404 → `/index.html` with 200  
3. Use HTTPS via CloudFront  

---

## 6. Local and LAN demo

### Dev (hot reload)

```bash
npm run dev
npm run dev -- --host     # phone / other devices on LAN
```

### Production build on this machine

```bash
npm run build
npm run preview
npm run preview -- --host --port 4173
```

### Docker (optional pattern)

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

Use the nginx `try_files` snippet from above in `nginx.conf`.

---

## Post-deploy checklist

- [ ] `/` loads sign-in  
- [ ] Direct load of `/dashboard` while signed out redirects to `/`  
- [ ] Direct load of `/meds` (bookmarked) does not 404 at the **host** layer  
- [ ] Create account → recovery code → sign-in works  
- [ ] HTTPS lock icon present (SW / install)  
- [ ] Lighthouse: Application manifest + service worker registered  
- [ ] “Add to Home Screen” / install available on supported browsers  

---

## Environment variables

| Variable | When | Purpose |
| --- | --- | --- |
| `VITE_ENABLE_PWA_DEV=true` | Local dev only | Enable service worker under `npm run dev` |

No production secrets are required for the coursework build.

---

## Rollback

Redeploy the previous Git commit’s build artifact, or use the host’s instant rollback (Vercel/Netlify deployment history).

---

## Related docs

- [TESTING.md](TESTING.md) — run `npm run check` before deploy  
- [ARCHITECTURE.md](ARCHITECTURE.md) — why SPA rewrites are required  
- [README.md](../README.md) — quick start  

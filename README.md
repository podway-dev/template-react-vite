# React + Vite — Podway Template

A React SPA built with Vite and served via nginx, pre-configured to deploy on Podway.

## What's included

- React 18 + TypeScript
- Vite 5 for fast builds
- nginx for serving the static build
- `/health` endpoint via nginx
- Listens on port 8080 (Podway default)
- Client-side routing support via `try_files`

## Getting started

1. Deploy this template from the Podway dashboard
2. Podway will fork this repo to your GitHub account
3. Your first build triggers automatically

## Local development

```bash
npm install
npm run dev
```

## Environment variables

Vite exposes env vars prefixed with `VITE_` to the client. Set them in Podway's dashboard under **Configuration**:

```
VITE_API_URL=https://api.example.com
```

Access in code:

```ts
const apiUrl = import.meta.env.VITE_API_URL;
```

Note: env vars are baked in at build time — a new deployment is needed to apply changes.

## Health check

Podway uses `GET /health` to verify your app is running. Handled by nginx — no code changes needed.

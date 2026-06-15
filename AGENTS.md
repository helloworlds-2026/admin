# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This repo is **only the admin frontend SPA** (`admin-web`) for Dujiao-Next — Vue 3 + TypeScript + Vite 7 + Tailwind v4. Standard commands live in `package.json` and `README.md`; use those as the source of truth. Dev server runs on port **5174** (`npm run dev`).

### Backend is a separate service (not in this repo)
Every admin screen calls a Go backend at `/api/v1/admin/*`. In dev, `vite.config.ts` proxies `/api` and `/uploads` to `http://localhost:8080`. That backend (and its database) lives in a different repository and is NOT present here, so out of the box the SPA loads but all data calls fail with a network error.

To exercise the app end to end without the real backend, run a lightweight mock on `:8080` that returns `{ "status_code": 0, "data": ... }` envelopes. The minimum endpoints needed to log in and render the dashboard are: `POST /admin/login` (return `{requires_totp:false, token, user}`), `GET /admin/authz/me` (return `{is_super:true, roles, policies}`), `GET /public/config`, and `GET /admin/dashboard/{overview,trends,rankings,inventory-alerts}`. The API response envelope is enforced in `src/api/client.ts` (`status_code` must be `0`/absent; payload is read from `data.data`).

### Build / type-check caveat (pre-existing)
`npm run build` runs `vue-tsc -b && vite build`. As of this setup, `vue-tsc` fails with a **pre-existing** type error in `src/views/admin/Settings.vue` (`AdminPaymentChannel` is used but not imported from `@/api/types`). This is a code bug, unrelated to environment setup. The Vite bundling step itself (`npx vite build`) succeeds, and `npm run dev` does NOT run `vue-tsc`, so the dev server is unaffected.

### Lint
There is no ESLint/Prettier config and no lint script; `vue-tsc` type-checking is the closest thing to a lint gate.

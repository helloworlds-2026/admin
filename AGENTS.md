# AGENTS.md

## Cursor Cloud specific instructions

This repo (`admin`) is the Vue 3 + Vite + TypeScript management console for the
Dujiao-Next ecosystem. It is a pure frontend; it talks to the Go backend in the
sibling `dujiao-next` repo.

Dependencies are refreshed automatically by the startup update script (pnpm); do
not reinstall them here. Standard commands are in `README.md` / `package.json`.

### Running
`pnpm dev` serves on `http://localhost:5174` (`strictPort: true`). The dev server
proxies `/api` and `/uploads` to the backend at `http://localhost:8080`, so the
`dujiao-next` backend (and its Redis) must be running for login and data to work.
Log in with the default admin `admin` / `admin123`.

### Build / typecheck
`pnpm build` runs `vue-tsc -b` (typecheck) then `vite build`. There are no lint
or test scripts defined for this app.

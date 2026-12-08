# dep-fe — DriveLegal Data Entry Portal (React + Vite + Tailwind)

For named government officials (contributor / approver / central_admin). Backend: **dep-be**.

| | |
|---|---|
| Dev | `npm install && GOV_PORTAL_API=http://127.0.0.1:8004 npm run dev` (port 5174) |
| Build (auto-deploy entry) | `./build.sh` → `dist/` (demo accounts hidden; for the demo list use `VITE_SHOW_DEMO_ACCOUNTS=true ./build.sh`) |
| CI | `.github/workflows/build.yml` |

## Serving
Serve `dist/` as a single-page app (unknown paths -> `index.html`) and forward `/api/*` (and `/auth/*` for dl-fe) to the backend on port 8004. The browser only talks to its own origin, so no API-URL setting is needed.

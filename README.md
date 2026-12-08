# dep-fe — DriveLegal Data Entry Portal (React + Vite + Tailwind)

For named government officials (contributor / approver / central_admin). Backend: **dep-be**.

| | |
|---|---|
| Dev | `npm install && GOV_PORTAL_API=http://127.0.0.1:8004 npm run dev` (port 5174) |
| Build (auto-deploy entry) | `./build.sh` → `dist/` (demo accounts hidden; for the demo list use `VITE_SHOW_DEMO_ACCOUNTS=true ./build.sh`) |
| Docker | `docker build -t dep-fe . && docker run -p 80:80 -e BACKEND_URL=http://<backend-host>:8004 dep-fe` |
| Plain nginx | serve `dist/`, use `deploy/nginx.conf.template` |
| CI | `.github/workflows/build.yml` |

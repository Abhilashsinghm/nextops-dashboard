# NextOps Industrial Dashboard — Containerized Frontend & CI/CD

[![DevSecOps CI](https://github.com/Abhilashsinghm/nextops-dashboard/actions/workflows/devsecops-ci.yml/badge.svg)](https://github.com/Abhilashsinghm/nextops-dashboard/actions/workflows/devsecops-ci.yml)

TypeScript + React + Vite operations dashboard packaged with a **multi-stage, non-root Nginx Docker image** and automated **GitHub Actions DevSecOps CI/CD** pipelines for Microsoft Azure.

---

## Key DevOps & Security Practices

- **Non-Root Container Runtime:** Multi-stage build (`node:20-alpine` -> `nginxinc/nginx-unprivileged:1.27-alpine`) listening on unprivileged port `8080` with security headers enabled.
- **Reproducible Builds:** Uses `npm ci` with locked dependencies and Node.js 20 LTS.
- **Secret Hygiene:** Environment configuration managed via `.env.example` (`.env` excluded via `.gitignore`) and scanned via Gitleaks in CI.
- **Automated CI/CD:** ESLint, TypeScript/Vite production build verification, and Azure deployment workflows.

---

## Local Development

```bash
cp .env.example .env
npm ci
npm run lint
npm run dev
```

## Container Build & Run

```bash
docker build -t nextops-dashboard:latest .
docker run -d -p 8080:8080 --name nextops-dashboard nextops-dashboard:latest
```

---

## Author

**Abhilash Singh** — Senior Azure Cloud & DevSecOps Engineer

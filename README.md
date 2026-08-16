<p align="center">
  <img src="./.github/readme-assets/signal.gif" alt="Animated signal / product visual for QRCRAFT" width="100%" />
</p>

<h1 align="center">QRCRAFT</h1>

<p align="center"><strong>AI-powered QR Code Studio — a Next.js (App Router) TypeScript frontend that provides a studio UI for generating, customizing, scanning and tracking QR codes.</strong></p>

<p align="center"><code>REPO//SIGNAL</code> · <code>SIGNAL / PRODUCT</code> · <code>LOOPING README EXPERIENCE</code></p>

## Live signal

| Lens | Readout |
| --- | --- |
| Portfolio lane | **SIGNAL / PRODUCT** |
| Code surface | **107** tracked files observed |
| Primary materials | **React TSX, TypeScript, Markdown, JSON** |
| Verification | **0** test-related files observed |

> A moving scan of the project surface. The animated frame above is a lightweight visual signature; the sections below remain the source of truth for implementation details.

## Motion map

`SIGNAL` → `SHAPE` → `RELEASE`

Use the animated banner as the first signal, then move into the implementation dossier. The recommended next step is to verify the documented setup command against the repository scripts before extending the project.

<details open>
<summary><strong>Open the full project dossier</strong></summary>

## Overview
QRCRAFT is a modern Next.js + TypeScript application focused on client-side QR workflows. The repository contains a full frontend studio (React 19, Next.js 16 App Router) with UI components, an AI chat component, QR rendering and scanning UI, Prisma client initialization, deployment glue (server.js / start-server.js), and a Render service manifest.

## What it does
- Provides a client-side studio UI that combines a dynamic form, design/customization panel, live QR canvas and a scanner (main UI entry: src/app/page.tsx).
- Includes an AI chat assistant component with conversation memory used in the studio (src/components/ai/AIChat.tsx).
- Initializes Prisma client for database access (src/lib/db.ts).
- Adds basic security headers via middleware (src/middleware.ts) and next.config.ts.
- Contains helper scripts and server wrappers to support standalone/Render deployments (server.js, start-server.js, scripts/post-build.js, render.yaml).

## Key capabilities
- Studio UI with live QR rendering and scanner components (evidence in src/app/page.tsx and UI components).
- AI chat UI component to assist QR creation (src/components/ai/AIChat.tsx).
- Prisma client initialization for server-side DB access (src/lib/db.ts) and package.json scripts for Prisma commands.
- Static/post-build preparation and custom server startup scripts for non-Vercel deployments.
- Tailwind, shadcn/ui and Radix-based UI primitives and configuration (components.json, src/components/ui/*).

## Technology
Observed stack and libraries (from package.json and code):
- Next.js 16 (App Router) and React 19 with TypeScript
- Tailwind CSS (v4), shadcn/ui + Radix UI
- Prisma (client) — package.json contains prisma and @prisma/client
- QR libraries: qrcode, qrcode-generator, jsqr
- AI SDKs referenced in deps: z-ai-web-dev-sdk (and README references Groq/OpenRouter)
- State, forms and utilities: zustand, react-hook-form, @tanstack/react-query, zod, lucide-react, sonner

## Repository structure
Notable top-level files and folders (evidence):
- src/ — application source (app router pages, components, lib, hooks)
  - src/app/page.tsx (main studio UI)
  - src/components/ai/AIChat.tsx (AI chat component)
  - src/lib/db.ts (Prisma client init)
  - src/middleware.ts (security headers)
  - src/app/api/route.ts (health API route)
- prisma/ — present, but Prisma schema/migrations were not included in the supplied dossier
- public/ — static assets
- server.js, start-server.js — custom server wrappers
- scripts/post-build.js — post-build static copy script
- next.config.ts, tailwind.config.ts, components.json
- render.yaml — Render service manifest
- .env.example — present at repo root (contents not shown in supplied dossier)
- package.json — dependency and script definitions

## Getting started
The repository includes npm scripts in package.json. Basic commands observed:
- npm run dev — start Next.js dev server (next dev -p 3000)
- npm run build — runs prisma generate && next build
- npm start — runs node server.js
- npm run lint — runs ESLint
- Prisma helpers: db:generate, db:push, db:migrate, db:reset (as defined in package.json)

Important notes before running:
- The repository references Prisma usage but the Prisma schema and migrations were not present in the supplied dossier. Running Prisma commands may fail without schema/prisma files.
- Several frontend features call backend API routes (for example the AI chat calls /api/ai/chat); corresponding server-side route implementations were not present in the supplied dossier and will cause runtime errors if those requests are executed.

If you want to inspect and run locally, start by:
1. Inspect package.json, next.config.ts, src/middleware.ts, server.js, start-server.js, scripts/post-build.js and render.yaml to understand runtime and env expectations.
2. Install dependencies: npm install (package.json provides the dependency list and scripts).
3. Attempt npm run dev to start the dev server — be prepared to inspect runtime errors for missing API routes or missing Prisma schema.

## Configuration
- Environment variables referenced by render.yaml and code: DATABASE_URL, NEXT_PUBLIC_APP_URL, GROQ_API_KEY, OPENROUTER_API_KEY, NODE_ENV. A .env.example file exists at the repo root — inspect it to learn expected variables.
- Database: package.json scripts and render.yaml indicate Prisma and a default SQLite DATABASE_URL (file:./prisma/dev.db). The supplied dossier did not include a committed prisma/schema.prisma or dev.db.
- Deployment manifest: render.yaml is present and demonstrates a Render service configuration (build and start commands, env var placeholders, healthCheckPath).

## Development and quality notes
- Linting: npm run lint is available.
- Testing: no test files, test framework configs, or CI workflows were observed in the supplied dossier.
- Missing server-side implementations: frontend imports call backend API endpoints (for AI and analytics) that are not present in the supplied files; these will need to be implemented for full functionality.
- Prisma: prisma/ folder exists but schema and migration files were not included in the supplied evidence; add schema.prisma and migrations to enable prisma generate / db:push.
- Security headers: X-Frame-Options, X-Content-Type-Options and Referrer-Policy are applied via middleware and next.config.ts. Content-Security-Policy and Strict-Transport-Security headers were not observed in the supplied dossier and are recommended for production deployments.

## Safety and responsible use
- The project references AI integrations and third-party API keys (Groq, OpenRouter). Ensure API keys and secrets are not committed to source control. A .env.example is present — confirm that a .env is in .gitignore before adding secrets.
- The AI-related endpoints (not fully implemented in the supplied dossier) may require rate limiting and authentication in production to prevent abuse or unexpected costs.
- Review and harden Content-Security-Policy and HSTS headers before public deployment to reduce XSS and downgrade attack risks.

## Contributing
- Inspect the repository files that determine runtime and integrations: src/app/page.tsx, src/components/ai/AIChat.tsx, src/lib/db.ts, src/middleware.ts, next.config.ts, server.js, start-server.js, scripts/post-build.js and render.yaml.
- For local work:
  - Install deps: npm install
  - Use available scripts (npm run dev, npm run build, npm start, npm run lint).
  - If you implement or restore server-side routes, verify Prisma schema and add migrations/seeds as needed.
- Open issues and PRs that fix missing backend APIs, add Prisma schema/migrations, add tests, and add CI workflows.

## License
The repository's existing README text states "MIT". The supplied dossier did not include a LICENSE file; contributors should confirm and add an explicit LICENSE file if the MIT license is intended.

</details>

---

<p align="center"><sub>README motion system · visual layer by RepoSignal · implementation details remain project-specific</sub></p>

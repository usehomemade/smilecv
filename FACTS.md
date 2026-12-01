# SmileCV facts

- Tracker: unknown (no backlog folder, Linear reference or issue workflow in the repo).
- Release flow: main only. Work goes to `main` on `origin` (usehomemade/smilecv). The only workflow is self-hosted Renovate (`.github/workflows/renovate.yml`, config in `renovate.json`): every Monday one PR with all bumps, or on demand with `gh workflow run renovate.yml`; it needs the repo secrets `RENOVATE_TOKEN` and `HUGEICONS_TOKEN`. Deploys go through Coolify (deploy webhook via hooks.wust.co).
- Product: SmileCV (smilecv.com), an open-source CV builder: edit the page by hand or ask the AI, then download a PDF that matches the editor. License: to be decided, all rights reserved.
- Stack: TanStack Start (React 19, file routes, server functions), Vite 8, Tailwind CSS 4, shadcn/ui on Base UI, Hugeicons, dnd-kit, Better Auth (email and password, Google, guest accounts), Postgres with Drizzle, Vercel AI SDK with OpenAI, Paraglide JS 2 (20 locales), Playwright (headless Chromium) for PDF and PNG export, Biome via Ultracite, TypeScript strict.
- Hosting: one Docker image (`Dockerfile`) deployed with Coolify on the wust server; Postgres is a separate Coolify resource. Migrations (`scripts/migrate.mjs`) run on every start, before the server.
- Where data lives: Postgres (Coolify). Files (chat attachments, profile pictures, CV photos): a private Cloudflare R2 bucket, served through the app's own routes. Logs: evlog events shipped to OpenObserve. Analytics: Umami, off unless configured.
- Email: useSend (self-hosted at usesend.wust.co); the key is restricted to `emails.smilecv.com`.
- Local dev port: 3033. Local Postgres: Docker `postgres:17-alpine` on port 54329.

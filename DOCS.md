# SmileCV docs

- `README.md`: features, tech stack, how the pagination engine, print route and AI tools work, local development, environment variables, scripts, deployment, project structure, translations.
- `.env.example`: the environment variables a local run needs.
- `src/lib/cv/engine.ts` and `src/components/cv/paged.tsx`: the pagination engine. `src/routes/api/chat.ts`, `src/lib/ai/cv-tools.ts`, `src/lib/ai/prompt.ts`: the AI chat and its tools.

## How to verify

- `pnpm check` (or `pnpm lint`): Ultracite check, which also runs the translation lint rules. `pnpm fix` fixes what it can.
- `pnpm build`: production build into `.output/`.
- `pnpm exec ultracite doctor`: diagnose the lint setup.
- Schema change: edit `src/db/schema.ts`, then `pnpm db:generate`; `pnpm db:migrate` applies.

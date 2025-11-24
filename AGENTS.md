# Repository Guidelines

## Project Structure & Module Organization
The Next.js 13 app router lives in `app/`, with `layout.tsx` and `globals.css` defining shared chrome plus routes like `faq/` and `tos/`. Reusable views are under `components/`: `sections/` holds hero, services, and portfolio slices; `layout/` for navigation/footer; `ui/` mirrors shadcn primitives; `providers/` wraps client context. Custom hooks reside in `hooks/`, while `lib/` exposes Supabase helpers (`lib/supabase`) and typed utilities (`lib/types`). Static assets and fonts belong in `public/`, and Tailwind tokens live in `tailwind.config.ts`.

## Build, Test, and Development Commands
- `npm run dev` – Hot-reload Next dev server with Turbopack.
- `npm run build` – Production bundle; run before deploying to EdgeOne.
- `npm run start` – Serve the `next build` output locally for QA.
- `npm run lint` – Execute `next lint` with the Core Web Vitals ruleset.
- `npm run typecheck` – Strict `tsc --noEmit` guardrail.

## Coding Style & Naming Conventions
Use TypeScript everywhere with strict mode enabled. Favor PascalCase for components/providers (`Hero`, `Footer`), camelCase for hooks/utilities (`use3DTilt`, `supabaseClient`). Keep imports flat through the `@/*` alias defined in `tsconfig.json`. Styling flows through Tailwind utility classes declared inline plus shared tokens in `app/globals.css`; add variants via `tailwind.config.ts`. Run `npm run lint -- --fix` before commits to maintain formatting.

## Testing Guidelines
No repository tests yet—add Vitest or Jest files beside the unit (`Hero.test.tsx`). Test names should describe behavior (`renders CTA button`). Mock Supabase in `lib/__tests__/` to avoid network calls. Until CI is configured, always finish `npm run lint` and `npm run typecheck`. Capture manual QA notes for significant UX changes.

## Commit & Pull Request Guidelines
History currently lacks `.git`, so initialize and follow Conventional Commits (`feat: add contact form validation`). Each PR should: (1) describe intent and linked issue, (2) list affected routes or components, (3) attach screenshots/video for visual updates, (4) document Supabase schema or env changes, (5) note which commands you ran locally.

## Security & Configuration Tips
Create `.env.local` with `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`; `lib/supabase/client.ts` throws if they are absent. Never commit secrets or production keys. Supabase middleware touches cookies—verify new handlers stay on secure paths and add comments when changing cookie lifetimes. Document any new environment variables in this file and the deployment portal.

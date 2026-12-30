# Project Goodman

## Project Context

**Product**: AI-powered financial assistant for enterprise accounting departments

**Project Stage**: Evolving from demonstration project to production-ready tool

**Target Users**:

- **Primary**: Financial personnel in accounting departments (会计部门财务人员)
- **Secondary**: Recruiters, hiring managers evaluating the project

**Core Value**:

- Reduce time on repetitive financial calculations and compliance lookups
- AI-guided workflows instead of complex menu navigation
- Natural language interaction with financial data and regulations
- Transparency in AI reasoning, document sources, calculation steps

**Design Philosophy**:

- **Unified workspace**: Single entry point (工作台), AI routes to capabilities
- **Fewer choices, more guidance**: AI decides tools, user focuses on questions
- **Professional aesthetic**: Corporate style conveying security and reliability

---

## Tech Stack

| Category | Choice |
|----------|--------|
| Frontend | Next.js, React, Tailwind CSS (versions: `package.json`) |
| Backend | Supabase (PostgreSQL + PGroonga keyword search) |
| AI | OpenAI-compatible relay; model and limits in `src/lib/ai/config.ts`, all calls through `src/lib/ai/` |
| Storage | Supabase Storage (`document-files` bucket) |
| Cache/Sessions | Redis |
| Libraries | Zod, bcryptjs, mathjs, exceljs |

---

## Build, Test, and Development Commands

- `npm run dev`: run Next.js locally with Turbopack.
- `npm run build`: create a production build.
- `npm run start`: serve the production build.
- `npm run lint`: run ESLint (Next.js config).
- `npm run test`: run Vitest in watch mode.
- `npm run test -- --run`: single-pass test run (CI style).
- `npm run test:coverage`: generate coverage via Vitest.
- `npm run analyze`: build with the bundle analyzer enabled.
- `npm run migrate-data` / `npm run migrate-data:dry-run`: migrate data via `scripts/migrate-to-supabase.ts`.

## Coding Style & Naming Conventions

- TypeScript + React (Next.js) with strict compiler settings.
- Follow existing formatting: 2-space indentation and consistent quote usage within each file.
- Components use PascalCase, hooks use `useX`, and shared logic lives in `src/lib`.
- Use the `@/` alias for `src/` imports.
- Linting uses `eslint` with `next/core-web-vitals` and `next/typescript` rules.
- Pre-commit runs `lint-staged` (`eslint --fix`, `npx tsc --noEmit`).

## Testing Guidelines

- Vitest powers unit tests under `tests/unit`.
- Name tests with `*.test.ts` and keep them close to the module behavior they cover.
- Run coverage locally when adding significant logic changes.

## Commit & Pull Request Guidelines

- Use conventional commits with scopes, e.g. `feat(v4.3): add Zod validation - Task P`, `fix(ci): add env placeholders`.
- Include task identifiers when relevant (e.g., `Task K`).
- PRs should include a short summary, tests run, linked issues/tasks, and screenshots for UI changes.

## Git Workflow

- Default: work directly on `development`; never create a new git worktree unless the user explicitly requests it.
- For an explicitly requested worktree, use the agreed branch and location.

## Project tools

- Load `.claude/rules/code-conventions.md` for project conventions. Follow project-specific rules where they refine global defaults.
- Use the existing project roles, commands and skills in `.claude/` when relevant. After an authorized migration, follow `.claude/commands/types.md`. The handwritten database export file must stay intact.
- Current release planning lives in `docs/features/release-pipeline/TRACK.md`. Use the active workflows below for today's deployments.

## Deployment

Pushing to `main` triggers production. Check `.github/workflows/deploy.yml` and `.github/workflows/deploy-staging.yml`. For manual deployment, follow `.claude/commands/deploy.md`, show the command and wait for explicit approval.

**Production**: Docker on VPS (port 3000)

- `goodman` container (Next.js app)
- `goodman-redis` container (Redis)
- nginx reverse proxy + SSL
- `docker-compose.yml` in `$GOODMAN_PROD_DIR/`

**Staging**: Docker on same VPS (port 3001)

- Auto-deploys when pushing to `development` branch
- Runs smoke tests (health, auth, sessions, reports)
- Directory: `$GOODMAN_STAGING_DIR/`

**Paths**: `$DEPLOY_HOME`, `$GOODMAN_PROD_DIR`, `$GOODMAN_STAGING_DIR` in docs and workflows are the VPS paths, kept out of the public repo. Values: `$GOODMAN_DATA_DIR/deploy.env` locally, the same-named GitHub Secrets in workflows.

**Development**: `npm run dev` (local Node.js with hot reload)

---

## Configuration & Security Tips

- Use `.env`/`.env.local`; start from `.env.example` and keep secrets out of git.
- CI builds rely on placeholder env values; document any new required vars.
- Database setup and migrations live in `supabase/`.

## Key Directories

Keep shared hooks in `src/hooks/`, state in `src/store/`, shared types in `src/types/`, assets in `public/`, project tooling in `scripts/` and project data artifacts in `data/`.

```
src/app/                    # Next.js App Router
  ├── (landing)/            # Public landing page
  ├── (workspace)/          # Workspace (chat, documents, help)
  └── api/                  # API routes (chat, admin, documents, quick-actions)

src/lib/                    # Core business logic
  ├── ai/                   # The only door to the AI SDK; prompts/ holds the .md prompt templates
  ├── citations/            # Evidence ids → article references in answers
  ├── database/             # Supabase, Redis clients
  ├── documents/            # Document processing (chunker, parser, storage)
  ├── extraction/           # Statement extraction, regulation splitter
  ├── financial/            # Financial domain (preset-functions, metrics)
  ├── search/               # Keyword search (PGroonga) over regulations and the knowledge library
  ├── security/             # Auth, session, rate-limiter
  ├── tools/                # Agent tool definitions
  └── workflows/            # LangGraph workflows

src/components/             # React components
  ├── chat/                 # Chat UI
  ├── layout/               # Navbar, Sidebar
  └── documents/            # Document UI

supabase/migrations/        # Database migrations
docs/                       # Development documentation
tests/                      # Test scripts
```

---

## Living Documentation

| Document | Contents |
|----------|----------|
| [docs/PRODUCT_ROADMAP.md](docs/PRODUCT_ROADMAP.md) | Product roadmap, version planning |
| [docs/TECHNICAL_DEBT.md](docs/TECHNICAL_DEBT.md) | Technical debt, known limitations, gotchas |
| [docs/DEPLOYMENT_CHECKLIST.md](docs/DEPLOYMENT_CHECKLIST.md) | Deployment checklist |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | System architecture, deployment topology, data flows |
| [docs/SECURITY.md](docs/SECURITY.md) | Security boundaries, key management, disclosure process |
| [docs/INCIDENT_RUNBOOK.md](docs/INCIDENT_RUNBOOK.md) | Incident response, rollback procedures |
| [docs/OBSERVABILITY.md](docs/OBSERVABILITY.md) | Sentry (errors + performance) + UptimeRobot setup and usage |

# Next.js 16 Enterprise Fullstack Template

Production-ready Next.js 16 starter with Prisma, Auth.js v5, Server Actions, and a Feature-Sliced architecture. Pre-wired for AI coding agents — Kiro, Cursor, Claude Code, Gemini, and OpenCode all get the right context out of the box.

## Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack, React Compiler) |
| Runtime | React 19 |
| Database | PostgreSQL + Prisma 7 |
| Auth | Auth.js v5 (NextAuth) — GitHub + Google OAuth |
| Styling | Tailwind CSS v4 |
| Mutations | Server Actions |
| UI | Radix UI + Lucide React |

## Quick Start

```bash
# 1. Clone and install
git clone <this-repo> my-project
cd my-project
npm install

# 2. Set up environment
cp .env.example .env
# Fill in DATABASE_URL, AUTH_SECRET, GITHUB_ID, GITHUB_SECRET, GOOGLE_ID, GOOGLE_SECRET

# 3. Generate AUTH_SECRET
openssl rand -base64 32

# 4. Run database migrations
npx prisma migrate dev --name init

# 5. Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

Copy `.env.example` to `.env` and fill in the values.

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Random secret for Auth.js — generate with `openssl rand -base64 32` |
| `GITHUB_ID` | GitHub OAuth App client ID |
| `GITHUB_SECRET` | GitHub OAuth App client secret |
| `GOOGLE_ID` | Google OAuth client ID |
| `GOOGLE_SECRET` | Google OAuth client secret |
| `NEXT_PUBLIC_APP_URL` | Your app's public URL |

OAuth setup:
- GitHub → [github.com/settings/developers](https://github.com/settings/developers)
- Google → [console.cloud.google.com/apis/credentials](https://console.cloud.google.com/apis/credentials)

## Project Structure

```
src/
├── app/                    # Next.js App Router — pages and layouts only
├── auth/auth.ts            # Auth.js v5 config
├── features/               # Feature-Sliced modules
│   └── [feature]/
│       ├── actions.ts      # Server Actions (mutations)
│       ├── queries.ts      # DB reads for Server Components
│       ├── components/     # Feature-scoped UI
│       └── types.ts        # TypeScript types
├── components/ui/          # Shared UI primitives
└── lib/
    ├── prisma.ts           # Prisma singleton
    └── utils.ts            # cn() utility
```

## Adding a Feature

Every domain feature follows the same pattern:

```bash
src/features/your-feature/
├── actions.ts    # 'use server' — mutations, revalidateTag
├── queries.ts    # 'use cache' — reads, cacheTag, cacheLife
├── components/   # React components for this feature
└── types.ts      # TypeScript interfaces
```

See `CLAUDE.md` for full Next.js 16 API rules and code examples.

## AI Agent Setup

This template is pre-configured for multiple AI coding agents:

| Agent | Config location | How it loads |
|---|---|---|
| Kiro | `.kiro/` | Steering files auto-load; use `/agent-name` for agents |
| Cursor | `.cursor/rules/`, `.cursor/agents/` | Rules load by file type; use `@agent-name` |
| Claude Code | `CLAUDE.md`, `.agent/` | Reads `CLAUDE.md` at startup |
| Gemini | `GEMINI.md` | Reads `GEMINI.md` at startup |
| OpenCode | `.opencode/opencode.json` | Use `/command-name` for commands |
| Generic | `AGENTS.md` | Reads at startup |

### Kiro — key workflows

```
/planner          → plan a complex feature before writing code
/code-reviewer    → review code you just wrote
/security-reviewer → review auth, API endpoints, user input handling
/tdd-guide        → enforce write-tests-first
/build-error-resolver → fix TS/build errors only
#dev-mode         → focused development context
#review-mode      → thorough review context
```

Hooks that run automatically (toggle in Agent Hooks panel):
- `typecheck-on-edit` — type checks on every .ts/.tsx save
- `console-log-check` — flags console.log statements
- `tdd-reminder` — reminds you to write tests when creating new files
- `code-review-on-write` — reviews after file writes
- `quality-gate` — manual trigger: build + lint + test + security

## Database

```bash
# Create a migration after schema changes
npx prisma migrate dev --name describe-your-change

# Open Prisma Studio (visual DB browser)
npx prisma studio

# Reset database (dev only)
npx prisma migrate reset
```

## Scripts

```bash
npm run dev      # Start dev server (Turbopack)
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

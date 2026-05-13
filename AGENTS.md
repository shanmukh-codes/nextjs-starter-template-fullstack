<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Next.js 16 Enterprise Fullstack Template

## Project Purpose
Production-grade fullstack Next.js 16 app. Prisma ORM, Auth.js v5, Server Actions, Feature-Sliced architecture.

## Stack
- Framework: Next.js 16 (App Router, Turbopack, React Compiler)
- Runtime: React 19
- Database: PostgreSQL + Prisma 7 (via `@prisma/adapter-pg`)
- Auth: Auth.js v5 (NextAuth) — GitHub + Google OAuth, JWT sessions
- Styling: Tailwind CSS v4
- Mutations: Server Actions only (no API routes for mutations)
- UI: Radix UI + Lucide React

## Architecture: Feature-Sliced Design

```
src/
├── app/                    # Next.js App Router — pages, layouts only
├── auth/auth.ts            # NextAuth v5 config — DO NOT put auth logic elsewhere
├── features/[name]/
│   ├── actions.ts          # Server Actions (mutations + DB writes)
│   ├── queries.ts          # DB reads for Server Components
│   ├── components/         # Feature-scoped UI components
│   └── types.ts            # TypeScript interfaces for this feature
├── components/ui/          # Shared UI primitives
└── lib/
    ├── prisma.ts           # Prisma singleton — always import from here
    └── utils.ts            # cn() and shared utilities
```

## Critical Next.js 16 API Rules

### 1. Async Request APIs — always await
```ts
const cookieStore = await cookies()
const headersList = await headers()
const { id } = await params
const { q } = await searchParams
```

### 2. Explicit Caching — `use cache` directive required
```ts
export async function getUsers() {
  'use cache'
  cacheTag('users')
  cacheLife('hours')
  return prisma.user.findMany()
}
// NEVER call cookies() or headers() inside a 'use cache' scope
```

### 3. Server Actions + Revalidation — two args required
```ts
'use server'
export async function createUser(data: CreateUserInput) {
  const user = await prisma.user.create({ data })
  revalidateTag('users', 'max')
  return user
}
```

### 4. Auth — use auth() not getServerSession()
```ts
import { auth } from '@/auth/auth'
const session = await auth()
if (!session?.user) throw new Error('Unauthorized')
```

## Development Rules
- Prisma calls ONLY in `actions.ts` or `queries.ts` — never in components or pages
- Never prefix `DATABASE_URL` or `AUTH_SECRET` with `NEXT_PUBLIC_`
- Do NOT use `useMemo` or `useCallback` — React Compiler handles memoization
- All mutations go through Server Actions — no client-side fetch to API routes for writes


# Next.js 16 Enterprise Fullstack Template

## Project Purpose
Production-grade fullstack Next.js 16 app. Prisma 7 ORM, Auth.js v5, Server Actions for all mutations, Feature-Sliced architecture.

---

## Stack
| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack, React Compiler) |
| Runtime | React 19 |
| Database | PostgreSQL + Prisma 7 (driver: `@prisma/adapter-pg`) |
| Auth | Auth.js v5 (NextAuth) — GitHub + Google OAuth, JWT sessions |
| Styling | Tailwind CSS v4 |
| Mutations | Server Actions only — no API routes for writes |
| UI | Radix UI + Lucide React |

---

## Architecture: Feature-Sliced Design

```
src/
├── app/                        # Next.js App Router — pages and layouts ONLY
├── auth/
│   └── auth.ts                 # NextAuth v5 config — DO NOT put auth logic elsewhere
├── features/
│   └── [feature-name]/
│       ├── actions.ts          # Server Actions (mutations + DB writes)
│       ├── queries.ts          # DB reads for Server Components
│       ├── components/         # Feature-scoped UI components
│       └── types.ts            # TypeScript interfaces for this feature
├── components/
│   └── ui/                     # Shared UI primitives (Button, Modal, etc.)
└── lib/
    ├── prisma.ts               # Prisma singleton — always import from here
    └── utils.ts                # cn() and shared utilities
```

---

## Environment Variables
Copy `.env.example` to `.env`. Required vars:

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Random secret — `openssl rand -base64 32` |
| `GITHUB_ID` / `GITHUB_SECRET` | GitHub OAuth App credentials |
| `GOOGLE_ID` / `GOOGLE_SECRET` | Google OAuth credentials |
| `NEXT_PUBLIC_APP_URL` | Public app URL |

Never prefix `DATABASE_URL` or `AUTH_SECRET` with `NEXT_PUBLIC_`.

---

## Critical Next.js 16 API Rules

### 1. Async Request APIs — always await
`cookies()`, `headers()`, `params`, and `searchParams` are all async.
```ts
const cookieStore = await cookies()
const headersList = await headers()
const { id } = await params
const { q } = await searchParams
```

### 2. Explicit Caching — `use cache` directive required
Implicit fetch caching is removed. Must opt in explicitly.
```ts
export async function getProducts() {
  'use cache'
  cacheTag('products')
  cacheLife('hours')
  return prisma.product.findMany()
}
```
**Never call `cookies()` or `headers()` inside a `use cache` scope.**

### 3. Server Actions + Revalidation — two args required
```ts
'use server'
export async function createProduct(data: CreateProductInput) {
  const result = await prisma.product.create({ data })
  revalidateTag('products', 'max')
  return result
}
```

### 4. Auth — use `auth()` not `getServerSession()`
```ts
import { auth } from '@/auth/auth'
const session = await auth()
if (!session?.user) throw new Error('Unauthorized')
```

---

## Development Rules
1. **DB access**: Prisma calls ONLY in `actions.ts` (writes) or `queries.ts` (reads). Never in components or pages.
2. **Secrets**: Never expose `DATABASE_URL` or `AUTH_SECRET` to the client.
3. **Memoization**: React Compiler is active. Do NOT use `useMemo` or `useCallback` manually.
4. **Mutations**: All writes go through Server Actions — no client-side fetch to API routes for mutations.
5. **Caching**: Every query function in `queries.ts` must use `'use cache'` + `cacheTag()` + `cacheLife()`.

---

## Feature Implementation Pattern

```ts
// src/features/users/queries.ts
import prisma from '@/lib/prisma'
import { cacheTag, cacheLife } from 'next/cache'

export async function getUsers() {
  'use cache'
  cacheTag('users')
  cacheLife('hours')
  return prisma.user.findMany()
}
```

```ts
// src/features/users/actions.ts
'use server'
import prisma from '@/lib/prisma'
import { revalidateTag } from 'next/cache'

export async function createUser(data: CreateUserInput) {
  const user = await prisma.user.create({ data })
  revalidateTag('users', 'max')
  return user
}
```

```ts
// src/app/users/page.tsx — Server Component, just calls the query
import { getUsers } from '@/features/users/queries'
import { UserList } from '@/features/users/components/UserList'

export default async function UsersPage() {
  const users = await getUsers()
  return <UserList users={users} />
}
```

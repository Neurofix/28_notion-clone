# CLAUDE.md — Jotion (Notion Clone)

## Project Overview

A Notion-like document collaboration app ("Jotion") built with Next.js 14 App Router, Convex real-time database, Clerk authentication, and BlockNote rich text editor. Supports hierarchical documents, real-time sync, cover images, emoji icons, publishing, and soft-delete/restore.

**Live deployment:** https://28-jotion-clone.vercel.app/

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14.0.1 (App Router) |
| Language | TypeScript 5 (strict mode) |
| Database | Convex v1.5.1 (real-time BaaS) |
| Auth | Clerk v4.26.3 |
| File Storage | EdgeStore v0.1.4 |
| Editor | BlockNote v0.9.4 |
| State | Zustand v4.4.3 |
| UI | Radix UI + shadcn/ui |
| Styling | Tailwind CSS v3.3.0 |
| Icons | Lucide React |
| Package Manager | pnpm |

## Project Structure

```
/
├── app/                           # Next.js App Router pages
│   ├── (marketing)/               # Public landing page (no auth)
│   ├── (main)/                    # Authenticated app routes
│   │   └── (routes)/documents/    # Document list & editor pages
│   ├── (public)/                  # Public preview routes
│   │   └── (routes)/preview/[documentId]/
│   ├── api/edgestore/             # EdgeStore file upload API
│   ├── layout.tsx                 # Root layout with providers
│   ├── error.tsx                  # Error boundary
│   └── globals.css                # Tailwind + CSS variable themes
├── components/
│   ├── ui/                        # shadcn/ui base components
│   ├── providers/                 # ConvexProvider, ThemeProvider, ModalProvider
│   ├── modals/                    # Settings, CoverImage, Confirm modals
│   ├── Editor.tsx                 # BlockNote editor wrapper
│   ├── Toolbar.tsx                # Document toolbar (title, icon)
│   ├── Cover.tsx                  # Cover image display
│   └── search-command.tsx         # Global search (Cmd+K)
├── hooks/                         # Zustand stores & custom hooks
│   ├── use-search.tsx             # Search modal state
│   ├── use-settings.tsx           # Settings modal state
│   ├── use-cover-image.tsx        # Cover image modal state
│   ├── use-origin.tsx             # Origin URL hook
│   └── use-scroll-top.tsx         # Scroll position tracking
├── convex/                        # Convex backend
│   ├── schema.ts                  # Database schema (documents table)
│   ├── documents.ts               # All queries & mutations
│   ├── _generated/                # Auto-generated Convex types
│   └── auth.config.js             # Clerk integration config
├── lib/
│   ├── utils.ts                   # cn() utility (clsx + tailwind-merge)
│   └── edgestore.ts               # EdgeStore client setup
└── public/                        # Static assets (logos, images)
```

## Database Schema

Single `documents` table in Convex:

| Field | Type | Description |
|-------|------|-------------|
| title | string | Document title |
| userId | string | Owner (from Clerk) |
| isArchived | boolean | Soft-delete flag |
| parentDocument | optional Id | Parent doc reference (hierarchy) |
| content | optional string | BlockNote JSON content |
| coverImage | optional string | Cover image URL |
| icon | optional string | Emoji icon |
| isPublished | boolean | Public visibility flag |

**Indexes:** `by_user` (userId), `by_user_parent` (userId + parentDocument)

## Commands

```bash
# Install dependencies
pnpm i

# Development (run in separate terminals)
pnpm dev                 # Next.js dev server (http://localhost:3000)
npx convex dev           # Convex backend dev server

# Build & production
pnpm build               # Production build
pnpm start               # Start production server

# Linting
pnpm lint                # ESLint (next/core-web-vitals)
```

## Environment Variables

Required in `.env.local` (see `.env.example`):

```
CONVEX_DEPLOYMENT=''                    # Convex deployment ID
NEXT_PUBLIC_CONVEX_URL=''               # Public Convex endpoint
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=''    # Clerk public key
CLERK_SECRET_KEY=''                     # Clerk secret key
EDGE_STORE_ACCESS_KEY=''                # EdgeStore access key
EDGE_STORE_SECRET_KEY=''                # EdgeStore secret key
```

## Key Conventions

### File & Component Naming
- **Files:** kebab-case (`cover-image-modal.tsx`, `user-item.tsx`)
- **Components:** PascalCase (`CoverImageModal`, `UserItem`)
- **Hooks:** `use-[feature].tsx` with camelCase export (`useSearch`, `useCoverImage`)
- **Route groups:** Parenthesized folders `(marketing)`, `(main)`, `(public)`

### Code Patterns
- **Client components:** Most components use `'use client'` directive
- **Path aliases:** `@/*` maps to project root (e.g., `@/components/ui/button`)
- **Convex types:** Import from `@/convex/_generated/dataModel` — use `Doc<'documents'>`, `Id<'documents'>`
- **Convex API:** Import from `@/convex/_generated/api` — use `api.documents.create`, etc.
- **Auth checks:** Every Convex mutation validates `context.auth.getUserIdentity()` before proceeding
- **Toast notifications:** Use `sonner` (`toast.success()`, `toast.error()`, `toast.promise()`)
- **Theming:** CSS variables in HSL format, dark mode via `dark:` Tailwind prefix (class strategy)
- **UI utilities:** Always use `cn()` from `@/lib/utils` for conditional class merging

### Architecture Rules
- All data fetching goes through Convex hooks (`useQuery`, `useMutation`)
- Modals are mounted globally via `ModalProvider`, controlled via Zustand stores
- Documents use soft-delete (archive) with recursive archiving/restoring for children
- Public preview pages allow unauthenticated access to published documents only
- File uploads (cover images, editor images) go through EdgeStore

### Convex Backend
- All backend logic lives in `/convex/documents.ts`
- Queries and mutations are defined with `query()` and `mutation()` from `convex/server`
- Every operation scopes data by `userId` for multi-tenant isolation
- The `_generated/` directory is auto-generated — never edit manually

## Testing

No test framework is currently configured. No test files exist.

## Deployment

- Platform: **Vercel**
- Image optimization configured for `files.edgestore.dev` domain in `next.config.js`
- Convex backend deployed separately via `npx convex deploy`

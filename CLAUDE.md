# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

easyCMDB web: a React 19 + TypeScript SPA (Vite 6, Tailwind v4, shadcn/ui) for a configuration inventory of Applications, Landscapes, Landscape Environments, Resources, and Hosting Providers. The backend is the separate [easycmdb-api](https://github.com/karlamber/easycmdb-api) repo. The technical alias `argus` still appears in the API, Postgres schema, and Cognito claim prefixes. Deployed as static files to S3 + CloudFront.

## Commands

Node 24 (`.nvmrc`, `engines: >=24`).

```bash
npm ci
cp .env.example .env.local      # set VITE_AUTH_MODE=basic for local demo
npm run dev                     # http://localhost:5173, proxies /api -> VITE_DEV_API_PROXY_TARGET (default http://127.0.0.1:3000)

npm run lint                    # eslint, --max-warnings 0 (Prettier issues are warnings, so they fail lint)
npm run type-check              # tsc -p tsconfig.app.json --noEmit
npm run test:unit:ci            # vitest run (single pass)
npm run build                   # type-check + vite build -> dist/
```

Single test file / single test:

```bash
npx vitest run src/stores/__tests__/auth.test.ts
npx vitest run -t "part of the test name"
```

Mode-specific variants exist (`dev:<mode>`, `build:<mode>` for `local`, `poc`, `sb`, `dev`, `tst`, `prod`) and load `.env.<mode>`. `npm run deploy:poc` runs `scripts/deploy-poc.mjs` (S3 sync + CloudFront invalidation, configured via `.env.deploy.poc`).

The API must be running locally for the app to work (see easycmdb-api's Local development). Local basic-auth login is the admin user from the API's `.env.local` (`admin`/`admin` in its example).
## Architecture

**Request path.** `src/main.tsx` wires everything at startup: it hydrates the Zustand auth store from `sessionStorage`, then registers an Authorization-header getter and a 401 handler with `src/api/http.ts`. `http.ts` must not import the auth store (this injection exists to avoid a circular dependency). On 401: basic mode clears the session and goes to `/login`; Cognito mode tries a refresh token first.

**API layer.** All network calls go through `src/api/cmdb.ts`, which wraps the axios `api` client. List functions take `includeInactive` first (sent as `include_inactive=true`) and pass responses through `normalizeListResponse`, which accepts a bare array or `{items|data|results}`. "Delete" in the UI means deactivate. User-facing error text comes from `parseApiError` + `toast` (sonner).

**Server state.** TanStack Query hooks in `src/hooks/use*.ts` wrap `cmdb.ts` and export query-key factories (e.g. `applicationsQueryKey(includeInactive)`). Reuse those factories: `useSearchCatalog` (global search) shares the list pages' keys so it shares their cache and invalidation. After a mutation, invalidate the related keys. Zustand (`src/stores/auth.ts`) holds auth/session only; read it through the exported selectors (`selectIsLoggedIn`, `selectIsAdmin`, `selectCanManageApplications`, `selectAuthorizationHeader`).

**Auth.** `VITE_AUTH_MODE` = `basic` | `cognito` | `both` (default `both`) and must match the API's `AUTH_MODE`. Basic: credentials posted to the API, `GET /me` determines role, stored in `sessionStorage`. Cognito: PKCE hosted UI (`src/auth/cognito.ts`), `/auth/callback`, token refresh driven from `AppShell`. Roles are `admin` | `app_editor` | `viewer`, derived from `custom:roles` / `cognito:groups` matched against `VITE_ADMIN_ROLE_CLAIM_VALUE` and `VITE_APP_EDIT_ROLE_CLAIM_VALUE`. `VITE_COGNITO_LOGOUT_URI` must land on a public route such as `/login`; otherwise the guard silently re-authenticates through the IdP.

**Routing** (`src/router/index.tsx`). `createBrowserRouter` from `react-router` (v7; never `react-router-dom`). All pages are lazy-loaded. Guards: `HydrateAuth` → `RequireAuth` (redirects to `/login?redirect=…`, wraps in `AppShell`) → `AppEditGuard` (`/applications`) and `AdminGuard` (`/landscapes`, `/landscape-environments`, `/resources`, `/hosting-providers`). Failing a role guard redirects to `/all-applications`.

**Pages.** `pages/discover/*` are read-only lists and detail views (default exports). `pages/manage/*` are CRUD screens (named exports, adapted in the router's `lazy()` calls). `AllApplicationsPage` is the pattern other Discover lists follow. Relationships are computed client-side from resources: an application's landscapes are wherever it has a resource. The provider-account page groups environments by shared provider account name (`src/utils/provider-account.ts`). A resource has a scope: `application` (needs an application) or `environment` (account-owned, no application).

**Components.** `src/components/ui/` holds shadcn primitives only, with no domain logic (add new ones via `npx shadcn@latest add <component>`). Shared feature components: `DataTable` (TanStack Table), `EntitySheet` (create/edit sheet), `ConfirmDialog` (AlertDialog for deactivate; never `window.confirm`), `PageHeader`, `GlobalSearch`. Icons come from lucide-react. Merge classes with `cn()` from `@/lib/utils`. Design tokens (teal/slate) live in `src/index.css`.

## Conventions

- Use the `@/` alias for imports under `src/`. Prettier sorts imports into groups (react → third-party → `@/api|stores|router|hooks` → `@/pages|components|lib|utils|types|assets`), so run `npm run format` / `lint:fix` instead of ordering by hand.
- Prefer `type` over `interface`, string unions or const objects over `enum`, and no `any` (an ESLint error). Use `unknown` at boundaries. Give exported functions explicit return types.
- Domain types live in `src/types/cmdb.ts` and use the API's snake_case field names.
- Tests go in `__tests__/` next to the source and run on Vitest + happy-dom. `@testing-library/react` is not installed. Component tests render with `createRoot` + `act` inside `MemoryRouter` and a fresh `QueryClient`, and mock `@/api/cmdb` with `vi.mock` (see `src/pages/manage/__tests__/ResourcesPage.test.tsx`).
- When adding a new `VITE_*` env var, add it to `.env.example`.
- `.cursor/rules/clarify-first.mdc` asks for clarifying questions and a plan before non-trivial changes, and confirmation before scope expansion.

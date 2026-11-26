---
name: consolidate
description: "Find duplicate and similar code patterns for consolidation"
invocation: "/wasden-dev-team:consolidate"
---

# Consolidate — Duplicate Code Finder

Identify repeated patterns that could be extracted into shared utilities.

---

## Step 1 — API Fetch Patterns (Frontend)

Read all files in `frontend/src/` that make API calls. Look for:

- Repeated `fetch()` calls to the backend with similar error handling
- Multiple SWR hooks with the same fetcher pattern
- Similar loading/error/data state management across pages

Suggest: shared API client, custom hooks, or centralized fetcher.

---

## Step 2 — Router Patterns (Backend)

Read all files in `backend/app/routers/`. Look for:

- Repeated patterns for Supabase queries (similar select/insert/update logic)
- Duplicate error response formatting
- Similar mock data fallback patterns (`if settings.use_mock_data`)

Suggest: shared CRUD helpers, response utilities, or base router class.

---

## Step 3 — Type Definitions

Compare types/interfaces across:
- `backend/app/models/schemas.py` — Pydantic models
- `frontend/src/` TypeScript types

Look for:
- Duplicated type definitions that could share a source of truth
- Similar model shapes that could use inheritance or composition
- Mismatches between backend schemas and frontend types

---

## Step 4 — Component Patterns (Frontend)

Read React components and look for:
- Components with similar layout structures (cards, tables, charts)
- Repeated UI patterns that could be extracted into shared components
- Similar props interfaces across multiple components

---

## Step 5 — Report

### Consolidation Opportunities

| Pattern | Files | Suggestion | Effort |
|---------|-------|-----------|--------|
| API fetch | page1.tsx, page2.tsx | Extract useApi() hook | Low |
| Supabase query | router1.py, router2.py | Create crud_helper.py | Medium |

**Summary**: X consolidation opportunities found. Estimated total effort: Low/Medium/High.

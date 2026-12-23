# Synaptic — Decisions Log

This document records important architectural, product, and technical decisions made during the development of Synaptic.

---

## Decision Template

### Date
YYYY-MM-DD

### Category
Architecture / Frontend / Backend / Database / AI / UI-UX / Product

### Decision

...

### Reason

...

### Alternatives Considered

...

### Status

Approved

---

# Decisions

## Decision #001

Date:
2026-07-13

Category:
Architecture

Decision:
Build Synaptic as a modern SaaS platform using Next.js, FastAPI, Supabase, and Groq AI.

Reason:
Scalable, production-ready architecture with excellent developer experience and strong AI integration.

Alternatives Considered:
- Streamlit
- Django
- Firebase

Status:
Superseded by Decisions #002 and #003 (Next.js, FastAPI, and Supabase remain approved; Groq-only AI lock is superseded by a provider-independent adapter layer starting with Gemini)

---

## Decision #002

Date:
2026-12-23

Category:
Architecture

Decision:
Build Synaptic using Next.js 16 + TypeScript (frontend), FastAPI + Python (long-term backend), Supabase PostgreSQL (database), Supabase Auth (authentication), and Supabase Storage (uploaded documents and files).

Reason:
Matches the implemented frontend foundation, isolates long-term server-side business logic and future AI/RAG pipelines in Python, and consolidates relational storage, auth, RLS, and file storage on Supabase. Note: the FastAPI backend is not yet implemented; existing empty TypeScript placeholders under `backend/` are scheduled to be replaced by a proper Python/FastAPI structure during the backend phase.

Alternatives Considered:
- Next.js-only long-term backend (rejected for future AI/document processing workflows)
- Django
- Firebase

Status:
Approved

---

## Decision #003

Date:
2026-12-23

Category:
AI / Architecture

Decision:
Implement a provider-independent AI service adapter architecture. Use Google Gemini (`@google/genai`, initial model `gemini-3.5-flash-lite`) as the initial AI provider. Keep Groq and additional providers integrable later behind the same contract without rewriting the AI Workspace. During the frontend MVP, continue executing AI calls through the existing Next.js server-side `POST /api/chat` route with provider logic isolated for future migration to FastAPI.

Reason:
Avoids vendor lock-in, preserves compatibility with the existing Gemini prototype, keeps API keys server-side, and enables a clean cutover to FastAPI later. Both `@google/genai` (`2.24.0`) and `gemini-3.5-flash-lite` are verified current identifiers.

Alternatives Considered:
- Locking Groq as the sole provider (Decision #001)
- Coupling UI components or routes directly to Gemini SDK calls
- Blocking frontend AI Workspace MVP until FastAPI is built

Status:
Approved

---

## Decision #004

Date:
2026-12-23

Category:
UI-UX / Frontend

Decision:
Adopt **Geist** and **Geist Mono** typography, neutral monochrome **OKLCH** design tokens (`frontend/app/globals.css`), **`system` as the default theme** (supporting both light and dark modes), and the existing implemented **Dashboard visual language** as the single source of truth. Do not introduce a conflicting blue/purple design system. Reconcile `frontend/styles/design-tokens.ts` with `globals.css` during future implementation cleanup.

Reason:
Eliminates drift between documentation and shipped UI, ensures consistent theming across Dashboard, AI Workspace, and the future Landing Page, and aligns with the calm, product-first visual guidelines in `10_LANDING_PAGE_VISUAL_GUIDELINES.md`.

Alternatives Considered:
- Adopting the earlier `Inter` + `JetBrains Mono` + blue/purple palette draft
- Defaulting strictly to dark mode instead of `system`

Status:
Approved

---

## Decision #005

Date:
2026-12-23

Category:
Frontend / Architecture

Decision:
Keep the authenticated Dashboard temporarily at `/` until the public Landing Page is implemented. Reserve `/` for the future Landing Page and migrate Dashboard to `/dashboard` at that time. Keep `/ai-chat` as the AI Workspace route for now, and introduce other feature routes progressively (`/tasks`, `/notes`, `/calendar`, `/messages`, `/settings`, etc.).

Reason:
Avoids unnecessary churn during AI Workspace MVP development while preserving a clean long-term separation between public marketing pages and authenticated application routes.

Alternatives Considered:
- Migrating Dashboard to `/dashboard` immediately before Landing Page exists
- Renaming `/ai-chat` to `/workspace` during MVP

Status:
Approved

---

## Decision #006

Date:
2026-12-23

Category:
UI-UX / Frontend

Decision:
Implement the AI Workspace as a **dedicated three-panel layout** (Learning Navigator, Thinking Workspace, Learning Context Panel) without wrapping it in the global `AppShell` sidebar. Provide a clear navigation affordance back to the Dashboard/main application. Populate empty header subcomponents under `frontend/features/ai/layout/header/` only when genuinely required, avoiding unnecessary abstractions.

Reason:
Prevents duplicate competing left sidebars, maximizes reading width for structured Knowledge Blocks, and maintains intuitive cross-app navigation.

Alternatives Considered:
- Nesting the three-panel AI Workspace inside `AppShell`
- Splitting every header element into separate files prematurely

Status:
Approved

---

## Decision #007

Date:
2026-12-23

Category:
Product / AI

Decision:
Scope the **AI Workspace MVP (Frontend Phase 1)** to: sessions, **structured JSON Knowledge Blocks** with validated TypeScript schemas, **non-streaming** initial responses, Markdown rendering, response actions, tool selection, local/mock Context Panel management, and responsive layouts (tablet/mobile drawers). Defer streaming, real document processing, PDF parsing, OCR, RAG, persistent backend AI memory, live interactive knowledge graphs, real-time collaboration, and voice features to later iterations.

Reason:
Delivers the core "Learning Operating System" experience early with predictable, strongly typed rendering and manageable complexity while deferring backend-heavy capabilities cleanly.

Alternatives Considered:
- Building all 27 specification sections before initial MVP release
- Streaming raw unstructured text / chat bubbles before defining the Knowledge Block contract
- Parsing unstructured Markdown heuristically instead of validated JSON Knowledge Blocks

Status:
Approved

---

## Decision #008

Date:
2026-12-23

Category:
Frontend / Architecture

Decision:
Use **Zustand** with temporary **`localStorage` persistence** for AI Workspace MVP client state (sessions, active session, messages/Knowledge Blocks, active tool, local context state, UI panel state), abstracted behind a repository/service interface ready for future Supabase/FastAPI persistence. Defer `04_DATABASE_SCHEMA.md` deduplication and AI-specific database table design until the backend phase.

Reason:
Zustand is already installed in `frontend/`, enables reliable client-side continuity across reloads during MVP without blocking on database setup, and keeps future migration to Supabase/FastAPI localized.

Alternatives Considered:
- Component-level `useState` prop drilling
- Designing and migrating Supabase AI tables prior to finishing frontend MVP

Status:
Approved
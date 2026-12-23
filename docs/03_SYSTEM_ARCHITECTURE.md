# 03 — System Architecture

> **Document Version:** 1.1
> **Project:** Synaptic
> **Last Updated:** December 2026
> **Owner:** Synaptic Engineering Team

---

# 1. Overview

## What is Synaptic?

Synaptic is an AI-powered Career Preparation Platform that helps learners prepare for both technology careers and competitive examinations through AI, community collaboration, productivity tools, and progress analytics.

Unlike traditional learning platforms, Synaptic combines multiple experiences into one unified workspace.

The platform supports multiple career paths while maintaining a common architecture and user experience.

Examples include:

- Software Engineering
- Data Science
- AI & Machine Learning
- UPSC
- SSC
- Banking
- Railways
- GATE
- CAT
- NEET
- CLAT
- State PSC
- NDA / CDS

---

# 2. Architecture Philosophy

Synaptic follows these engineering principles:

- Modular Architecture
- API-first Development
- Mobile-first UI
- Security by Design
- AI as a Platform Feature
- Scalable Infrastructure
- Clean Code
- Component Reusability
- Documentation-first Development

Every feature should be independently maintainable.

---

# 3. High-Level System Architecture

                Users
                   │
         Next.js 16 Frontend
     (Zustand + localStorage during MVP)
                   │
        HTTPS REST API Calls
                   │
             FastAPI Backend (Target)
      [MVP Interim: Next.js /api/chat]
                   │
      ┌────────────┴────────────┐
      │                         │
 Supabase                 AI Adapter Layer
(PostgreSQL +        (Gemini initial; Groq &
 Auth + Storage)     other providers future)

---

# 4. Technology Stack

## Frontend

Framework:
- Next.js 16 (App Router)

Language:
- TypeScript

UI Library:
- React 19

Styling:
- Tailwind CSS v4

Component Library:
- shadcn/ui

Animation:
- Framer Motion

Icons:
- Lucide React

Forms:
- React Hook Form

Validation:
- Zod

State Management:
- Zustand

Data Fetching:
- TanStack Query

Theme:
- next-themes

Charts:
- Recharts

Notifications:
- Sonner

---

## Backend (Target Architecture — Not Yet Implemented)

Framework:
- FastAPI

Language:
- Python 3.12+

Validation:
- Pydantic

Authentication:
- Supabase Auth

Database SDK:
- Supabase Python SDK

Background Tasks:
- FastAPI Background Tasks

Logging:
- Loguru

---

## Database

Provider:

Supabase PostgreSQL

Features:

- Authentication
- PostgreSQL
- Row Level Security
- Storage
- Realtime
- Database Functions

---

## AI

Architecture:
- Provider-independent AI service adapter interface (Decoupled from UI and route handlers)
- Structured JSON Knowledge Blocks (validated TypeScript schemas) with non-streaming responses during MVP; streaming planned for a later iteration

Initial Provider (MVP):
- Google Gemini via `@google/genai` (initial model: `gemini-3.5-flash-lite`)

Future Providers (Behind Same Adapter Interface):
- Groq (Llama and future models)
- Additional specialized providers as needed

Execution Flow:

MVP (Interim):
Frontend Workspace
↓
Next.js Server Route (`POST /api/chat`)
↓
Provider Adapter (Gemini)

Target (Long-Term):
Frontend Workspace
↓
FastAPI Backend
↓
Provider Adapter (Gemini / Groq / Others)

The browser client never holds provider API keys or communicates directly with an AI provider.

---

# 5. Folder Structure

synaptic/

frontend/
backend/
docs/

Frontend and backend are completely independent applications.

---

## Frontend

frontend/

app/
components/
features/
hooks/
lib/
providers/
services/
store/
styles/
types/
utils/
public/

---

## Backend (Target Structure — Not Yet Implemented)

Currently, `backend/` contains only empty TypeScript placeholder files created during early exploration. During the backend phase, these placeholders will be replaced by the Python/FastAPI layout below:

backend/

app/

api/
core/
db/
models/
schemas/
services/
repositories/
middleware/
utils/
ai/

main.py

---

## Route Architecture

Current (MVP / Transitional):
- `/` — Authenticated Dashboard (temporary until Landing Page is implemented)
- `/ai-chat` — AI Workspace (dedicated three-panel layout without global `AppShell` sidebar; includes clear navigation back to Dashboard)
- `/api/chat` — Interim server-side AI proxy route (provider logic isolated for future migration to FastAPI)

Target (When Landing Page Is Implemented):
- `/` — Public Landing Page
- `/dashboard` — Authenticated Dashboard
- `/ai-chat` — AI Workspace
- Progressive feature routes: `/tasks`, `/notes`, `/calendar`, `/messages`, `/settings`, etc.

---

## Frontend State & Persistence Strategy

- **MVP:** Use **Zustand** for AI Workspace client state (sessions, active session, Knowledge Blocks, active tool, local context, responsive drawer state) with temporary **`localStorage` persistence**.
- **Long-Term:** Isolate store actions behind a service/repository boundary so persistence migrates cleanly to **Supabase PostgreSQL** and **FastAPI** without rewriting workspace UI components.
- Note: Database schema deduplication (`04_DATABASE_SCHEMA.md`) and AI-specific table design are deferred until the backend phase.

---

# 6. Application Layers

Presentation Layer

↓

Business Logic

↓

Service Layer

↓

Database Layer

↓

External Services

Responsibilities are separated between layers.

Business logic must never exist inside UI components.

---

# 7. Authentication Architecture

Authentication Provider:

Supabase Auth

Authentication Flow

User Login

↓

Supabase Authentication

↓

JWT Token

↓

Frontend stores secure session

↓

Requests include Bearer Token

↓

FastAPI validates token

↓

Access granted

Authentication methods:

- Email & Password
- Google OAuth (Future)
- GitHub OAuth (Future)

---

# 8. Career Path Architecture

Every user selects one Career Path during onboarding.

Examples:

Technology

- Software Engineering
- Data Science
- AI

Government Exams

- UPSC
- SSC
- Banking
- Railways

Higher Education

- GATE
- CAT
- CLAT
- NEET

The Career Path personalizes:

- Dashboard
- Community
- AI Responses
- Analytics
- Resources
- Recommendations

The platform architecture remains the same.

---

# 9. Core Modules

## Authentication

Responsibilities

- Register
- Login
- Logout
- Session Management

---

## Dashboard

Responsibilities

- Progress
- Recommendations
- Analytics
- Goals

---

## Community

Responsibilities

- Rooms
- Discussions
- Reactions
- Matchmaking

---

## AI Mentor

Responsibilities

- Chat
- Flashcards
- Summaries
- Study Plans
- Interview Practice

---

## Focus Workspace

Responsibilities

- Pomodoro
- Daily Goals
- Study Planner
- Focus Sessions

---

## Resources

Responsibilities

- Notes
- PDFs
- Videos
- Bookmarks

---

## Analytics

Responsibilities

- Progress
- Streaks
- Study Hours
- AI Usage

---

## Settings

Responsibilities

- Profile
- Theme
- Notifications
- Privacy

---

# 10. API Communication (Target Architecture)

> **MVP Note:** The flow below represents the **target long-term architecture**. During the current AI Workspace MVP, AI requests temporarily use the Next.js server-side `POST /api/chat` route (with isolated provider logic) before migrating to FastAPI.

All target backend communication follows this flow.

Frontend

↓

REST API

↓

FastAPI

↓

Services

↓

Supabase

↓

Response

The frontend never communicates directly with the database.

---

## 11. AI Request Flow

MVP (Interim Server-Side Route):

User
↓
Next.js Frontend (`AIWorkspace` + Zustand store)
↓
`POST /api/chat` (Next.js Server Route)
↓
Prompt Builder + AI Provider Adapter (Gemini initial)
↓
Validated JSON Knowledge Blocks (non-streaming)
↓
Frontend

Target (Long-Term Backend):

User
↓
Next.js Frontend
↓
FastAPI Backend
↓
Prompt Builder + Provider-Independent AI Adapter (Gemini / Groq / Others)
↓
Structured Response Formatter (streaming planned later)
↓
Frontend

Prompt engineering, API keys, and provider SDK logic remain strictly server-side and isolated from UI components.

---

# 12. Security Principles

Authentication required.

Authorization enforced.

Row Level Security enabled.

Environment variables never exposed.

Sensitive operations performed server-side.

HTTPS everywhere.

Input validation on every endpoint.

Rate limiting (Future).

Audit logs (Future).

---

# 13. Performance Strategy

Use lazy loading.

Use code splitting.

Optimize images.

Server Components where appropriate.

Cache API responses.

Pagination for large datasets.

Virtualized lists for chats.

Database indexing.

---

# 14. Scalability Strategy

Synaptic should support:

- Thousands of concurrent users
- Multiple career paths
- Additional AI providers
- Additional modules
- Mobile application
- Premium subscriptions

without major architectural changes.

---

# 15. Deployment Architecture

Frontend

↓

Vercel

↓

Backend

↓

Railway

↓

Supabase Cloud

↓

AI Provider APIs (Gemini initial; Groq & others future)

Each service can scale independently.

---

# 16. Engineering Standards

Use TypeScript strict mode.

Follow ESLint rules.

Use Prettier formatting.

Write reusable components.

Avoid duplicated code.

Prefer composition over inheritance.

Keep functions small.

Document public APIs.

Use descriptive commit messages.

---

# 17. Future Expansion

The architecture is intentionally designed to support:

- Native Mobile Apps
- AI Voice Mentor
- Mock Interviews
- Premium Subscription
- Payment Integration
- Admin Dashboard
- Company Communities
- Real-time Collaboration
- Calendar Sync
- Job Tracking
- Resume Builder
- Portfolio Generator

without redesigning the system.

---

# 18. Architecture Goals

The primary goals of Synaptic are:

- Scalability
- Reliability
- Maintainability
- Security
- Performance
- Excellent User Experience
- Modular Design
- AI-first Development
- Production Readiness

Every engineering decision should support these goals.

---

**End of Document**
# 00 — Project Overview

## Project Name

Synaptic

---

## Mission

Synaptic is an AI-powered collaborative learning platform designed to help students preparing for technology careers and competitive examinations learn together, stay productive, and achieve their goals.

---

## Vision

To become the most intelligent and collaborative preparation platform for learners worldwide by combining AI, community learning, productivity tools, and personalized guidance.

---

## Target Users

- Software Engineering Students
- Data Science Aspirants
- AI/ML Students
- UPSC Aspirants
- SSC Aspirants
- Banking Exam Students
- GATE Aspirants
- CAT Aspirants
- Railway Exam Students
- NEET Aspirants
- CLAT Aspirants
- Any learner preparing for structured career goals

---

## Core Features

- AI Study Assistant
- Career-specific Communities
- Real-time Chat Rooms
- AI Flashcards
- AI Summaries
- Matchmaking Study Partner
- Progress Dashboard
- Focus Timer
- Karma System
- Analytics
- Resource Sharing
- Personalized Recommendations

---

## Technology Stack

Frontend:
- Next.js 16 (App Router)
- React 19
- TypeScript
- Tailwind CSS v4
- shadcn/ui (Base UI)
- Zustand
- next-themes

Backend (Planned / Not Yet Implemented):
- FastAPI
- Python

Database & Platform Services (Planned):
- Supabase PostgreSQL
- Supabase Auth
- Supabase Storage

AI (Provider-Independent Adapter Architecture):
- Gemini (initial provider, `@google/genai`, model `gemini-3.5-flash-lite`; served via Next.js `POST /api/chat` during frontend MVP)
- Groq and additional providers (planned behind the same adapter interface)

Deployment (Planned):
- Vercel
- Railway
- Supabase Cloud

---

## Documentation Index

00 - Project Overview (`00_PROJECT_OVERVIEW.md`)

01 - Engineering Handbook (`01_ENGINEERING_HANDBOOK.md`)

02 - Product Requirements (`02_PRODUCT_REQUIREMENTS.md`)

03 - System Architecture (`03_SYSTEM_ARCHITECTURE.md`)

04 - Database Schema (`04_DATABASE_SCHEMA.md`) — draft; deduplication and AI Workspace tables deferred to backend phase

05 - API Specification (`05_API_SPECIFICATION.md`)

06 - UI Design System (`06_UI_DESIGN_SYSTEM.md`)

07 - Development Roadmap (`07_DEVELOPMENT_ROADMAP.md`)

08 - Decisions Log (`08_DECISIONS_LOG.md`)

09 - Feature Roadmap (`09_FEATURE_ROADMAP.md`)

10 - Landing Page Visual Guidelines (`10_LANDING_PAGE_VISUAL_GUIDELINES.md`)

11 - AI Workspace Specification (`11_AI_WORKSPACE_SPECIFICATION.md`)

---

## Current Status

Version: 0.1.0

Stage:
Frontend Foundation Complete · Dashboard UI Implemented (Mock Data) · AI Workspace MVP In Progress (Architectural Alignment Approved)

Implemented:
- Next.js 16 frontend foundation (Sprint 0 & Sprint 1)
- Dashboard UI with mock data (temporarily served at `/`)
- Initial AI Workspace prototype and Gemini `/api/chat` route (uncommitted working tree)

Not Yet Implemented:
- Public Landing Page (will claim `/` when built; Dashboard moves to `/dashboard`)
- FastAPI / Python backend (`backend/` currently holds empty TypeScript placeholders to be replaced in the backend phase)
- Supabase PostgreSQL, Auth, Storage, and persistent data layer

---

## Repository Structure

backend/

frontend/

docs/

README.md

LICENSE

---

## Project Principles

- Documentation First
- Clean Architecture
- AI First
- Security First
- Mobile First
- Scalable
- Modular
- Developer Friendly
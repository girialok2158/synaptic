# Synaptic — Feature Roadmap

## Overview

This document serves as the master roadmap for all planned features in Synaptic.

Every feature should pass through the following lifecycle before release:

Idea
↓
Product Discussion
↓
UI/UX Design
↓
Approval
↓
Frontend Development
↓
Backend Development
↓
Testing
↓
Deployment

---

## Current Implementation Sequence & Route Mapping

Active delivery intentionally prioritizes core workspace experience ahead of social/real-time modules:

1. **Frontend Foundation & Dashboard UI** — Complete with mock data; temporarily served at `/`.
2. **AI Workspace Frontend MVP** — Next active milestone at `/ai-chat` (dedicated three-panel layout, Zustand + `localStorage`, provider-independent AI adapter with Gemini initial via Next.js `/api/chat`).
3. **Public Landing Page** — Claims `/` when implemented and migrates Dashboard to `/dashboard`.
4. **Backend & Persistence** — FastAPI + Python backend, Supabase PostgreSQL/Auth/Storage, schema deduplication, and AI table design.
5. **Progressive Feature Expansion** — `/tasks`, `/notes`, `/calendar`, `/messages`, `/settings`, Communities, Study Rooms, Matchmaking, Gamification, Analytics, and deferred AI capabilities.

---

# Phase 1 — Public Website

## Landing Page
- Hero Section
- Features Overview
- AI Showcase
- Community Showcase
- Testimonials
- FAQ
- Call-to-Action
- Footer

## Additional Pages
- About
- Contact
- Privacy Policy
- Terms of Service
- 404 Page

---

# Phase 2 — Authentication

- Sign Up
- Sign In
- Forgot Password
- Email Verification
- Profile Creation
- Onboarding
- Goal Selection
- Exam Selection
- Interest Selection

---

# Phase 3 — Dashboard

- Personalized Dashboard
- Study Overview
- Daily Goals
- Weekly Progress
- Recent Activity
- Quick Actions
- Analytics Cards

---

# Phase 4 — Communities

- Community Discovery
- Join Communities
- Community Feed
- Community Profiles
- Community Moderation
- Categories
- Trending Communities

---

# Phase 5 — Study Rooms

- Public Study Rooms
- Private Study Rooms
- Voice Study Rooms (Future)
- Pomodoro Sessions
- Shared Timers
- Room Leaderboard
- Live Participants

---

# Phase 6 — Real-Time Chat

- Community Chat
- Study Room Chat
- Direct Messages
- File Sharing
- Emoji Reactions
- Mentions
- Typing Indicators
- Read Receipts
- Online Presence
- Chat Search

---

# Phase 7 — AI Workspace (`/ai-chat`)

## MVP (Frontend Phase 1 — Approved Scope)
- Session management (Zustand + temporary `localStorage` persistence)
- Structured JSON Knowledge Blocks (validated TypeScript schemas, non-streaming initially)
- Markdown rendering & code display
- Prompt Composer & tool selection (local/mock mode switching)
- Response actions (copy, regenerate, explain simpler/deeper, bookmark/local save actions)
- Local/mock Learning Context Panel (subject, goal, metadata)
- Responsive layouts (collapsible left navigator & drawer/bottom-sheet context panel)
- Provider-independent AI adapter (Gemini initial via Next.js `POST /api/chat`)

## Deferred (Phase 2+ / Backend Phase)
- Streaming responses
- Real document upload processing, PDF parsing, OCR, and RAG
- Persistent backend AI memory (Supabase / FastAPI)
- Live interactive Knowledge Graph
- Collaborative shared AI workspaces
- Voice conversations
- Full cross-module persistence (AI Study Planner, Flashcard decks, Quiz Library, Notes sync, Weekly Progress Review)
- Additional AI providers (Groq, others) behind the adapter interface

---

# Phase 8 — Learning Hub

- Notes
- Flashcards
- Quizzes
- Bookmarks
- Saved Resources
- Revision Sessions
- Learning History

---

# Phase 9 — Matchmaking

- Find Study Partners
- Match by Exam
- Match by Subject
- Match by Skill Level
- Match by Availability
- Suggested Study Groups

---

# Phase 10 — Productivity

- Focus Timer
- Pomodoro Timer
- Study Calendar
- Daily Planner
- Weekly Planner
- Task Management
- Goals
- Habit Tracker

---

# Phase 11 — Gamification

- Karma Points
- XP System
- Badges
- Achievements
- Daily Streaks
- Weekly Challenges
- Leaderboards

---

# Phase 12 — Analytics

- Study Time Analytics
- Subject Performance
- Weak Topic Detection
- AI Insights
- Learning Trends
- Progress Reports

---

# Phase 13 — Resources

- Shared Notes
- PDFs
- Books
- Question Banks
- Previous Year Papers
- Community Uploads

---

# Phase 14 — Notifications

- In-App Notifications
- Email Notifications
- Reminder System
- Study Alerts
- Community Updates

---

# Phase 15 — Profile & Settings

- User Profile
- Account Settings
- Privacy Settings
- Theme Settings
- Notification Preferences
- Connected Accounts

---

# Phase 16 — Admin Panel (Future)

- User Management
- Community Management
- Reports
- Analytics Dashboard
- Moderation Tools

---

# Phase 17 — Mobile Application (Future)

- Android App
- iOS App
- Push Notifications
- Offline Study
- Mobile Widgets

---

# Phase 18 — Premium Features (Future)

- Synaptic Pro
- Unlimited AI
- Advanced Analytics
- Exclusive Communities
- Cloud Sync
- Premium Study Planner

---

# Long-Term Vision

Synaptic aims to become the complete operating system for learning.

Roadmap Evolution:

Learning Platform
↓
AI Learning Platform
↓
Collaborative Learning Platform
↓
Knowledge Management Platform
↓
Personal Learning Operating System
↓
Global Education Ecosystem
# 06 — UI Design System

Version: 1.1

Status: Approved (Aligned with Implemented Dashboard)

---

# Design Philosophy

Synaptic should feel like a premium SaaS platform.

Inspired by

- Linear
- Notion
- Discord
- Stripe
- GitHub
- Vercel
- Raycast

Core Principles

- Clean
- Minimal
- Fast
- Modern
- Accessible
- Mobile First

---

# Design Language

Style

Modern SaaS

Rounded Corners

Medium

Glass Effects

Minimal

Animations

Smooth

Spacing

Generous

Typography

Professional

---

# Color Palette

Source of Truth:
- Neutral monochrome **OKLCH** CSS variables defined in `frontend/app/globals.css`.
- The existing implemented **Dashboard** visual language defines the canonical product aesthetic (calm, minimal, high-contrast neutral surfaces).
- Do **not** introduce a conflicting blue/purple brand palette.
- Note: `frontend/styles/design-tokens.ts` currently holds older draft hex values and will be reconciled with `globals.css` during cleanup.

Surfaces (Light / Dark OKLCH):
- Background (`--background`): `oklch(1 0 0)` / `oklch(0.145 0 0)`
- Card (`--card`): `oklch(1 0 0)` / `oklch(0.205 0 0)`
- Popover (`--popover`): `oklch(1 0 0)` / `oklch(0.205 0 0)`
- Secondary / Muted / Accent: neutral monochrome OKLCH steps (`0.97` light / `0.269` dark)

Brand & Ink:
- Primary (`--primary`): `oklch(0.205 0 0)` / `oklch(0.922 0 0)`
- Foreground (`--foreground`): `oklch(0.145 0 0)` / `oklch(0.985 0 0)`
- Muted Foreground (`--muted-foreground`): `oklch(0.556 0 0)` / `oklch(0.708 0 0)`

Borders & Inputs:
- Border (`--border`): `oklch(0.922 0 0)` / `oklch(1 0 0 / 10%)`
- Input (`--input`): `oklch(0.922 0 0)` / `oklch(1 0 0 / 15%)`
- Ring (`--ring`): `oklch(0.708 0 0)` / `oklch(0.556 0 0)`

Semantic Feedback (reserved strictly for status/meaning, never branding):
- Destructive (`--destructive`): `oklch(0.577 0.245 27.325)` / `oklch(0.704 0.191 22.216)`
- Success / Warning / Info: subtle semantic indicators only (e.g., task priority, trends)

---

# Typography

Primary Font

Geist (`--font-geist-sans`)

Code / Mono Font

Geist Mono (`--font-geist-mono`)

Font Scale

H1

48px

H2

36px

H3

30px

H4

24px

Body

16px

Caption

14px

Small

12px

---

# Border Radius

Small

8px

Medium

12px

Large

20px

Extra Large

24px

Cards

16px

Buttons

12px

Inputs

12px

---

# Shadows

Cards

Soft Shadow

Modals

Medium Shadow

Dropdowns

Light Shadow

Floating Elements

Large Shadow

---

# Layout

Maximum Width

1440px

Container Width

1280px

Grid

12 Columns

Sidebar

256px (`w-64`) for global application navigation

Dashboard Content

Responsive

---

# Spacing Scale

4px

8px

12px

16px

24px

32px

48px

64px

96px

---

# Components

Buttons

Primary

Secondary

Outline

Ghost

Danger

Loading

Icon Button

Cards

Information Card

Profile Card

Dashboard Card

Statistic Card

AI Card

Community Card

Feature Card

Forms

Text Input

Password Input

Search

Select

Textarea

Checkbox

Radio

Switch

File Upload

Badges

New

Premium

Verified

Top Contributor

Moderator

Admin

Avatars

Small

Medium

Large

Extra Large

Navigation

Navbar

Sidebar

Bottom Navigation

Breadcrumb

Tabs

Pagination

Tables

Responsive

Searchable

Sortable

Empty State

Loading State

---

# Icons

Library

Lucide React

Style

Outlined

Consistent Size

20px

24px

32px

---

# Animations

Page Fade

150ms

Hover Scale

Button Ripple

Smooth Sidebar

Modal Fade

Skeleton Loading

Toast Animation

---

# Theme

System Theme

Default (`defaultTheme="system"` via `next-themes`)

Light Mode

Supported

Dark Mode

Supported

---

# Accessibility

WCAG AA

Keyboard Navigation

Screen Reader Friendly

Visible Focus States

Color Contrast Compliance

ARIA Labels

---

# Responsive Breakpoints

Mobile

320px+

Tablet

768px+

Laptop

1024px+

Desktop

1280px+

Large Desktop

1536px+

---

# Dashboard Layout

Left Sidebar (`AppShell`, `w-64`)

Top Navigation (`Header`)

Main Content

Responsive Mobile Menu (planned)

---

# AI Workspace Layout (Exception to `AppShell`)

The AI Workspace (`/ai-chat`) uses a dedicated **three-panel layout** without the global `AppShell` sidebar to avoid duplicate competing sidebars:

- **Top Workspace Header** (compact; includes clear navigation back to Dashboard)
- **Left Panel:** Learning Navigator (collapsible / drawer on tablet & mobile)
- **Center Panel:** Thinking Workspace (Knowledge Blocks + Prompt Composer)
- **Right Panel:** Learning Context Panel (drawer / bottom sheet on tablet & mobile)

---

# UI Pages

Landing Page

Authentication

Onboarding

Dashboard

Profile

Study Groups

Chat Rooms

Flashcards

Focus Timer

Matchmaker

Leaderboard

Notifications

Settings

Admin Panel

Premium

Help Center

---

# Component Naming

Button

Card

Input

Avatar

Badge

Navbar

Sidebar

Modal

Dialog

Dropdown

Tooltip

Toast

Tabs

Accordion

Table

Pagination

Loader

---

# Future Design Goals

Beautiful animations

Micro interactions

Interactive dashboards

AI-powered UI suggestions

Mobile App Design System

Glassmorphism (where appropriate)

---

End of Document
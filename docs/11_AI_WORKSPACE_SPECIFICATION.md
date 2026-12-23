# 11_AI_WORKSPACE_SPECIFICATION.md

# Synaptic — AI Workspace Product Design Specification

**Document Version:** 1.1  
**Status:** Approved for Frontend MVP Implementation (Aligned December 2026)  
**Sprint:** Sprint 2  
**Product:** Synaptic – Learning Operating System  
**Route:** `/ai-chat` (dedicated three-panel layout, no global `AppShell` sidebar; includes clear navigation back to Dashboard)

> **Architectural Alignment Notice (Decisions #002–#008):**
> - **Design System:** Follow **Geist** + **Geist Mono**, neutral monochrome **OKLCH** tokens (`frontend/app/globals.css`), **`system` default theme** (light & dark supported), and the implemented Dashboard visual language. Do not introduce a conflicting blue/purple palette.
> - **AI Execution (MVP):** Use a provider-independent AI adapter layer with **Gemini** (`@google/genai`, `gemini-3.5-flash-lite`) via the existing Next.js server-side `POST /api/chat` route. Provider logic must stay isolated for future migration to **FastAPI** and future support for **Groq** and additional providers.
> - **Response Contract (MVP):** Render **structured JSON Knowledge Blocks** validated with TypeScript schemas (`zod`) and Markdown rendering. Begin with **non-streaming** responses; streaming is deferred to a later iteration.
> - **State & Persistence (MVP):** Manage workspace state with **Zustand** and temporary **`localStorage` persistence**, isolated behind a service/repository interface ready for future **Supabase / FastAPI** persistence.
> - **Header Components:** Populate empty placeholder files under `frontend/features/ai/layout/header/` only when genuinely needed; avoid unnecessary abstractions.
> - **MVP vs Deferred Scope:** See **Appendix E (Section 28)** for the exact implementation boundary.

---

# Overview

The AI Workspace is one of Synaptic's flagship experiences.

It is **not** a chatbot.

It is **not** another AI wrapper.

It is the intelligence layer that powers the entire Learning Operating System.

The AI Workspace helps users think, learn, organize knowledge, solve problems, generate study material, and make continuous academic progress.

Unlike traditional conversational AI products, every interaction inside the AI Workspace should produce durable learning assets that integrate seamlessly with the rest of Synaptic.

The design philosophy is:

> **AI is infrastructure, not a destination.**

The workspace should feel like an intelligent study companion that understands the learner's goals, subjects, documents, notes, and progress.

---

# Table of Contents

1. Product Purpose
2. User Goals
3. Information Architecture
4. User Journey
5. Layout Specification
6. Empty State
7. Prompt Composer
8. AI Response Design
9. AI Actions
10. Context Panel
11. Knowledge Integration
12. AI Tools
13. File & Document Experience
14. Multi-Session Experience
15. Visual Design
16. Responsive Design
17. Accessibility
18. Motion
19. Microinteractions
20. Wireframes
21. User Task Flow
22. Design Review
23. Future Evolution

Appendices

24. Empty State Experience (Refinement)

25. Structured AI Response Design (Knowledge Blocks)

26. Workspace Memory & Session Resume

27. AI Confidence, Sources & Provenance

---

# 1. Product Purpose

## Feature Goal

Create the intelligence layer of Synaptic that transforms AI interactions into durable learning outcomes instead of temporary conversations.

The AI Workspace should become the place where users think, learn, research, revise, and organize knowledge while remaining connected to every other part of the platform.

---

## User Problems

Modern AI assistants are powerful but fragmented.

They typically suffer from several limitations:

- Conversations disappear into history.
- Valuable insights are difficult to reuse.
- Context is short-lived.
- Documents, notes, quizzes, and study plans exist separately.
- Learning progress is rarely preserved.
- AI acts like a chat partner instead of a long-term learning companion.

As a result, students repeatedly ask the same questions, recreate study material, and manually organize knowledge across multiple applications.

---

## Design Objectives

The AI Workspace should:

- Transform AI responses into reusable knowledge.
- Encourage deeper understanding instead of quick answers.
- Maintain awareness of learning goals.
- Remember academic context throughout a study session.
- Connect seamlessly with every Synaptic feature.
- Reduce cognitive load.
- Encourage continuous learning rather than isolated interactions.

Every response should naturally guide users toward meaningful next steps.

---

## How It Differs From Traditional AI Chat Applications

Traditional AI products focus on conversations.

Synaptic focuses on learning.

### Traditional AI

- Blank conversation
- Ask question
- Receive answer
- Conversation ends

### Synaptic AI Workspace

- Learning context already available
- AI understands subjects and goals
- Responses become reusable learning assets
- Knowledge integrates with Notes
- Flashcards generated automatically
- Quizzes created instantly
- Study Planner updated
- Progress tracked
- Learning continues

The AI Workspace is therefore a knowledge workspace rather than a messaging interface.

---

## Integration With Synaptic

The AI Workspace acts as the intelligence layer for the entire platform.

It integrates directly with:

- Dashboard
- Notes
- Flashcards
- Quizzes
- Study Planner
- Calendar
- Tasks
- Communities
- Study Rooms
- Knowledge Library
- Learning Analytics
- Focus Sessions

AI should never feel isolated.

Every interaction should strengthen the overall learning ecosystem.

---

# 2. User Goals

The AI Workspace is designed around educational workflows rather than generic prompts.

The highest-frequency workflows receive the greatest visual priority.

---

## Priority 1 — Core Learning

### Ask Questions

Clarify concepts quickly.

Examples:

- Explain recursion.
- What is glycolysis?
- Why does TCP require three-way handshakes?

---

### Explain Difficult Concepts

Break complex topics into understandable explanations.

Support:

- Simple explanation
- Detailed explanation
- Visual analogy
- Real-world examples

---

### Summarize Notes

Convert lengthy notes into concise study material.

Outputs may include:

- Key points
- Summary
- Important definitions
- Revision notes

---

### Analyze Uploaded Documents (Deferred — Phase 2+)

Understand PDFs, lecture slides, textbooks, research papers, and other educational resources.

Users should be able to ask questions about entire documents or selected sections.

---

## Priority 2 — Study Material Generation

### Generate Flashcards

Convert:

- Notes
- AI responses
- Documents
- Summaries

into review-ready flashcards.

---

### Generate Quizzes

Create quizzes using:

- AI explanations
- Uploaded PDFs
- Saved notes
- Flashcards
- Subjects

Support multiple formats:

- Multiple choice
- Short answer
- True/False
- Fill in the blanks

---

### Create Study Plans

Generate structured study schedules based on:

- Available time
- Target examination
- Weak topics
- Revision frequency

---

### Revision Planning

Help learners organize upcoming revision sessions.

Recommend:

- Topics to revisit
- Suggested sequence
- Estimated duration

---

## Priority 3 — Productivity

### Research Assistance

Help users explore unfamiliar subjects.

Support:

- Topic comparisons
- Research summaries
- Concept exploration
- Reading suggestions

---

### Coding Help

Assist with:

- Programming concepts
- Debugging
- Algorithm explanations
- Code reviews
- Best practices

---

### Mathematical Reasoning

Provide structured solutions rather than simply producing answers.

Encourage understanding.

Support:

- Equations
- Proofs
- Derivations
- Step-by-step solutions

---

### Citation Support

Help students:

- Generate references
- Format citations
- Organize sources

---

### Brainstorming

Support idea generation for:

- Projects
- Essays
- Research
- Presentations

---

### Translation

Translate educational material while preserving meaning.

---

### Grammar Assistance

Improve clarity and readability of written work.

---

# Workflow Priority Summary

| Priority | Workflow | Expected Frequency |
|----------|-----------|-------------------|
| ★★★★★ | Ask Questions | Very High |
| ★★★★★ | Explain Concepts | Very High |
| ★★★★★ | Summarize Notes | Very High |
| ★★★★★ | Analyze Documents | Very High |
| ★★★★☆ | Flashcards | High |
| ★★★★☆ | Quizzes | High |
| ★★★★☆ | Study Plans | High |
| ★★★★☆ | Revision Planning | High |
| ★★★☆☆ | Coding Help | Medium |
| ★★★☆☆ | Research | Medium |
| ★★★☆☆ | Mathematics | Medium |
| ★★★☆☆ | Citation Support | Medium |
| ★★★☆☆ | Brainstorming | Medium |
| ★★☆☆☆ | Translation | Lower |
| ★★☆☆☆ | Grammar | Lower |

The interface should naturally prioritize the highest-frequency workflows while keeping advanced capabilities readily accessible.

---

# 3. Information Architecture

The AI Workspace is organized around **learning context**, not conversation history.

The architecture emphasizes continuity, organization, and reusable knowledge.

---

## Primary Layout

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ Workspace Header                                                             │
├──────────────┬──────────────────────────────────────┬────────────────────────┤
│ Learning     │ Thinking Workspace                   │ Learning Context       │
│ Navigator    │                                      │                        │
│              │ AI Knowledge Blocks                  │ Current Goal           │
│ Sessions     │                                      │ Current Subject        │
│ Collections  │ Generated Assets                     │ Documents             │
│ Search       │                                      │ Notes                │
│ Recent       │ Prompt Composer                      │ Planner              │
│              │                                      │ Knowledge Graph      │
└──────────────┴──────────────────────────────────────┴────────────────────────┘
```

---

## Workspace Header

Provides orientation and global controls.

Contains:

- Workspace title
- Current subject
- AI model indicator
- Session timer
- Search
- Global settings
- User profile

---

## Learning Navigator (Left Sidebar)

Purpose:

Organize long-term learning rather than short-term conversations.

Sections:

- New Workspace
- Recent Sessions
- Subjects
- Saved Collections
- Search
- Bookmarks
- Archived Sessions

The sidebar represents learning history rather than chat history.

---

## Thinking Workspace

The primary working area.

Instead of speech bubbles, responses are displayed as structured knowledge blocks separated by generous whitespace.

Supported content includes:

- Questions
- AI explanations
- Code
- Mathematics
- Tables
- Study material
- Flashcards
- Quizzes
- References
- Embedded resources

---

## Prompt Composer

Persistent at the bottom of the workspace.

Always accessible.

Acts as the primary interaction point.

It should feel like a productivity tool rather than a messaging input.

---

## Learning Context Panel

Persistent contextual awareness.

Contains:

- Current Goal
- Current Subject
- Uploaded Documents
- Referenced Notes
- Planner
- Session Metadata
- AI Memory
- Knowledge Graph Preview
- Recent Resources

This panel continuously updates throughout the session.

---

# Information Architecture Principles

The workspace is built around five core ideas:

1. Context before conversation.
2. Knowledge before messages.
3. Actions before repetition.
4. Learning before chatting.
5. Progress before history.

These principles distinguish Synaptic from general-purpose AI applications.

---

# 4. User Journey

The AI Workspace should encourage continuous learning through guided progression.

Every interaction should naturally lead to the next meaningful learning activity.

---

## Complete Journey

```text
Open AI Workspace
        ↓
Learning Context Loads
        ↓
Educational Empty State
        ↓
First Prompt
        ↓
AI Response
        ↓
Suggested Learning Actions
        ↓
Generate Study Material
        ↓
Save Knowledge
        ↓
Update Planner
        ↓
Track Progress
        ↓
Continue Learning
```

---

## Stage 1 — Open Workspace

The workspace immediately restores relevant context.

Users should feel:

"This already knows what I'm working on."

Visible information may include:

- Current subject
- Active learning goal
- Today's study progress
- Recent documents
- Last active session

---

## Stage 2 — Empty State

The workspace encourages meaningful learning instead of generic conversation.

Suggested educational actions include:

- Explain a concept
- Upload lecture notes
- Generate revision material
- Create flashcards
- Compare two topics
- Plan today's study session

---

## Stage 3 — First Prompt

The learner asks a question or uploads material.

The workspace adapts to the chosen workflow.

Examples:

Question

↓

Concept explanation

PDF

↓

Document analysis

Notes

↓

Summary

Goal

↓

Study plan

---

## Stage 4 — AI Response

Responses appear as structured learning material.

Not chat bubbles.

The emphasis is readability, organization, and long-term usefulness.

---

## Stage 5 — Suggested Learning Actions

After every response the workspace recommends meaningful next steps.

Examples:

- Save as Note
- Generate Flashcards
- Generate Quiz
- Explain Further
- Translate
- Compare Concepts
- Add to Study Plan
- Bookmark

The AI encourages learning progression rather than waiting for another prompt.

---

## Stage 6 — Knowledge Integration

Generated outputs become part of Synaptic.

Examples:

Explanation

↓

Saved Note

Summary

↓

Revision Material

Flashcards

↓

Daily Review Queue

Quiz

↓

Assessment Library

Study Plan

↓

Planner

Nothing remains trapped inside a conversation.

---

## Stage 7 — Continue Learning

The workspace always presents the next logical learning opportunity.

Examples:

Continue previous chapter.

Review weak topics.

Generate practice questions.

Resume revision.

Explore related concepts.

Learning becomes continuous rather than episodic.

---

# 5. Layout Specification

The AI Workspace follows a three-panel productivity layout that emphasizes focus, context, and continuity.

---

## Workspace Header

Purpose:

Global orientation and controls.

Contains:

- Workspace title
- Current subject
- AI model indicator
- Session timer
- Global search
- Settings
- User profile

The header remains compact and visually quiet.

---

## Learning Navigator

Persistent left sidebar.

Primary sections:

- New Workspace
- Recent Sessions
- Subjects
- Saved Collections
- Search
- Bookmarks
- Archived

The navigator prioritizes learning organization over chronological conversation history.

---

## Thinking Workspace

The largest area of the interface.

Displays:

- User prompts
- AI knowledge blocks
- Generated study assets
- References
- Interactive educational content

Whitespace should separate ideas clearly.

Reading should feel comfortable during long sessions.

---

## Prompt Composer

Docked at the bottom.

Never overlaps content.

Always available.

Supports:

- Text input
- Attachments
- Tool selection
- Context awareness
- Future voice input

---

## Learning Context Panel

Persistent on desktop.

Contains:

- Current Goal
- Subject
- Documents
- Notes
- Planner
- AI Memory
- Knowledge Graph
- Session Metadata

The panel updates dynamically.

---

## Footer

Minimal.

Contains:

- Keyboard shortcuts
- Session status
- AI disclaimer

No promotional content.

---

## Layout Hierarchy

Priority order:

1. Thinking Workspace
2. Prompt Composer
3. Learning Context
4. Learning Navigator
5. Header

The workspace should always emphasize learning content over navigation chrome.

---

## Responsive Behavior

Desktop

Three-panel layout.

Laptop

Reduced context panel width.

Tablet

Context panel becomes a slide-over drawer.

Sidebar may collapse.

Mobile

Single-column layout.

Bottom composer.

Drawer-based navigation.

Modal context panel.

The user should never lose access to critical functionality regardless of device.

---

# 6. Empty State

The empty workspace should inspire curiosity rather than ask a generic question.

It should immediately communicate that Synaptic helps users build knowledge.

---

## Headline

**What would you like to understand today?**

---

## Supporting Copy

Start with a question, upload study material, or continue your learning journey.

Synaptic will help you build knowledge—not just answers.

---

## Suggested Educational Prompts

Examples:

- Explain quantum entanglement using simple analogies.
- Summarize this research paper.
- Generate revision notes from my lecture slides.
- Compare REST and GraphQL.
- Help me understand Fourier transforms.
- Create practice questions for Operating Systems.
- Build a study plan for my upcoming exam.

These prompts should rotate periodically to showcase different workflows.

---

## Suggested Actions

Below the prompt suggestions, display lightweight action cards:

- Explain a Concept
- Analyze a PDF
- Generate Flashcards
- Create a Quiz
- Plan a Study Session
- Summarize Notes

These actions should encourage exploration without overwhelming the user.

---

## Visual Design

The empty state should feature a subtle illustration of a clean study workspace where documents, notes, AI, and learning tools are connected through a unified visual system.

Avoid mascots, playful graphics, or decorative illustrations.

The illustration should reinforce professionalism and focus.

---

## Empty State Objectives

The empty state should make users feel:

- Curious
- Motivated
- Supported
- Ready to begin

The first interaction should feel like opening an organized learning workspace rather than entering a chat room.

---

**End of Part 1 (Sections 1–6)**

The next part will cover:

- 7. Prompt Composer
- 8. AI Response Design
- 9. AI Actions
- 10. Context Panel
- 11. Knowledge Integration
- 12. AI Tools

---

# 7. Prompt Composer

## Purpose

The Prompt Composer is the primary interaction point of the AI Workspace.

Unlike traditional chat applications, it should feel like a professional productivity tool designed for learning, research, and knowledge creation.

The composer encourages users to think in terms of educational tasks rather than conversations.

---

## Design Objectives

The Prompt Composer should:

- Feel calm and inviting.
- Encourage educational workflows.
- Support multiple input methods.
- Provide awareness of current learning context.
- Scale from quick questions to complex research tasks.
- Reduce friction while remaining visually unobtrusive.

The composer should remain persistent throughout the workspace without dominating the interface.

---

## Layout

The Prompt Composer consists of:

```
┌──────────────────────────────────────────────────────────────────────┐
│ Context Indicator                                   Active Subject ▼ │
├──────────────────────────────────────────────────────────────────────┤
│ Ask a question, analyze notes, summarize a PDF...                   │
├──────────────────────────────────────────────────────────────────────┤
│ 📎  Tools ▼   Attach   Voice (Future)        Character Count   Send │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Primary Elements

### Input Field

Supports:

- Multi-line text
- Rich prompt composition
- Large prompts
- Natural language

The input expands vertically as users type while maintaining comfortable reading width.

---

### Placeholder Behavior

Instead of generic placeholders such as:

> Ask me anything...

Use educational guidance.

Examples:

- Explain Operating System scheduling.
- Summarize today's lecture notes.
- Create flashcards from my PDF.
- Help me prepare for tomorrow's exam.
- Compare Binary Trees and B-Trees.

Placeholder suggestions rotate occasionally to highlight different capabilities.

---

### Context Indicator

Above the composer, display the current learning context.

Examples:

Current Subject

Machine Learning

Current Goal

Complete Neural Networks

Referenced Documents

3 PDFs

This reassures users that the AI understands their study environment.

---

### Tool Selector

Integrated rather than separate.

Possible tools:

- Explain
- Summarize
- Quiz Generator
- Flashcards
- Study Plan
- Mind Map
- Translate
- Research
- Code Assistant
- Solve Mathematics

Changing tools modifies AI behavior without changing the workspace.

---

### Attachments

Support:

- PDF
- DOCX
- PPT
- Images
- Markdown
- Plain text

Multiple attachments are allowed.

Files appear as compact removable chips above the composer.

---

### Voice Input (Future)

Reserved placement for future conversational learning.

Should not visually compete with the primary text input.

---

### Keyboard Shortcuts

Essential shortcuts include:

Enter

Submit prompt

Shift + Enter

New line

Ctrl/Cmd + K

Open Command Palette

Ctrl/Cmd + /

Keyboard shortcut reference

Esc

Cancel current generation

Tab

Navigate suggestions

Accessibility requires all primary actions to remain keyboard accessible.

---

## States

### Idle

Clean workspace.

Subtle placeholder.

---

### Focused

Composer border receives a soft accent.

Current learning context becomes more visible.

---

### Typing

Input expands naturally.

Character count appears only for very long prompts.

---

### Processing

Send button transforms into progress indicator.

Submission cannot be duplicated accidentally.

---

### Streaming (Deferred — Phase 2+)

Input remains editable.

Users may prepare their next prompt while reading.

---

### Error

Validation messages appear inline.

Never use disruptive modal dialogs.

---

# 8. AI Response Design

## Philosophy

AI responses are not messages.

They are structured educational documents.

Every response should be readable, reusable, and convertible into long-term learning assets.

---

## Design Objectives

Responses should prioritize:

- Clarity
- Scanability
- Educational depth
- Reusability
- Progressive disclosure

Large walls of text should never appear.

---

## Response Structure

Each response is divided into logical sections.

Example:

```
Overview

Core Explanation

Key Concepts

Examples

Practice Questions

Summary

References

Suggested Next Steps
```

Only relevant sections appear for a given task.

---

## Typography

Hierarchy should distinguish:

- Section titles
- Explanations
- Supporting notes
- Lists
- Code
- Mathematical expressions
- References

Generous line spacing encourages comfortable reading.

---

## Code Blocks

Code receives dedicated containers.

Include:

- Syntax highlighting
- Copy action
- Expand
- Collapse
- Wrap toggle

Long code examples remain collapsible.

---

## Mathematics

Mathematical content should support:

- Equations
- Proofs
- Derivations
- Multi-step reasoning

Expressions should be visually separated from explanatory text.

---

## Tables

Large comparisons use responsive tables.

Support:

- Sorting (future)
- Horizontal scrolling
- Copy
- Export

Tables should remain readable on smaller devices.

---

## Images & Diagrams

Where applicable, AI may generate or reference:

- Process diagrams
- Flow charts
- Concept maps
- Visual analogies

Images should appear inline with supporting explanations.

---

## References & Citations

Sources appear at the end of responses.

Each citation clearly identifies:

- Source type
- Title
- Page reference (if applicable)

Users can quickly navigate back to original material.

---

## Expandable Sections

Long explanations are progressively disclosed.

Collapsed sections may include:

- Detailed derivation
- Advanced explanation
- Historical context
- Implementation details

Users choose the level of depth.

---

## Streaming Behavior (Deferred — Phase 2+)

**MVP (Phase 1):** Initial responses are **non-streaming** structured JSON Knowledge Blocks validated with TypeScript schemas (`zod`). Use skeleton loading states matching the Knowledge Block layout while awaiting completion.

**Future Iteration (Phase 2+):** Responses may stream progressively by section rather than character-by-character:

Preferred order:

Overview

↓

Main explanation

↓

Examples

↓

Summary

↓

Actions

This improves perceived performance and readability.

---

## Persistent Response Actions

Every response concludes with contextual actions.

Examples:

- Save to Notes
- Generate Flashcards
- Generate Quiz
- Explain Simpler
- Explain Deeper
- Translate
- Continue Learning
- Bookmark
- Share

---

# 9. AI Actions

## Purpose

Responses should become starting points for further learning.

Actions help transform information into knowledge.

---

## Core Actions

### Copy

Copy selected content or the entire response.

---

### Save as Note

Convert the response into an editable note.

Maintain links to source materials.

---

### Generate Flashcards

Extract key concepts automatically.

Users may preview cards before saving.

---

### Generate Quiz

Produce assessment questions directly from the response.

Support varying difficulty levels.

---

### Continue Conversation

Encourage deeper exploration.

Suggested follow-up prompts appear automatically.

---

### Explain Simpler

Reduce complexity.

Useful for beginners.

---

### Explain Deeper

Expand explanations.

Include advanced concepts where appropriate.

---

### Translate

Translate while preserving educational meaning.

---

### Summarize

Create concise revision notes.

---

### Create Study Plan

Integrate new concepts into the learner's planner.

Recommend revision schedule.

---

### Bookmark

Store important responses for future review.

Bookmarks remain searchable.

---

### Share

Generate shareable links or export formats.

Respect workspace permissions.

---

### Regenerate

Produce an alternative explanation.

Existing responses remain accessible through version history.

---

## Interaction Principles

Actions should:

- Appear contextually.
- Never overwhelm the interface.
- Remain secondary to learning content.
- Encourage meaningful progression.

---

# 10. Context Panel

## Purpose

The Context Panel makes AI feel continuously aware of the learner's environment.

Instead of requiring repeated prompts, users can always see what the AI currently understands.

---

## Layout

```
Current Goal

Current Subject

Uploaded Documents

Referenced Notes

Study Planner

Recent Resources

Knowledge Graph

Session Metadata

AI Memory
```

The panel updates dynamically throughout the session.

---

## Current Goal

Displays:

- Active learning objective
- Completion percentage
- Estimated remaining effort

---

## Current Subject

Shows:

- Active subject
- Related topics
- Suggested resources

---

## Uploaded Documents (Real Processing & RAG: Deferred — Phase 2+)

Displays all active resources.

Support:

- Quick preview
- Remove
- Replace
- Reorder

---

## Referenced Notes

Lists notes actively informing AI responses.

Users can quickly open or remove references.

---

## Study Planner

Displays:

- Today's tasks
- Upcoming revision
- Deadlines

AI recommendations can update the planner directly.

---

## Recent Resources

Shows recently created:

- Notes
- Flashcards
- Quizzes
- Summaries

This reinforces learning continuity.

---

## Knowledge Graph Preview (Live Graph: Deferred — Phase 2+)

Visual preview of connected concepts.

Future versions may support interactive exploration.

---

## AI Memory (Persistent Backend Memory: Deferred — Phase 2+)

Displays persistent workspace context.

Examples:

- Preferred explanation style
- Current learning level
- Active goals
- Frequently referenced subjects

Memory remains transparent and user-controlled.

---

## Session Metadata

Displays:

- Session duration
- Documents analyzed
- Knowledge assets created
- Last saved time

---

# 11. Knowledge Integration

## Philosophy

Knowledge should never remain isolated.

Every AI interaction strengthens the broader Synaptic ecosystem.

---

## Integration Points

### Notes

Responses can become structured notes.

Notes retain references back to original AI outputs.

---

### Flashcards

Key concepts convert directly into spaced repetition decks.

---

### Quizzes

Assessment material is generated from:

- Responses
- Notes
- Documents
- Flashcards

---

### Communities

Users can share curated knowledge with learning groups.

Individual AI conversations remain private unless explicitly shared.

---

### Study Rooms

Generated resources remain available during collaborative sessions.

---

### Calendar

Study plans integrate with scheduled learning sessions.

---

### Tasks

Actionable outcomes become tasks.

Examples:

Review Chapter 5.

Complete Quiz.

Revise Flashcards.

---

### Dashboard

Dashboard progress updates automatically as learners complete AI-assisted activities.

---

### Learning Analytics

Every generated resource contributes to learning insights.

Examples:

Topics mastered.

Weak concepts.

Study consistency.

Revision frequency.

---

## Integration Principle

The AI Workspace should function as the intelligence layer connecting every feature within Synaptic.

No output should exist in isolation.

---

# 12. AI Tools

## Philosophy

Tools extend AI capabilities without fragmenting the experience.

They should feel like different modes of thinking rather than separate applications.

---

## Available Tools

### Explain

Clarify concepts at varying depths.

---

### Summarize

Produce concise learning material.

---

### Quiz Generator

Generate adaptive assessments.

---

### Flashcards

Create review-ready cards.

---

### Mind Map

Organize concepts visually.

Future versions may support interactive editing.

---

### Study Plan

Generate personalized learning schedules.

---

### Code Assistant

Support:

- Programming
- Debugging
- Code explanation
- Best practices

---

### Solve Mathematics

Provide structured reasoning.

Avoid presenting only final answers.

---

### Grammar Assistant

Improve written communication.

---

### Research Assistant

Support:

- Topic exploration
- Literature review
- Source comparison
- Citation guidance

---

### Document Analyzer (Real Document Parsing & RAG: Deferred — Phase 2+)

Extract:

- Key ideas
- Definitions
- Tables
- Figures
- References
- Action items

Multiple documents can be analyzed together.

---

## Tool Selection

Users may switch tools before submitting prompts.

Tool changes influence AI behavior while preserving workspace context.

The interface should never feel like launching a separate application.

---

## Tool Discovery

Frequently used tools appear directly within the Prompt Composer.

Advanced tools remain accessible through an expandable picker.

This keeps the interface approachable for new users while remaining powerful for experienced learners.

---

**End of Part 2 (Sections 7–12)**

The next part will cover:

- 13. File & Document Experience
- 14. Multi-Session Experience
- 15. Visual Design
- 16. Responsive Design
- 17. Accessibility
- 18. Motion

---

# 13. File & Document Experience (Deferred — Phase 2+)

> **Scope Note:** Real file uploads (Supabase Storage), PDF/DOCX/PPT parsing, OCR, chunking, indexing, citations, and RAG are **Deferred — Phase 2+**. MVP includes local/mock UI placeholders only.

## Purpose

Educational AI is significantly more valuable when it understands the learner's own materials.

The File & Document Experience transforms uploaded resources into active knowledge sources rather than passive attachments.

Documents should become living parts of the workspace that AI can continuously reference, analyze, compare, and build upon.

---

## Design Objectives

The document experience should:

- Make uploading effortless.
- Handle multiple documents simultaneously.
- Preserve document context throughout the session.
- Enable document-specific interactions.
- Support large academic resources.
- Encourage learners to build a personal knowledge base.

---

## Supported Formats

Primary formats:

- PDF
- DOCX
- PPT / PPTX
- Markdown
- Plain Text
- Images (OCR) (Deferred — Phase 2+)
- Future: EPUB

Unsupported files should receive clear guidance with recommended alternatives.

---

## Upload Methods

Users may upload documents through:

- Drag & Drop
- File Picker
- Paste from Clipboard
- Import from Notes
- Import from Knowledge Library
- Future Cloud Integrations

The upload interaction should feel lightweight and immediate.

---

## Upload States

### Idle

Dropzone remains subtle until interaction begins.

---

### Drag Active

Workspace softly highlights valid drop regions.

Avoid excessive animations.

---

### Uploading

Display:

- File name
- Upload progress
- Estimated remaining time
- Cancel option

---

### Processing

After upload:

The AI indexes content.

Examples:

Reading document...

Extracting headings...

Understanding tables...

Building references...

Processing should feel informative rather than technical.

---

### Completed

Documents become active context sources.

They appear inside:

- Context Panel
- Prompt Composer
- Knowledge Sources

---

## Document Preview

Selecting a document opens an integrated preview.

Capabilities:

- Scroll
- Zoom
- Search
- Page navigation
- Highlight references
- Copy text

The preview should never replace the AI Workspace.

Instead, it complements it.

---

## Referencing Documents

Users may ask:

"Summarize this paper."

"Compare Chapter 2 and Chapter 5."

"Explain Figure 7."

"What are the key conclusions?"

The AI should visibly indicate which document is currently being referenced.

---

## Multiple Documents

Support simultaneous analysis.

Examples:

Lecture Notes

+

Research Paper

+

Textbook Chapter

+

Previous Notes

AI should synthesize across sources rather than treating each independently.

---

## Citations

Every AI response referencing uploaded content should identify:

- Document name
- Section
- Page number (where applicable)

Users should always understand the origin of information.

---

## File Management

Users can:

- Rename
- Remove
- Replace
- Reorder
- Pin frequently used documents
- Group documents by subject

The workspace should encourage organized study rather than attachment accumulation.

---

# 14. Multi-Session Experience

## Philosophy

Learning is continuous.

Sessions should represent ongoing study topics rather than disposable conversations.

The workspace should preserve context across days, weeks, and months.

---

## Session Organization

Sessions are grouped by learning purpose.

Examples:

Operating Systems Revision

Machine Learning Research

UPSC Polity

System Design Interview Prep

Rather than displaying timestamps first, emphasize academic intent.

---

## Session Card

Each session summarizes:

- Title
- Subject
- Last activity
- Learning goal
- Generated resources
- Completion progress

This helps users quickly resume meaningful work.

---

## Folder Organization

Users may organize sessions into folders.

Examples:

Semester 5

Placement Preparation

Research

NEET Biology

Projects

Folders should remain optional.

---

## Pinned Sessions

Important sessions remain permanently accessible.

Examples:

Final Exam Revision

Capstone Project

Current Certification

Pinned sessions appear above chronological history.

---

## Recent Sessions

Recent work appears below pinned items.

Display:

- Last accessed
- Subject
- Progress indicator

Avoid overwhelming users with lengthy histories.

---

## Search

Support searching across:

- Session titles
- Prompts
- Generated notes
- Documents
- Flashcards
- Quizzes
- Bookmarks

Search should return learning assets, not only conversations.

---

## Filtering

Users may filter sessions by:

- Subject
- Date
- Resource type
- Goal
- Status
- Favorites

Filtering supports long-term organization.

---

## Archive

Completed learning sessions move to Archive.

Archived sessions remain searchable.

Nothing is permanently hidden.

---

## Deletion

Deleting a session requires confirmation.

Users should understand what associated resources will be removed and which will remain.

---

## Resume Experience

Resuming a session restores:

- Documents
- Notes
- Context
- Goals
- AI Memory
- Previous outputs

Users should feel as though they never left.

---

# 15. Visual Design

## Philosophy

The AI Workspace should resemble a premium productivity environment rather than a messaging platform.

Visual hierarchy should prioritize thinking, reading, and learning.

Every surface should communicate calmness and focus.

---

## Surface Hierarchy

Primary Surface

Thinking Workspace

Secondary Surface

Learning Navigator

Context Panel

Composer

Tertiary Surface

Menus

Dialogs

Tooltips

Dropdowns

Supporting surfaces should never compete with learning content.

---

## Visual Rhythm

Content should breathe.

Generous whitespace separates ideas.

Avoid dense layouts.

The interface should encourage long reading sessions without fatigue.

---

## Typography

Hierarchy:

Display

Section Titles

Subheadings

Body

Supporting Text

Metadata

Code

Typography should guide attention naturally.

---

## Cards

Cards represent:

- Generated resources
- Session summaries
- Documents
- Knowledge assets
- AI tools

Cards should remain visually lightweight.

Avoid excessive elevation.

---

## Knowledge Blocks

Knowledge Blocks replace traditional chat bubbles.

Characteristics:

- Full-width reading area
- Minimal chrome
- Clear hierarchy
- Expandable sections
- Embedded actions

This reinforces Synaptic's identity as a Learning Operating System.

---

## Accent Color Usage

Accent colors indicate:

- Active focus
- Learning progress
- Selected tools
- Interactive controls

Never use accent colors decoratively.

---

## Icons

Icons communicate function.

They should remain:

- Minimal
- Consistent
- Recognizable

Avoid decorative iconography.

---

## Borders

Soft borders define structure.

Avoid heavy outlines.

---

## Shadows

Use subtle elevation.

Depth should communicate hierarchy rather than decoration.

---

## Visual Consistency

Every element should appear as though it belongs to a single cohesive design language.

The workspace should feel timeless rather than trend-driven.

---

# 16. Responsive Design

## Philosophy

The learning experience should remain consistent regardless of device.

The interface adapts by reorganizing information rather than removing functionality.

---

## Desktop

Three-panel layout.

Learning Navigator

Thinking Workspace

Context Panel

Optimal for long study sessions.

---

## Laptop

Maintain three-panel layout.

Reduce Context Panel width.

Allow optional panel collapse.

---

## Tablet

Learning Navigator becomes collapsible.

Context Panel appears as a slide-over drawer.

Prompt Composer remains docked.

Support touch-first interactions.

---

## Mobile

Single-column layout.

Structure:

Header

↓

Thinking Workspace

↓

Prompt Composer

Navigation, Context, and Tools become bottom sheets or slide-over panels.

Reading remains the priority.

---

## Responsive Principles

Content before controls.

Reading before navigation.

Actions remain accessible without clutter.

Large responses should remain comfortable on every screen size.

---

# 17. Accessibility

## Philosophy

Every learner should be able to use Synaptic effectively regardless of ability or preferred interaction method.

Accessibility is a core product requirement, not an enhancement.

---

## Keyboard Navigation

Support complete keyboard operation.

Essential shortcuts include:

- Navigate panels
- Open search
- Submit prompt
- Focus composer
- Open command palette
- Move between responses

No interaction should require a mouse.

---

## Focus States

Focused elements receive clear visual indication.

Focus styling should remain subtle but unmistakable.

---

## Screen Readers

Provide semantic structure for:

- Headings
- Lists
- Tables
- Buttons
- Forms
- Dialogs
- Toolbars

Reading order should follow visual hierarchy.

---

## Contrast

Maintain accessible contrast ratios across:

- Text
- Borders
- Interactive elements
- Icons

Avoid relying solely on color to communicate meaning.

---

## Touch Targets

Interactive controls should remain comfortably tappable.

Spacing prevents accidental activation.

---

## Reduced Motion

Respect operating system preferences.

Replace animations with simple fades where appropriate.

---

## ARIA Considerations

Support:

- Live regions for streaming responses (Deferred — Phase 2+)
- Labels for controls
- Landmark navigation
- Status announcements

Accessibility should be integrated into every interaction pattern.

---

# 18. Motion

## Philosophy

Motion should communicate system status, reinforce hierarchy, and maintain continuity.

Animations should never distract from learning.

The overall feeling should resemble Linear, Apple, or Figma rather than consumer social applications.

---

## Response Streaming (Deferred — Phase 2+)

Responses appear section-by-section.

Avoid character-by-character typing.

Knowledge should feel progressively revealed.

---

## Panel Animations

Context Panel

Slide gently.

Learning Navigator

Collapse smoothly.

Tool drawers

Fade and slide.

---

## Upload Motion (Deferred — Phase 2+)

Document uploads should progress through:

Upload

↓

Processing

↓

Indexed

↓

Ready

Each stage provides reassuring feedback.

---

## Loading States

Use skeleton layouts instead of spinners whenever possible.

Skeletons should approximate final content.

---

## AI Thinking

A subtle thinking indicator communicates active processing.

Avoid playful typing bubbles.

The animation should reinforce professionalism.

---

## Success States

Successful actions receive lightweight confirmation.

Examples:

Saved to Notes

Flashcards Created

Quiz Generated

Feedback should disappear automatically without interrupting flow.

---

## Transition Principles

Transitions should be:

- Short
- Consistent
- Purposeful
- Calm

Motion should support orientation rather than decoration.

---

**End of Part 3 (Sections 13–18)**

The final part will include:

- **19. Microinteractions**
- **20. Wireframes**
- **21. User Scroll / Task Flow**
- **22. Design Review**
- **23. Future Evolution**
- **24–27. Approved Refinement Sections**

---

# 19. Microinteractions

## Philosophy

Microinteractions should make the AI Workspace feel responsive, intelligent, and calm.

They should reinforce confidence without becoming decorative.

Every interaction should communicate one of four things:

- The system understood the user.
- The system is processing.
- The system completed an action.
- The user remains in control.

---

## Hover States

Interactive elements respond subtly.

Examples:

- Cards slightly elevate.
- Buttons receive soft emphasis.
- Knowledge Blocks reveal contextual actions.
- References highlight on hover.

Never rely on dramatic movement.

---

## Selection States

Selected resources should feel persistent.

Examples:

- Active session
- Selected document
- Active tool
- Bookmarked response

Selection should remain visible without overwhelming surrounding content.

---

## Copy Feedback

When users copy content:

✓ Copied to Clipboard

Confirmation appears briefly and disappears automatically.

---

## Save Feedback

Saving Notes, Flashcards, or Quizzes should feel immediate.

Examples:

✓ Saved to Notes

✓ Flashcards Created

✓ Added to Planner

Never interrupt the workflow with modal dialogs.

---

## Attachment Feedback

While dragging documents:

Drop target gently highlights.

After upload:

File smoothly transitions into the Context Panel.

---

## Prompt Submission

Upon submission:

- Composer clears gracefully.
- Response area prepares skeleton layout.
- Learning context remains visible.

The interface should communicate progress immediately.

---

## Keyboard Navigation

Keyboard focus moves predictably.

Tab order follows visual hierarchy.

Focused actions remain clearly visible.

---

## Context Updates

Whenever AI references new documents or notes:

The Context Panel updates smoothly.

Changes should never feel abrupt.

---

# 20. Wireframes

## Desktop Layout

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│ Workspace Header                                                     Search     Profile      │
├─────────────────┬──────────────────────────────────────────────┬────────────────────────────┤
│ Learning        │                                              │ Learning Context           │
│ Navigator       │                                              │                            │
│                 │ Knowledge Blocks                             │ Current Goal              │
│ New Workspace   │                                              │ Current Subject           │
│                 │                                              │ Uploaded Documents        │
│ Subjects        │                                              │ Notes                    │
│                 │                                              │ Planner                  │
│ Sessions        │                                              │ AI Memory                │
│                 │                                              │ Knowledge Graph          │
│ Collections     │                                              │ Session Metadata         │
│                 │                                              │                            │
│ Search          │                                              │                            │
│                 │                                              │                            │
│─────────────────│──────────────────────────────────────────────│────────────────────────────│
│                 │ Prompt Composer                                                Send        │
└─────────────────┴──────────────────────────────────────────────┴────────────────────────────┘
```

---

## Tablet Layout

```
┌───────────────────────────────────────────────────────────────┐
│ Header                                      Search  Profile   │
├───────────────────────────────────────────────────────────────┤
│                                               │               │
│ Thinking Workspace                            │ Context Panel │
│                                               │ (Drawer)      │
│                                               │               │
├───────────────────────────────────────────────┴───────────────┤
│ Prompt Composer                                              │
└───────────────────────────────────────────────────────────────┘
```

Navigation becomes collapsible.

Context Panel becomes slide-over.

---

## Mobile Layout

```
┌───────────────────────────────┐
│ Header                        │
├───────────────────────────────┤
│                               │
│ Knowledge Blocks              │
│                               │
│                               │
│                               │
├───────────────────────────────┤
│ Prompt Composer               │
├───────────────────────────────┤
│ Bottom Navigation             │
└───────────────────────────────┘
```

Context Panel and Navigation become bottom sheets.

Reading remains uninterrupted.

---

# 21. User Task Flow

## Opening the Workspace

### User Thinks

"I want to continue studying."

### User Feels

Calm.

The workspace already understands today's learning goals.

### User Learns

Current progress.

Recent resources.

Suggested continuation.

---

## Asking the First Question

### User Thinks

"I don't need to explain everything again."

### User Feels

The AI already knows the current subject.

### User Learns

Relevant, contextual explanations.

---

## Reading AI Output

### User Thinks

"This feels like well-organized study material."

### User Feels

Focused.

Not overwhelmed.

### User Learns

Core concepts.

Examples.

Practice opportunities.

---

## Creating Study Material

### User Thinks

"I can immediately revise this later."

### User Feels

Productive.

### User Learns

Flashcards.

Quiz.

Notes.

Study plan.

---

## Saving Knowledge

### User Thinks

"My work won't disappear."

### User Feels

Confident.

### User Learns

Everything becomes part of a permanent learning system.

---

## Returning Later

### User Thinks

"I can continue exactly where I stopped."

### User Feels

Continuity.

Momentum.

### User Learns

Recommended next actions.

Weak topics.

Suggested revision.

---

# 22. Design Review

## Strengths

The AI Workspace:

- Feels distinct from generic AI chat applications.
- Prioritizes learning rather than conversation.
- Produces reusable educational assets.
- Integrates deeply across Synaptic.
- Encourages continuous learning.
- Supports long study sessions comfortably.
- Scales naturally as new AI capabilities emerge.

---

## Potential Weaknesses

Without careful implementation:

- Too many actions could overwhelm beginners.
- Context Panel could become crowded.
- Large responses may feel intimidating.
- Excessive AI features could reduce discoverability.

---

## Mitigation Strategies

- Progressive disclosure.
- Intelligent defaults.
- Context-aware recommendations.
- Clean typography.
- Consistent spacing.
- Minimal visual chrome.

---

## Enterprise Readiness

The architecture supports:

- Institutional deployments.
- Classroom environments.
- Research workflows.
- Team collaboration.
- Enterprise AI policies.
- Multiple AI providers.

No architectural redesign should be required.

---

## Educational Value

Unlike general AI assistants, Synaptic continuously transforms interactions into long-term learning progress.

Learning assets accumulate over time.

Knowledge becomes structured.

Revision becomes easier.

Academic momentum increases naturally.

---

## UX Risks

Areas requiring ongoing validation:

- Long-term discoverability.
- Mobile workflows.
- AI transparency.
- Session organization.
- Information density.

Regular usability testing should guide future refinements.

---

# 23. Future Evolution

The architecture should evolve without redesign.

Future capabilities include:

---

## Multiple AI Models

Users choose specialized models for:

- Programming
- Mathematics
- Writing
- Medicine
- Research

---

## Collaborative AI

Study groups interact with shared AI workspaces.

AI understands group context.

---

## Voice Conversations (Deferred — Phase 2+)

Natural spoken learning.

Voice explanations.

Hands-free revision.

---

## Canvas Mode

Infinite workspace.

Mind mapping.

Visual learning.

Diagram generation.

---

## Knowledge Graph (Deferred — Phase 2+)

Interactive graph connecting:

Notes.

Documents.

Flashcards.

Quizzes.

AI explanations.

Concepts.

---

## Research Mode

Academic workflows.

Citation exploration.

Literature comparison.

Evidence mapping.

---

## Agent Workflows

Long-running AI tasks.

Examples:

Review my semester notes.

Generate weekly quizzes.

Monitor weak topics.

Prepare revision schedule.

---

## Institutional AI

Universities may provide:

Course-aware AI.

Department resources.

Private knowledge bases.

Faculty materials.

---

## Offline AI

Future support for local models.

Learning remains available with limited connectivity.

---

## Long-Term Vision

The AI Workspace should become the learner's permanent academic thinking environment.

Students should feel that every study session strengthens an evolving body of knowledge rather than producing disposable conversations.

---

# Appendix A

# 24. Empty State Experience (Refinement)

## Philosophy

The first impression should resemble opening a thoughtfully prepared study desk rather than an empty messaging interface.

The workspace should immediately reinforce continuity, focus, and educational intent.

---

## Dynamic Welcome

Rather than saying:

"How can I help?"

Use context-aware greetings such as:

- Continue learning Operating Systems.
- Ready for today's Biology revision?
- Let's make progress on your Machine Learning course.

---

## Personalized Context

Display:

Current Subject

Current Goal

Today's Progress

Recent Study Time

Upcoming Revision

This makes the workspace feel alive before the first prompt.

---

## Guided Actions

Offer lightweight action cards:

- Explain a Concept
- Analyze Documents
- Generate Flashcards
- Create Quiz
- Continue Previous Session
- Build Study Plan

These encourage meaningful entry points.

---

## Evolution Over Time

The Empty State adapts:

First Visit

Educational guidance.

Returning User

Resume recommendations.

Experienced Learner

Personalized insights and shortcuts.

---

# Appendix B

# 25. Structured AI Response Design (Knowledge Blocks)

## Philosophy

Responses should resemble premium educational content rather than chat messages.

Knowledge should be modular.

---

## Knowledge Blocks

Possible sections include:

- Overview
- Core Explanation
- Key Concepts
- Examples
- Visual Analogy
- Formulae
- Code
- Practice Questions
- Summary
- References
- Next Steps

Only relevant blocks appear.

---

## Progressive Disclosure

Long responses remain approachable.

Advanced sections stay collapsed until expanded.

Examples:

Show Mathematical Proof

Show Advanced Details

Show Historical Context

---

## Educational Callouts

Use dedicated blocks for:

Definition

Exam Tip

Memory Trick

Warning

Insight

Real-World Application

---

## Contextual Actions

Actions appear beside relevant blocks.

Examples:

Generate Flashcards

Save as Note

Create Quiz

Explain Further

This keeps actions contextual rather than repetitive.

---

# Appendix C

# 26. Workspace Memory & Session Resume

## Philosophy

Learning should continue across sessions without friction.

AI remembers learning context rather than conversation history.

---

## Persistent Memory (Deferred — Phase 2+)

> **Scope Note:** Cross-session backend-persisted AI memory (`Supabase` + `FastAPI`) is **Deferred — Phase 2+**. MVP uses temporary local state (`Zustand` + `localStorage`).

Workspace remembers:

Current subject

Learning goals

Referenced notes

Uploaded documents

Generated resources

Bookmarks

Planner connections

Recent insights

---

## Resume Experience

Returning users see:

Session title

Progress

Resources created

Suggested continuation

Rather than reopening a transcript, users resume an academic workflow.

---

## Intelligent Continuation

Suggested actions include:

Continue Chapter 4

Review weak topics

Generate revision questions

Resume quiz

Explore related concepts

---

## Cross-Session Awareness

AI may reference previous work transparently.

Examples:

"This builds on last week's Networking session."

"You previously struggled with recursion."

Users always retain control over persistent memory.

---

# Appendix D

# 27. AI Confidence, Sources & Provenance

## Philosophy

Educational AI must be transparent.

Trust comes from showing confidence, sources, and reasoning—not from appearing infallible.

---

## Confidence Indicators

Responses may include subtle indicators:

High Confidence

Moderate Confidence

Needs Verification

These indicators remain unobtrusive.

---

## Source Attribution

Whenever possible, identify:

- Uploaded documents
- User notes
- Academic references
- Textbooks
- Research papers
- Trusted educational sources

---

## Provenance Panel

Optional expandable section displaying:

Referenced documents

Pages

Supporting excerpts

Generation timestamp

Applied tools

Reasoning context

This information stays hidden by default to preserve reading flow.

---

## Educational Transparency

Clearly distinguish between:

- User-provided content
- AI synthesis
- External references

Generated outputs should explain their origin.

Examples:

Generated from three uploaded lecture notes.

Quiz created using today's revision material.

Flashcards extracted from saved notes.

---

## Trust by Design

The AI Workspace should consistently reinforce:

- Accuracy
- Transparency
- Educational integrity
- User control

Rather than presenting every response as authoritative, Synaptic encourages learners to verify, explore, and build understanding through connected knowledge.

---

# Appendix E

# 28. Architectural Alignment & MVP Scope Matrix

This section records the approved phased implementation boundary so frontend MVP work stays focused and aligned with Decisions #002–#008 (`08_DECISIONS_LOG.md`).

| Capability | Phase | Approved MVP Implementation |
| --- | --- | --- |
| Route & Shell | **MVP** | `/ai-chat`, dedicated 3-panel layout without global `AppShell` sidebar; clear navigation back to Dashboard. |
| Visual System | **MVP** | Geist + Geist Mono, neutral monochrome OKLCH tokens (`globals.css`), `system` default theme (light & dark), Dashboard visual language. |
| Sessions | **MVP** | Create, switch, rename, delete, pin/archive sessions using **Zustand** + temporary `localStorage` persistence. |
| AI Responses | **MVP** | **Structured JSON Knowledge Blocks** validated with TypeScript schemas (`zod`), Markdown rendering, **non-streaming** initial responses. |
| AI Provider Layer | **MVP** | Provider-independent adapter with **Gemini** (`@google/genai`, `gemini-3.5-flash-lite`) via Next.js server-side `POST /api/chat`. Isolated for later FastAPI migration. |
| Prompt Composer | **MVP** | Multi-line composition, keyboard shortcuts (`Enter` / `Shift+Enter`), async loading state tied to real request lifecycle, tool selector. |
| Response Actions | **MVP** | Copy, explain simpler/deeper, regenerate, bookmark/local save actions operating on local state. |
| Tool Selection | **MVP** | Local/mock tool mode switching (adjusting prompt mode/instructions and UI indicator). |
| Context Panel | **MVP** | Local/mock state for active subject, learning goal, session metadata, and placeholder slots for deferred integrations. |
| Responsive Layouts | **MVP** | Desktop 3-panel; tablet/mobile collapsible navigation and drawer/bottom-sheet Context Panel. |
| Streaming Responses | **Deferred** | Section-level streaming added in a later iteration after non-streaming Knowledge Blocks stabilize. |
| Document Processing & RAG | **Deferred** | Real file uploads (Supabase Storage), PDF parsing, DOCX/PPT extraction, OCR, chunking, indexing, citations, and RAG. |
| Persistent AI Memory | **Deferred** | Backend-persisted cross-session memory (`Supabase` + `FastAPI`). |
| Live Knowledge Graph | **Deferred** | Interactive graph visualization and backend concept linking. |
| Collaboration | **Deferred** | Shared team/study-room AI workspaces and real-time sync. |
| Voice Input / Output | **Deferred** | Spoken conversations and hands-free revision. |
| Multi-Provider Expansion | **Deferred** | Adding Groq and additional specialized providers behind the adapter interface. |
| Database Tables & Persistence | **Deferred** | `04_DATABASE_SCHEMA.md` deduplication and AI-specific Supabase tables deferred to backend phase. |

---

# End of AI Workspace Product Design Specification

**Version:** 1.1  
**Status:** Approved for Frontend MVP Implementation  
**Document Owner:** Product Design  
**Platform:** Synaptic – Learning Operating System

This specification serves as the authoritative design reference for implementing the AI Workspace and should be followed as the UX contract for frontend development.
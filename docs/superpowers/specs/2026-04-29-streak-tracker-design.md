# Streak Tracker — Design Spec
**Date:** 2026-04-29
**Status:** Approved

---

## Overview

A personal habit-streak tracking web app. Users add tasks, mark them done daily, and track how many consecutive days they've maintained each habit. Multi-user via Google authentication. Hosted on Netlify, backed by Supabase.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Frontend | React + Vite |
| Styling | Tailwind CSS (custom neon dark theme) |
| Database + Auth | Supabase (PostgreSQL + Google OAuth) |
| Drag-to-reorder | @dnd-kit |
| Confetti | canvas-confetti |
| Hosting | Netlify (static deploy) |

---

## Architecture: Single-Page App with Modals

All functionality lives on one page. Task detail views, calendar, stats, and forms open as modals/bottom-sheet drawers. No client-side routing needed. Chosen for simplicity and frictionless daily use on both mobile and desktop.

---

## Database Schema

### `tasks`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| user_id | uuid FK → auth.users | |
| name | text | |
| emoji | text | |
| category | text | nullable |
| position | int | for drag-to-reorder ordering |
| freeze_tokens | int | default 0, max 3 |
| created_at | date | streak start boundary — no completions before this date count |

### `completions`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| task_id | uuid FK → tasks | |
| user_id | uuid FK → auth.users | |
| completed_on | date | date only, no time |
| note | text | nullable, optional daily note |

Unique constraint: `(task_id, completed_on)` — one completion per task per day.

### `milestones`
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| task_id | uuid FK → tasks | |
| user_id | uuid FK → auth.users | |
| streak_length | int | threshold that was hit (7, 14, 30, 60, 100, 200, 365) |
| achieved_on | date | |

Unique constraint: `(task_id, streak_length)` — each milestone fires once per task.

### Row Level Security
All tables: `user_id = auth.uid()`. Users can only read and write their own rows.

---

## Streak Logic (client-side)

1. Fetch all `completions` for a task, sorted by date descending.
2. **Current streak:** walk backward from today. A day counts if a completion exists for it. Stop at the first gap.
   - Grace rule: if today has no completion but yesterday does, the streak is still considered alive (user hasn't checked in yet today).
   - A streak freeze completion (`note = "streak freeze used"`) counts as a normal completion.
3. **Streak broken:** if neither today nor yesterday has a completion, streak = 0. Derive `longest_streak` and `attempt_count` by scanning full completion history for contiguous runs.
4. **New task:** streak starts from first completion date. No backdating. No effect on other tasks.
5. **Attempt count:** number of distinct contiguous runs in the task's completion history (each run that has ended = one attempt; current active run doesn't count as a new attempt yet).

---

## Component Tree

```
App
├── AuthGate                  — full-screen Google login (unauthenticated state)
└── Dashboard                 — main view (authenticated)
    ├── Header                — logo, current date, user avatar, + button
    ├── HeroProgress          — "X / Y done today" + animated progress bar
    ├── WeeklySummary         — Mon–Sun grid for all tasks (collapsible)
    ├── CategoryFilter        — pill buttons: All + each category
    ├── TaskList              — draggable list
    │   └── TaskRow           — emoji, name, streak count, 7-day mini dots, Done button
    └── Modals
        ├── TaskDetailModal
        │   ├── CalendarHeatmap   — yearly grid
        │   ├── StatsPanel        — current streak, longest, completions, %, attempts
        │   ├── NoteHistory       — dated list of notes
        │   └── FreezeTokens      — token count + use freeze button
        ├── AddTaskModal          — name, emoji picker, category
        ├── EditTaskModal         — same fields + delete
        └── MilestoneModal        — confetti + badge (auto-triggered)
```

---

## Feature Specifications

### Daily Check-in
- Tap **Done** on a TaskRow to mark today complete.
- Row immediately glows neon green; streak counter increments.
- Optional note prompt slides up — tap Skip or outside to dismiss.
- After saving, milestone check fires: if new streak hits a threshold, MilestoneModal shows.
- Done button becomes a checkmark for the rest of the day; cannot mark done twice (unique constraint).

### Broken Streak State
- On app load each day, streak logic runs for all tasks.
- If a task has neither today nor yesterday completed: row dims, streak resets to 0, shows "💀 0" and "Best: X days · N attempts".
- Previously completed tasks that break show a subtle orange border.

### Calendar Heatmap
- 52-week × 7-day grid (full year), weeks as columns.
- Completed days: neon green cell with three glow levels based on streak length at that point — dim (1–7 days), medium (8–29 days), bright (30+ days).
- Missed days: dark empty cell (`#1a1a1a`).
- Days before `task.created_at`: invisible (no cell rendered).
- Tap/hover a cell: tooltip shows date + note (if any).

### Stats Panel (inside TaskDetailModal)
- Current streak (days)
- Longest streak ever (days)
- Total completions (count)
- Completion rate % (completions ÷ days since created_at)
- Number of attempts (distinct contiguous runs)

### Daily Notes
- Optional short text attached to a completion.
- Prompted after tapping Done — skippable.
- Viewable in NoteHistory (reverse chronological list) and as tooltip on calendar cells.

### Task Categories
- User-defined text label per task (set in AddTask/EditTask).
- Auto-assigned colour from a fixed neon palette: green, cyan, purple, orange, pink (assigned by index of category in user's category list).
- CategoryFilter pill bar above TaskList — "All" default, tap a category to filter.
- Category colour shown as a small dot on each TaskRow.

### Milestone Celebrations
- Thresholds: 7, 14, 30, 60, 100, 200, 365 days.
- Fires immediately after a markDone call pushes streak to a threshold.
- Saves a row to `milestones` table (deduped by unique constraint).
- MilestoneModal: full-screen confetti burst (canvas-confetti) + milestone badge + streak count.
- Each threshold fires only once per task, ever.

### Drag to Reorder
- Desktop: drag handle (⠿) visible on hover on each TaskRow.
- Mobile: long-press activates drag.
- On drop: `position` values updated for affected tasks in Supabase.
- Implemented with `@dnd-kit/core` + `@dnd-kit/sortable`.

### Streak Freeze
- Earn 1 token at each multiple of 7 in the current streak (day 7, 14, 21, …), checked on each markDone call.
- Max 3 tokens banked at once.
- Use a token inside TaskDetailModal → inserts a completion for yesterday with `note = "streak freeze used"`.
- Only available if yesterday is the gap that broke the streak (cannot freeze arbitrary past days).
- Token count shown on TaskRow as a small ice icon when > 0.

### Weekly Summary
- Collapsible section below HeroProgress.
- Mon–Sun columns, one row per task.
- Each cell: filled neon green (completed) or empty dark (missed/future).
- Shows current week only.

---

## UI Design

### Neon Dark Theme
| Token | Value |
|---|---|
| Background | `#0a0a0a` |
| Surface | `#111111` |
| Surface raised | `#1a1a1a` |
| Primary accent | `#00ffa3` |
| Primary glow | `box-shadow: 0 0 10px #00ffa3` |
| Danger / broken | `#ff6b35` |
| Text primary | `#e2e8f0` |
| Text muted | `#555555` |
| Font | Inter |

### Responsive Behaviour
- **Mobile (< 640px):** full-width rows, min 48px tap targets, modals as bottom sheets (slide up from bottom), long-press for drag.
- **Desktop:** content max-width `680px` centered, modals as centered overlays with `backdrop-blur`, drag handles visible on hover.

### Auth Screen
- Full-screen dark page, app name + tagline centered.
- Single "Continue with Google" button (Google branding guidelines compliant).
- After OAuth callback, redirect to dashboard.

---

## Project Structure

```
src/
  components/
    Header.jsx
    HeroProgress.jsx
    TaskList.jsx
    TaskRow.jsx
    WeeklySummary.jsx
    CategoryFilter.jsx
    modals/
      TaskDetailModal.jsx
      AddTaskModal.jsx
      EditTaskModal.jsx
      MilestoneModal.jsx
    CalendarHeatmap.jsx
    StatsPanel.jsx
    NoteHistory.jsx
    FreezeTokens.jsx
  lib/
    supabase.js         — Supabase client initialisation
    streakLogic.js      — all streak calculation functions (pure, testable)
    dateUtils.js        — date helpers (today's date, day diff, etc.)
  hooks/
    useAuth.js          — session state, Google login/logout
    useTasks.js         — CRUD for tasks, realtime subscription
    useCompletions.js   — fetch completions, markDone, streak freeze
  App.jsx               — AuthGate wrapper + Dashboard render
  main.jsx
  index.css             — Tailwind directives + custom glow utilities
tailwind.config.js      — custom neon colour tokens
```

---

## Netlify Deployment

- Build command: `npm run build` → output: `dist/`
- `netlify.toml`:
  ```toml
  [[redirects]]
    from = "/*"
    to = "/index.html"
    status = 200
  ```
- Environment variables (set in Netlify dashboard):
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_ANON_KEY`
- Supabase Google OAuth: add Netlify production URL as allowed redirect URL in Supabase Auth settings.
- `.superpowers/` added to `.gitignore`.

---

## Out of Scope

- Push notifications / reminders
- Public profiles or social sharing
- Offline mode / service worker
- Data export/import
- Dark/light mode toggle (dark only)

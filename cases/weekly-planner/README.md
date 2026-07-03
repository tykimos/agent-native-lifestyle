# Weekly Family Planner — 우리 가족 주간 시간표

> A shared schedule grid you grow by talking, not by tapping cells.

<!-- Screenshot pending — this case is described from a live build; drop a demo.gif here to make the shift land. -->

## Lifestyle Shift
**Before:** the family calendar lived across a paper timetable, a couple of phone calendar apps, and messages ("민준 has English on Thursdays now"). Adding one class meant opening an app, finding the right day, tapping a cell, setting a time, saving — for every change, on every device.
**After:** one weekly grid — **time (rows) × day (columns)**, color‑coded per family member — that you edit by talking. "민준 Thursday 7pm English" becomes a proposed cell you glance at and approve. This is the canonical ANA example: the dashboard is the schedule, and conversation is the input method.

## ANA
An agent‑native agent whose dashboard is a **Toss‑style weekly schedule grid**. Each family member has a color; each entry is a block placed at (day, time slot) with a title and owner. A coding agent is the runtime — it reads the current grid, interprets natural‑language requests, places or moves blocks, and resolves conflicts, keeping one versioned source of truth that every phone mirrors.

## Watch
- A clean **time × day** grid, Monday→Sunday across, morning→evening down.
- Blocks color‑coded by family member (e.g. 민준 blue, 지우 green, parents grey).
- At a glance: who is busy when, overlaps highlighted, free evenings visible.

## Converse
- *"민준 Thursday 7pm English."* → proposes a Thu 19:00 block for 민준.
- *"Move 지우's piano from Monday to Wednesday."*
- *"Nobody Friday night — keep it free for family dinner."*
- *"Add a 'this week' summary row at the top."* ← evolves the app itself, no deploy.

## Agentic Loop
The agent doesn't just store what you say — it **judges** (does this clash with an existing block? whose color? recurring or one‑off?), **executes** (places, moves, or splits blocks and updates the grid), and **improves** (adds rows, summaries, or rules when asked). Every change lands as a **before/after proposal** you approve; state is versioned and all devices sync.

## Result
- Editing the family week drops from app‑tapping to one spoken sentence.
- Conflicts surface *before* they're saved, not after two kids double‑book Thursday.
- One grid replaces scattered calendars — and it reshapes itself (new rows, summaries) by asking, not by shipping.

---
Built with [ANA](https://github.com/tykimos/agent-native-agent) · part of [ANL](https://github.com/tykimos/agent-native-lifestyle)

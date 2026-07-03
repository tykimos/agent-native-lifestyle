# Autonomous Scientist — 자율 연구 콘솔

> An ML research console you watch while the agent competes, submits, and reflects.

<!-- Screenshot pending — this case is described from a live build; drop a demo.gif here to make the shift land. -->

## Lifestyle Shift
**Before:** running data‑science competitions meant living in notebooks and terminals — pull the data, train a model, submit, check the leaderboard, note the score, tweak, repeat. Progress lived in your head and scattered files; there was no single place that showed what was in flight and how it was trending.
**After:** one **research console** you keep open and glance at. The agent picks up tasks, trains models, submits, reads the leaderboard, and writes each score back onto a timeline. You supervise a research program instead of hand‑running every iteration. Described honestly: this is an **agent‑operated research console**, not an autonomous lab — the agent does the loop, you set direction and approve.

## ANA
An agent‑native agent whose dashboard is a **research console** with four tracks — **Competitions**, **Tasks**, **Research**, and **Trends**. Each competition card carries a `scoreHistory` timeline; tasks hold quantitative targets; research and trends capture what's being explored and what's moving in the field. A coding agent is the runtime — it reads the console, runs the modeling work, submits, and reflects results back as timeline points.

## Watch
- **Competitions:** cards per contest with current score, rank, and a `scoreHistory` sparkline over time.
- **Tasks:** concrete quantitative goals and their status.
- **Research / Trends:** what the agent is exploring and notable shifts in the field.
- At a glance: what's running, what improved since yesterday, where a score stalled.

## Converse
- *"Enter this competition and get a first baseline submitted."*
- *"Why did last night's score drop — what changed?"*
- *"Focus on the top task; push the leaderboard rank."*
- *"Add a rank‑over‑time chart next to score."* ← evolves the console itself, no deploy.

## Agentic Loop
The agent runs the full research loop: it **judges** (which task to advance, whether a run is worth submitting, why a score moved), **executes** (trains models, makes submissions, records the leaderboard result), and **improves** (reflects each score onto the timeline and adjusts the next attempt, or reshapes the console when asked). Runs and results are versioned; submissions happen under your direction and approval.

## Result
- Competition iterations run without hand‑driving every train‑submit‑check cycle.
- Score and rank history live on one timeline instead of scattered notes.
- The console reshapes itself — new charts, tasks, tracks — by asking, not by rebuilding.

---
Built with [ANA](https://github.com/tykimos/agent-native-agent) · part of [ANL](https://github.com/tykimos/agent-native-lifestyle)

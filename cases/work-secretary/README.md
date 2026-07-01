# Work Secretary — 비서 업무 현황판

> Six scattered channels become one board you operate by talking.

![Work Secretary — watch a dashboard, converse, and it acts](demo.gif)

## Lifestyle Shift
**Before:** mail, Slack, KakaoTalk, e‑approvals, calendar, and SMS each lived in their own app.
Deciding *what to handle first* meant hopping between six inboxes all day.
**After:** one status board shows everything that needs the user, sorted by urgency — and the agent handles it on request. The morning triage went from many tabs to a single glance + a sentence.

## ANA
An agent‑native agent whose dashboard is a **"work status board"**: it ingests six channels, normalizes each item into a card (source · sender · due), and keeps a live count. A coding agent is the runtime — it reads the board, drafts, and acts.

## Watch
- Filter chips per channel: `approvals 4 · mail 10 · Slack 6 · Kakao 1 · calendar 2 · SMS 1`
- Cards sorted **by urgency** (ASAP · legal deadline · short‑term)
- Each card: channel badge, title, sender, due tag — the whole day in one screen.

## Converse
- *"Approve this expense and send the reply mail."*
- *"Summarize what I must respond to today — top 3."*
- *"Add a weekly throughput metric to the top."* ← evolves the app itself, no deploy.

## Agentic Loop
The agent doesn't just answer — it **judges** (which items are urgent / real), **executes** (drafts replies, prepares approvals, updates the board), and **improves** (adds cards, metrics, or rules when asked). Changes arrive as **before/after proposals** the user approves; state is versioned and every device syncs.

## Result
- One glance replaces six inboxes for the daily triage.
- Routine replies and approvals become one‑sentence actions with an approval gate.
- The tool itself keeps evolving during use — new views appear by asking, not by shipping.

---
Built with [ANA](https://github.com/tykimos/agent-native-agent) · part of [ANL](https://github.com/tykimos/agent-native-lifestyle)

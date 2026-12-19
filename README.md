# JARVIS — Personal AI Operating System (Claude Code)

One command, your whole digital life. JARVIS is a set of instructions, 10 specialist agents,
slash commands, a memory folder and a guardrail policy that turn Claude Code into a chief of staff.

```
You give a command → JARVIS routes it to the right agents → the work gets done (with your approval)
```

## What's inside

| Path | What it is |
|------|-----------|
| `CLAUDE.md` | The master prompt: JARVIS's role, routing and rules |
| `.claude/agents/` | The 10 agents: email, calendar, research, business, finance, content, briefing, memory, voice, guardian |
| `.claude/commands/` | Slash commands: `/brief` `/inbox` `/prep` `/plan-day` `/followups` `/opportunities` `/finance-summary` `/content-plan` `/remember` `/jarvis` |
| `.claude/settings.json` | Forces a permission prompt on every send / book / share / delete tool |
| `guardian/policy.md` | What JARVIS may do alone, what needs your "yes", what is blocked |
| `memory/` | Your persistent context: profile, preferences, people, projects, goals, decisions, daily logs |
| `dashboard/index.html` | Personal command dashboard with a voice mic |
| `voice/README.md` | Hands-free setup |

## Setup (10 minutes)

1. **Get Claude Code** and open it in this folder: `cd Jarvis && claude`
   (or open the repo in claude.ai/code, the desktop app, or VS Code).
2. **Connect your apps** (claude.ai → Settings → Connectors, or `/mcp` in the CLI):
   - **Gmail** and **Microsoft 365 (Outlook)** — email, both inboxes are triaged together
   - **Google Calendar** (Outlook calendar comes with Microsoft 365)
   - **Notion** (projects, tasks, CRM) and **Google Drive** (docs)
   - **QuickBooks** (finance) · optional: **Canva** (thumbnails), **ElevenLabs** (spoken briefings)
   JARVIS works with whatever is connected and tells you what's missing.
3. **Fill in your memory** — edit `memory/profile.md`, `preferences.md`, `people.md`,
   `projects.md`, `goals.md`. Or just tell JARVIS: `/remember my time zone is Central and I sign emails "— Ray"`.
4. **Review `guardian/policy.md`** and move anything you're comfortable automating into "Pre-approved".
5. Say: **`/brief`**

## Daily use

- Morning: `/brief` — "Good morning. You have 3 meetings, 12 new emails (4 high priority)…"
- `/inbox` — Gmail + Outlook triage with reply drafts waiting in each inbox.
- `/prep` before a call; `/followups` at end of day; `/content-plan` on Mondays;
  `/finance-summary` on the 1st.
- Anything else: `/jarvis <what you want>` or just type it.

## Automate the morning briefing (optional)
In a Claude Code cloud session, ask: *"Create a scheduled task every weekday at 7:40 AM that runs
/brief and sends me the result."* On your own machine you can use cron:
`40 7 * * 1-5 cd ~/Jarvis && claude -p "/brief" > ~/briefing.txt`

## Safety
Nothing is ever sent, booked, posted, paid or deleted without your explicit approval. The
`guardian` agent checks every outward action, and `.claude/settings.json` makes Claude Code
prompt you before any send/book/share/delete tool runs. Never put passwords or account numbers in `memory/`.

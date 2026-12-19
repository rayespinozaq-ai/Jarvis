# Voice: talk to JARVIS hands-free

JARVIS's `voice` agent cleans up dictated commands, so any speech-to-text works. Pick one:

## Option 1 — Built-in dictation (zero setup)
- **macOS:** System Settings → Keyboard → Dictation → On. In the Claude Code terminal, press the
  dictation shortcut (🎤 / press Fn twice) and speak: *"Jarvis, brief me."*
- **Windows:** press **Win + H** in the terminal and speak.
- **iPhone / Claude app:** use the mic on the keyboard, or Claude's voice mode, in a Claude Code
  session on claude.ai/code.

## Option 2 — Dashboard mic
Open `dashboard/index.html` in Chrome or Edge, click the mic, speak. It turns your words into a
`/jarvis …` command and copies it; paste it into Claude Code.

## Option 3 — Spoken replies (text-to-speech)
- macOS: ask for "the spoken version" of a briefing and pipe it to `say`:
  `claude -p "/brief spoken version only" | say`
- ElevenLabs connector: ask JARVIS to "read my briefing aloud with ElevenLabs" — it generates an
  audio file using a voice from your ElevenLabs account (uses your credits).

## Example commands
- "Jarvis, summarize my emails." → `/inbox`
- "Jarvis, prepare me for my next meeting." → `/prep`
- "Jarvis, research new business opportunities." → `/opportunities`
- "Jarvis, write a content plan for this week." → `/content-plan`
- "Jarvis, update my client tasks and follow-ups." → `/followups`
- "Jarvis, schedule my day and prioritize the top 3 items." → `/plan-day`

Anything that sends, books or posts still asks for your "yes" first.

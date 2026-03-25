# 2nd Brain — AI-Powered Personal Knowledge System

A **Cursor IDE** project that turns your editor into a self-aware second brain: an AI that knows your life, spots your psychological patterns, and keeps your biography clean — all through three simple commands.

---

## How it works

This isn't a note-taking app. It's an **operating system for self-knowledge** that lives inside Cursor. You talk (or type), and the AI does the rest.

### The three commands

| Command | What it does | Writes to |
|---------|-------------|-----------|
| `@i` | **Interview.** The AI reads your life data and recent logs, then asks you one deep question designed to surface something you haven't articulated yet. | Nothing (chat only) |
| `@r` | **Reflect.** The AI analyzes your logs and biography, identifies cognitive/emotional patterns, and delivers a clinical reflection. Then it silently updates your schema file. | `00_Core_Brain/cognitive_schemas.md` |
| `@s` | **Sync.** The AI reads your raw logs and surgically updates your clean biography — facts only, no interpretations. | `00_Core_Brain/my_life_clean.md` |

### The data model

```
2nd-brain/
├── .cursor/
│   ├── rules/
│   │   └── 00_architecture_core.mdc    # System constitution (always active)
│   └── skills/
│       ├── entrevista/SKILL.md          # @i — Interview skill
│       ├── reflexion/SKILL.md           # @r — Reflection skill
│       └── sincronizar/SKILL.md         # @s — Sync skill
├── 00_Core_Brain/
│   ├── my_life_clean.md                 # Your biography (pure facts, maintained by @s)
│   └── cognitive_schemas.md             # Your psychological patterns (maintained by @r)
├── 01_Bio_Tracker/
│   ├── logs/                            # Daily raw logs (your input)
│   └── archive/                         # Private archive (AI can't read unless you say so)
└── README.md
```

### The architecture principles

1. **Source of Truth** — `00_Core_Brain/` is the nucleus. Only two skills can write there, and each one can only write to its own file.
2. **Separation of concerns** — `@s` deals in facts; `@r` deals in patterns. They never cross.
3. **Privacy by default** — The `archive/` folder is off-limits to the AI unless you explicitly grant access.
4. **You are the input** — The AI never fabricates data. Everything in the Core Brain comes from what you dictate in your logs.

---

## Getting started

### Prerequisites

- [Cursor IDE](https://cursor.com) (with agent mode / skills support)
- A model that supports long context (Claude recommended)

### Setup

1. **Clone or fork this repo:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/2nd-brain.git
   cd 2nd-brain
   ```

2. **Open in Cursor:**
   ```bash
   cursor .
   ```

3. **Fill in your biography.** Open `00_Core_Brain/my_life_clean.md` and start filling in the blanks — or skip to step 4 and let the AI extract it from your first interview.

4. **Start your first interview.** Create a log file for today:
   ```
   01_Bio_Tracker/logs/2026-03-25.md
   ```
   Then type `@i` in Cursor's chat. The AI will read whatever you've written so far and ask you a deep question. Dictate or type your answer into the log file. Repeat.

5. **Sync your facts.** After a session, type `@s`. The AI will read your raw logs and update `my_life_clean.md` with clean, synthesized facts.

6. **Get a reflection.** When you want the AI to analyze your patterns, type `@r`. It will deliver a clinical reflection in chat and silently update `cognitive_schemas.md`.

### Workflow loop

```
@i  →  you talk/write into your log  →  @i  →  you talk more  →  ...
                          ↓
@s  →  facts extracted into my_life_clean.md
                          ↓
@r  →  patterns identified → cognitive_schemas.md updated
                          ↓
@i  →  smarter questions (AI now knows your patterns + facts)
```

---

## Extending the system

The architecture is designed to grow. You can add new skills for any purpose — content writing, project planning, game design — as long as they follow the rules:

1. Create a new folder in `.cursor/skills/your-skill-name/SKILL.md`
2. Define clear **read/write permissions** (the Core Brain should almost always be read-only)
3. Add a dedicated output folder if the skill produces files (e.g., `02_Content_Factory/`)

The system constitution in `.cursor/rules/00_architecture_core.mdc` ensures every skill respects the data boundaries.

---

## Tips

- **Voice-to-text is king.** The interview loop (`@i`) works best when you talk freely (e.g., using Whisper, macOS Dictation, or Wispr). Don't worry about grammar — `@s` will clean it up.
- **Log daily, sync weekly.** You don't need to sync after every session. Let the logs accumulate and batch-sync.
- **The reflection skill gets smarter over time.** As `cognitive_schemas.md` grows, `@r` can detect repetitions and flag when you're stuck in a loop.
- **The archive is your vault.** Move old logs to `01_Bio_Tracker/archive/` when you want them out of the AI's default read scope but preserved for the future.

---

## License

MIT — do whatever you want with it.

---

*Built by [Marcos Montero](https://github.com/Marcos-Montero). Inspired by the belief that the best mirror is one that talks back.*

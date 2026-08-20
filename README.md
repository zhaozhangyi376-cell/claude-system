# Claude System Configuration

This repository holds account-level Claude Code / Claude Agent SDK configuration that is separate from project-specific repositories (e.g. `HFSS_auto`, `order01`).

## What's inside

- `skills/` — Custom user-level skills that are available across all sessions.
  - `antenna-cae-automation/` — Entry point for HFSS/CST antenna CAE automation.
  - `claude-to-im/` — IM bridge skill (code/docs only; runtime secrets live in `~/.claude-to-im/` and are NOT committed).
- `agents/` — Subagent definitions.
  - `executor.md` — Executor agent prompt.
- `memories/` — Project-level memory files that persist across sessions.
  - `C--Users-DELL/` — General working memories (order01, CST, HFSS, etc.).
  - `cst_ai_platform/` — CST AI platform project memories.
  - `portable-package/` — Portable package project memories.
  - `final-project/` — Final course project memories.
  - `_salvaged/` — Recovered memory files from archived sessions.
- `settings/` — Configuration templates and allowlists.
  - `settings.template.json` — De-identified template for `~/.claude/settings.json`.
    - Replace `${ANTHROPIC_AUTH_TOKEN}` with your actual token or set it via environment variable.
  - `settings.local.json` — Permission allowlist for `~/.claude/settings.local.json`.

## What is intentionally NOT here

- API tokens / secrets (they are kept in local `~/.claude/settings.json` and `~/.claude-to-im/config.env`).
- Full conversation logs (`.jsonl` files).
- Runtime data: caches, file history, tool outputs, telemetry, backups.

## How to use on a new machine

1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/claude-system.git ~/.claude-system
   ```
2. Copy skills and agents into `~/.claude/`:
   ```bash
   cp -r ~/.claude-system/skills/* ~/.claude/skills/
   cp -r ~/.claude-system/agents/* ~/.claude/agents/
   ```
3. Copy memory files into the appropriate project directories under `~/.claude/projects/`.
4. Copy `settings/settings.local.json` to `~/.claude/settings.local.json`.
5. Copy `settings/settings.template.json` to `~/.claude/settings.json` and fill in `ANTHROPIC_AUTH_TOKEN`.
6. For `claude-to-im`, create `~/.claude-to-im/config.env` fresh — do not reuse a committed config.

## License

Personal configuration. Not intended for redistribution.

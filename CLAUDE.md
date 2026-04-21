# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Purpose

This repo is a toolkit for bootstrapping AI configuration files in OTHER repos.
It contains Claude Code slash commands and GitHub Copilot prompts that generate:

- `CLAUDE.md` — project context for Claude Code
- `.claude/settings.json` — Claude Code project permissions and hooks
- `.claude/commands/*.md` — slash commands / skills
- `.github/copilot-instructions.md` — Copilot workspace instructions
- `.github/prompts/*.prompt.md` — reusable Copilot prompt files

## Structure

```
.claude/commands/    Claude Code slash commands (skills) for use in target repos
.github/prompts/     GitHub Copilot reusable prompt files
```

## Conventions

### Claude Code slash commands (`.claude/commands/`)
- One `.md` file per command
- Filename becomes the slash command name: `init-claude-md.md` → `/init-claude-md`
- YAML front matter:
  ```
  ---
  description: One-line description shown in the command picker
  argument-hint: [optional-arg]
  allowed-tools: Read, Write, Edit, Glob, Bash
  ---
  ```
- Body is the prompt Claude follows when the command is invoked
- Use `$ARGUMENTS` to reference text passed after the command name

### GitHub Copilot prompts (`.github/prompts/`)
- One `.prompt.md` file per reusable prompt
- YAML front matter:
  ```
  ---
  name: Human-readable name
  description: What this prompt does
  ---
  ```
- Body is the Copilot instruction text

### Adding new skills
1. Decide which tool the skill targets (Claude Code or Copilot)
2. Place the file in the correct subfolder
3. Update this CLAUDE.md's Skills Index

## Skills Index

`/init-copilot` — generate `.github/copilot-instructions.md` tailored to the current repo
`/init-claude-md` — generate a `CLAUDE.md` tailored to the current repo

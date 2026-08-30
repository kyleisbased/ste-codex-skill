# STE Codex Skill

This Codex skill rewrites text with ASD-STE100 Simplified Technical English rules.

The skill uses short sentences, common words, active voice, and direct instructions.

## Use the skill

Write `/ste` in your prompt. You can also write `use the STE skill`.

Example:

```text
/ste Rewrite this maintenance procedure.
```

## Install on Windows

Open PowerShell. Run this command:

```powershell
git clone https://github.com/kyleisbased/ste-codex-skill.git "$env:USERPROFILE\.codex\skills\ste"
```

Restart Codex after the download is complete.

## Install on macOS or Linux

Open a terminal. Run this command:

```bash
git clone https://github.com/kyleisbased/ste-codex-skill.git "$HOME/.codex/skills/ste"
```

Restart Codex after the download is complete.

## Files

- `SKILL.md` contains the skill instructions.
- `references/word-substitutions.md` contains word rules.
- `references/examples.md` contains rewrite examples.

## Important

This skill is a practical writing aid. It does not give certified ASD-STE100 compliance.

Full compliance needs the official specification and a review by a qualified person.

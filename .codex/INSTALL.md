# Installing Contro Skills for Codex

Install the Contro skills into Codex through native skill discovery. This repository contains reusable skills for Contro Agentic Card setup, MCP configuration, Budget policy context, Mandate lifecycle handling, and safe payment execution.

## Prerequisites

- Git
- Codex
- Access to the Contro app when setting up Agentic Card

Never commit or paste Contro setup tokens, agent tokens, reveal URLs, PAN, CVV, expiry, OTPs, provider credentials, or checkout cookies into chat, logs, screenshots, or repository files.

## Install

1. Clone the repository.

```bash
git clone https://github.com/contro-com/contro-skills.git ~/.codex/contro-skills
```

2. Symlink the bundled skills into agent skill discovery.

```bash
mkdir -p ~/.agents/skills
ln -s ~/.codex/contro-skills/skills ~/.agents/skills/contro-skills
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\contro-skills" "$env:USERPROFILE\.codex\contro-skills\skills"
```

3. Restart Codex so it can discover the skill.

## Verify

```bash
ls -la ~/.agents/skills/contro-skills
```

You should see `contro-agentic-card`.

Ask Codex:

```text
Use $contro-agentic-card to help me set up Contro Agentic Card from scratch.
```

## Update

```bash
cd ~/.codex/contro-skills
git pull
```

Updates take effect through the symlink after Codex reloads skills.

## Uninstall

```bash
rm ~/.agents/skills/contro-skills
```

Optionally remove the clone:

```bash
rm -rf ~/.codex/contro-skills
```

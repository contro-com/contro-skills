# Installing Contro Skills for OpenClaw

Enable Contro skills in OpenClaw through native skill discovery.

## Prerequisites

- Git
- OpenClaw
- Access to the Contro app when setting up Agentic Card

Never commit or paste Contro setup tokens, agent tokens, reveal URLs, PAN, CVV, expiry, OTPs, provider credentials, or checkout cookies into chat, logs, screenshots, or repository files.

## Install

1. Clone the repository.

```bash
git clone https://github.com/contro-com/contro-skills.git ~/.openclaw/contro-skills
```

2. Symlink the bundled skills into agent skill discovery.

```bash
mkdir -p ~/.agents/skills
ln -s ~/.openclaw/contro-skills/skills ~/.agents/skills/contro-skills
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\contro-skills" "$env:USERPROFILE\.openclaw\contro-skills\skills"
```

3. Restart OpenClaw so it can discover the skill.

## Verify

```bash
ls -la ~/.agents/skills/contro-skills
```

You should see `contro-agentic-card`.

## Update

```bash
cd ~/.openclaw/contro-skills
git pull
```

## Uninstall

```bash
rm ~/.agents/skills/contro-skills
```

Optionally remove the clone:

```bash
rm -rf ~/.openclaw/contro-skills
```

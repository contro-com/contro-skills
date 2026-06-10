# OpenClaw Install Template

This template mirrors `.openclaw/INSTALL.md` for platforms that expect an explicit `openclaw_template` directory.

```bash
git clone https://github.com/contro-com/contro-skills.git ~/.openclaw/contro-skills
mkdir -p ~/.agents/skills
ln -s ~/.openclaw/contro-skills/skills ~/.agents/skills/contro-skills
```

Windows PowerShell:

```powershell
git clone https://github.com/contro-com/contro-skills.git "$env:USERPROFILE\.openclaw\contro-skills"
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\contro-skills" "$env:USERPROFILE\.openclaw\contro-skills\skills"
```

# Installing Contro Skills for Hermes Agent

Install Contro skills into Hermes Agent through the standard agent skills directory. This makes `contro-agentic-card` available for Agentic Card setup, MCP configuration, Budget guidance, Mandate handling, and safe payment troubleshooting.

## Prerequisites

- Git
- Hermes Agent
- Access to the Contro app when setting up Agentic Card

Never commit or paste Contro setup tokens, agent tokens, reveal URLs, PAN, CVV, expiry, OTPs, provider credentials, or checkout cookies into chat, logs, screenshots, issue comments, PR descriptions, or repository files.

## Install

1. Clone the repository.

```bash
git clone https://github.com/contro-com/contro-skills.git ~/.hermes-agent/contro-skills
```

2. Link the skills into agent discovery.

```bash
mkdir -p ~/.agents/skills
ln -s ~/.hermes-agent/contro-skills/skills ~/.agents/skills/contro-skills
```

If the link already exists, update the existing clone instead:

```bash
cd ~/.hermes-agent/contro-skills
git pull
```

3. Restart or reload Hermes Agent so it can discover the skill.

## Verify

Ask Hermes Agent:

```text
Use $contro-agentic-card to help me set up Contro Agentic Card from scratch.
```

## Update

```bash
cd ~/.hermes-agent/contro-skills
git pull
```

Reload Hermes Agent after updating if it does not reload skills automatically.

## Uninstall

```bash
rm ~/.agents/skills/contro-skills
```

Optionally remove the clone:

```bash
rm -rf ~/.hermes-agent/contro-skills
```

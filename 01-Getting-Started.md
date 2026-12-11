# Getting Started

Ghost Writer is an AI content engine that produces human-quality writing calibrated to pass AI detection systems. This guide walks you through installation, prerequisites, and your first content generation.

---

## Prerequisites

For the CLI you need:

| Requirement | Details |
|-------------|---------|
| **Node.js** | Version 20 or higher |
| **Anthropic API key** | For `ghost write` and `ghost check --fix` |
| **GPTZero, Pangram, Originality.ai API keys** | Optional, for AI detection checks |

The CLI uses Claude. The hosted web app described below is separate and uses OpenAI.

---

## Installation

```bash
git clone https://github.com/itallstartedwithaidea/writing-agent.git
cd writing-agent
npm install
npm link        # optional, lets you run `ghost` from any folder
cp config/default.yaml config/local.yaml
```

Add your keys to `config/local.yaml`, which Git ignores:

```yaml
llm:
  provider: "anthropic"
  api_key: "your-anthropic-key"
  model: "claude-sonnet-5-5"

detectors:
  enabled: true          # only after you add detector keys
  providers:
    gptzero:
      api_key: "your-gptzero-key"
    pangram:
      api_key: "your-pangram-key"
```

You can also set `ANTHROPIC_API_KEY` and `GPTZERO_API_KEY` as environment variables.

---

## Quick Start Commands

```bash
ghost write --type linkedin --topic "Why PMax works better with brand campaigns"
ghost write --type blog --topic "Your topic" --length 1500
ghost write --type whitepaper --topic "Your topic" --output docx --output-file paper.docx
ghost check --file my-article.md
ghost check --file my-article.md --fix
ghost benchmark --dir ./content/
ghost profile list
```

Types: `blog`, `linkedin`, `reddit`, `reddit-comment`, `substack`, `whitepaper`, `email`, `instagram`, `facebook`, `twitter`, `website`, `reply`.

---

## Web App Alternative

If you prefer not to run the CLI, use the hosted app:

- **Ghost Writer App:** [https://googleadsagent.ai/tools/writing-agent/app.html](https://googleadsagent.ai/tools/writing-agent/app.html)

The web app supports:

- Generate content with 18 platform types
- Check existing text (grammar, readability, AI detection)
- Import custom voice profiles from writing samples

API keys are stored in your browser (AES-256 encrypted in sessionStorage) and sent only to the respective API providers — never to a central server.

---

## Next Steps

- [Architecture Deep Dive](02-Architecture-Deep-Dive.md) — Understand the 5-stage pipeline
- [Content Type Playbooks](04-Content-Type-Playbooks.md) — Platform-specific best practices
- [Voice Profiles](05-Voice-Profiles.md) — Create and use custom voices

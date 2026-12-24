<div align="center">

# 🐢⚡ KAME

### Your AI agent keeps answering when an API key hits its limit.

[![Hermes](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-hermes?label=KAME%20for%20Hermes&style=social)](https://github.com/Kame696/kame-api-rotation-for-hermes)
[![Agent Zero](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-agent-zero?label=KAME%20for%20Agent%20Zero&style=social)](https://github.com/Kame696/kame-api-rotation-for-agent-zero)
[![License: MIT](https://img.shields.io/badge/free-MIT-green.svg)](https://github.com/Kame696/kame-api-rotation)

</div>

I build **KAME API Rotation**, a free plugin for **Hermes Agent** and **Agent Zero**.

Give it several API keys and models. When one is refused or slow, it uses another, by itself. It runs inside your agent: no proxy, no account, no telemetry.

| Without it | With KAME |
|---|---|
| The agent stops on a rate limit (`429`, quota) | It moves to your next key |
| A slow or overloaded model leaves you waiting | Your next model is asked too; the first answer wins |
| One refusal, and you read error messages | It reads the error and decides: wait, another key, or another model |

### ⚡ Get it

| Your agent | Where | Version |
|---|---|---|
| **Hermes** | Capabilities → Plugins → **API Rotation** → Install · [page](https://github.com/Kame696/kame-api-rotation-for-hermes) | [v1.9.1.6](https://github.com/Kame696/kame-api-rotation-for-hermes/releases/latest) |
| **Agent Zero** | Plugins → Plugin Hub → search **KAME** · [page](https://github.com/Kame696/kame-api-rotation-for-agent-zero) | [v1.9.1.6](https://github.com/Kame696/kame-api-rotation-for-agent-zero/releases/latest) |

Not sure which one? [Start here](https://github.com/Kame696/kame-api-rotation).

### 🤖 Made for you, and for your agent

Your agent is a user of KAME too. It knows how many keys are free and which models are busy, and it can look up which model gave each answer. Ask it **"how are my keys?"**. It never sees a key.

---

## 🧪 What else is coming

- **Chemistry**: the field I come from, and the reason I care whether a long run survives the night.
- **AI agents**: what makes one reliable enough to leave alone.

Nothing ships here until I have used it myself and fixed it from its own logs.

## 👋 Say hello

**Discord**: `kame055856`. A bug, a log that looks wrong, an idea: all welcome. If a plugin of mine broke your agent, I would rather hear it than not.

⭐ If KAME saved you a wait, a star helps the next person find it.

<div align="center">

<sub>Not affiliated with Agent Zero or Nous Research. Just a person with too many API keys and not enough quota.</sub>

</div>

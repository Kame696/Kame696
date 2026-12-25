<div align="center">

# 🐢⚡ KAME

### Free API key rotation for AI agents. When one key hits its limit, another answers.

[![Hermes](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-hermes?label=KAME%20for%20Hermes&style=social)](https://github.com/Kame696/kame-api-rotation-for-hermes)
[![Agent Zero](https://img.shields.io/github/stars/Kame696/kame-api-rotation-for-agent-zero?label=KAME%20for%20Agent%20Zero&style=social)](https://github.com/Kame696/kame-api-rotation-for-agent-zero)
[![License: MIT](https://img.shields.io/badge/free-MIT-green.svg)](https://github.com/Kame696/kame-api-rotation)

</div>

I build **KAME API Rotation**, a free plugin for **Hermes Agent** and **Agent Zero**.

Give it several API keys and models. When one is refused or slow, it uses another, by itself. It runs inside your agent: no proxy, no account, no telemetry.

| | Without it | Plain round-robin | With KAME |
|---|---|---|---|
| **A key hits its limit** (`429`, quota) | The agent stops | The next key in line, healthy or not | A healthy key; the refused one rests |
| **A slow or overloaded model** | You wait | You wait: it only changes keys | Your next model is asked too; the first answer wins |
| **Every key is refused** | An error | An error | It waits for the first one back, and says so |

<sub>Plain round-robin: keys used in order, with no memory of which one was refused.</sub>

### ⚡ Get it

| Your agent | Where | Version |
|---|---|---|
| **Hermes** | Capabilities → Plugins → **API Rotation** → Install · [page](https://github.com/Kame696/kame-api-rotation-for-hermes) | [v1.9.1.7](https://github.com/Kame696/kame-api-rotation-for-hermes/releases/latest) |
| **Agent Zero** | Plugins → Plugin Hub → search **KAME** · [page](https://github.com/Kame696/kame-api-rotation-for-agent-zero) | [v1.9.1.7](https://github.com/Kame696/kame-api-rotation-for-agent-zero/releases/latest) |

Not sure which one? [Start here](https://github.com/Kame696/kame-api-rotation).

### 🤖 Made for you, and for your agent

Your agent is a user of KAME too. It knows how many keys are free and which models are busy, and it can look up which model gave each answer. Ask it **"how are my keys?"**. It never sees a key.

---

## 🧪 What else is coming

- **Chemistry**: the field I come from, and the reason I care whether a long run survives the night.
- **AI agents**: what makes one reliable enough to leave alone.

Nothing ships here until I have used it myself and fixed it from its own logs.

## 👋 Say hello

**Discord**: [`kame055856`](https://discord.com/users/92623334981775360). A bug, a log that looks wrong, an idea: all welcome. If a plugin of mine broke your agent, I would rather hear it than not.

⭐ If KAME saved you a wait, a star helps the next person find it.

<div align="center">

<sub>Not affiliated with Agent Zero or Nous Research. Just a person with too many API keys and not enough quota.</sub>

</div>

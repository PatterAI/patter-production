<p align="center">
  <img src="https://raw.githubusercontent.com/PatterAI/Patter/main/docs/patter-logo-banner.svg" alt="Patter" width="300" />
</p>

# Patter: Production Setup

Full production configuration with custom LLM, guardrails, tools, dynamic variables, recording, dashboard, and all lifecycle callbacks.

> Part of the [Patter](https://github.com/PatterAI/Patter) Voice AI SDK.

## Prerequisites

- [Twilio](https://www.twilio.com/) account with a phone number
- [Anthropic](https://console.anthropic.com/) API key (or any LLM provider)
- [Deepgram](https://deepgram.com/) API key for speech-to-text
- [ElevenLabs](https://elevenlabs.io/) API key for text-to-speech

## Quick Start

### Python

```bash
cd python
cp ../.env.example .env   # fill in your keys
pip install -r requirements.txt
python main.py
# Dashboard: http://localhost:8000/dashboard
```

### TypeScript

```bash
cd typescript
cp ../.env.example .env   # fill in your keys
npm install
npx tsx main.ts
# Dashboard: http://localhost:8000/dashboard
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | Yes | Anthropic API key for Claude (or swap with your LLM) |
| `DEEPGRAM_API_KEY` | Yes | Deepgram API key for speech-to-text |
| `ELEVENLABS_API_KEY` | Yes | ElevenLabs API key for text-to-speech |
| `TWILIO_ACCOUNT_SID` | Yes | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Yes | Twilio auth token |
| `TWILIO_PHONE_NUMBER` | Yes | Your Twilio phone number (E.164) |
| `WEBHOOK_URL` | No | Public URL for webhooks (auto-tunneled if omitted) |
| `DASHBOARD_TOKEN` | Yes | Secret token for dashboard authentication |

## What This Demonstrates

- **Pipeline mode** — separate STT (Deepgram), LLM (Claude), and TTS (ElevenLabs) providers
- **Custom LLM** — `on_message` callback to call Anthropic Claude (swap with any LLM)
- **Guardrails** — block competitor mentions, PII, medical/legal topics from agent responses
- **Tools** — function calling with webhook-backed or local tool handlers
- **Dynamic variables** — `{customer_name}`, `{account_id}` placeholders in system prompts
- **Recording** — `recording=True` enables Twilio call recording
- **Dashboard** — `dashboard=True` with token auth for real-time call monitoring
- **Lifecycle callbacks** — `on_call_start`, `on_call_end`, `on_metrics` for logging and CRM integration
- **Cost tracking** — custom pricing overrides for accurate per-call cost breakdown

## Architecture

```
Phone Call
  |
  v
Twilio --> Patter Server (port 8000)
              |
              +-- on_call_start() --> CRM lookup, variable overrides
              |
              +-- Deepgram STT --> transcription
              |
              +-- on_message() --> Claude API --> response text
              |
              +-- Guardrails --> filter response
              |
              +-- ElevenLabs TTS --> audio
              |
              +-- on_metrics() --> monitoring
              |
              +-- on_call_end() --> save transcript, log cost
              |
              +-- Dashboard (SSE) --> real-time UI
```

## Next Steps

- [Inbound Agent](https://github.com/PatterAI/patter-inbound-agent) — start with the basics
- [Tool Calling](https://github.com/PatterAI/patter-tool-calling) — deep dive into tools
- [Dynamic Variables](https://github.com/PatterAI/patter-dynamic-variables) — per-call personalization
- [Dashboard](https://github.com/PatterAI/patter-dashboard) — dashboard-only setup
- [Full documentation](https://docs.getpatter.com)
- [All templates](https://github.com/PatterAI/Patter#templates)

## License

MIT

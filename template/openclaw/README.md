# OpenClaw (html-based setup wizard)

Self-hosted [OpenClaw](https://openclaw.ai/) with a browser-based `/setup` wizard for configuring providers, channels, and models — no SSH or CLI needed.

## What this is

A pre-built Docker image wrapping OpenClaw with a web UI that runs the same onboarding flow as the terminal wizard, but from the browser. Also widely deployed on [Railway](https://railway.com/deploy/clawdbot-railway-template).

## Required inputs

- **SETUP_PASSWORD** — protects the `/setup` wizard (required)
- **OPENCLAW_GATEWAY_TOKEN** — gateway admin token (auto-generated if left blank)

## How it works

1. Deploy the template
2. Open the app URL → redirects to `/setup`
3. Enter the setup password
4. Pick your model provider (OpenAI, Anthropic, Kimi, etc.) and paste your API key
5. Optionally add a custom OpenAI/Anthropic-compatible provider
6. Optionally connect Telegram/Discord/Slack channels
7. Click "Run setup" — done

## Screenshots

### Setup wizard — provider & API key

![Setup wizard: provider config](./setup_01.png)

### Setup wizard — channels & run

![Setup wizard: channels and run setup](./setup_02.png)

### Device management

![Device list](./device_list.png)

![Device approval](./device_approve.png)

### OpenClaw in action

![OpenClaw UI](./result_01.png)

![OpenClaw UI chat](./result_02.png)

## Storage

Single `/data` volume (8Gi) holds both OpenClaw state and workspace.

## Links

- Source: https://github.com/ChaptersOfFloatingLife/clawdbot-railway-template
- Upstream: https://github.com/vignesh07/clawdbot-railway-template
- OpenClaw: https://openclaw.ai/

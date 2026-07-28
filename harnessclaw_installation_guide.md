# HarnessClaw Installation And Setup Guide

This guide documents the local setup, engine fixes, model configuration, Tavily search setup, and common troubleshooting commands used to get HarnessClaw running for a demo.

## Prerequisites

Use Node.js 22 and install dependencies.

### macOS / Linux

```bash
nvm install 22
nvm use 22
nvm alias default 22
yarn install
```

### Windows PowerShell

Install Node.js 22 with `nvm-windows` or the official Node.js installer, then run:

```powershell
nvm install 22
nvm use 22
yarn install
```

If `yarn` is missing:

```powershell
corepack enable
corepack prepare yarn@stable --activate
```

## OS-Specific Command Reference

Use this section when a command differs across macOS, Linux, and Windows.

### Config Paths

macOS and Linux:

```text
~/.harnessclaw/harnessclaw-engine.yaml
~/.harnessclaw/db/harnessclaw.db
~/.harnessclaw/log/service.log
```

Windows PowerShell:

```text
$env:USERPROFILE\.harnessclaw\harnessclaw-engine.yaml
$env:USERPROFILE\.harnessclaw\db\harnessclaw.db
$env:USERPROFILE\.harnessclaw\log\service.log
```

### Start The App

macOS / Linux / Windows:

```bash
yarn dev
```

### Install Runtime Binaries

macOS / Linux / Windows:

```bash
yarn prepare:bin:release
```

Platform-specific helpers are also available:

```bash
yarn prepare:bin:mac:arm64
yarn prepare:bin:mac:x64
yarn prepare:bin:win:x64
```

### Check Port 8081

macOS:

```bash
lsof -nP -iTCP:8081 -sTCP:LISTEN
```

Linux:

```bash
ss -ltnp | grep ':8081'
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8081 -State Listen
```

### Kill A Stale Engine Process

macOS / Linux:

```bash
PID=$(lsof -tiTCP:8081 -sTCP:LISTEN || true)
if [ -n "$PID" ]; then kill "$PID"; fi
```

Linux alternative:

```bash
fuser -k 8081/tcp
```

Windows PowerShell:

```powershell
$conn = Get-NetTCPConnection -LocalPort 8081 -State Listen -ErrorAction SilentlyContinue
if ($conn) { Stop-Process -Id $conn.OwningProcess -Force }
```

### Verify Engine API

macOS / Linux:

```bash
curl -sS http://127.0.0.1:8090/api/v1/agent
curl -sS http://127.0.0.1:8090/api/v1/providers
curl -sS http://127.0.0.1:8090/api/v1/tools
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:8090/api/v1/agent
Invoke-RestMethod http://127.0.0.1:8090/api/v1/providers
Invoke-RestMethod http://127.0.0.1:8090/api/v1/tools
```

### Search Logs

macOS / Linux:

```bash
grep -n "LLM call failed\|llm.call err\|bifrost\|model_error\|no LLM endpoint\|max_tokens" ~/.harnessclaw/log/service.log
```

Windows PowerShell:

```powershell
Select-String -Path "$env:USERPROFILE\.harnessclaw\log\service.log" -Pattern "LLM call failed|llm.call err|bifrost|model_error|no LLM endpoint|max_tokens"
```

### Sync SQLite-Backed Engine Config

macOS / Linux:

```bash
sqlite3 ~/.harnessclaw/db/harnessclaw.db \
  "update config_documents set payload_text=cast(readfile('$HOME/.harnessclaw/harnessclaw-engine.yaml') as text), storage_format='yaml', schema_version=2, updated_at=datetime('now') where scope='engine';"
```

Windows PowerShell:

```powershell
$db = "$env:USERPROFILE\.harnessclaw\db\harnessclaw.db"
$yaml = "$env:USERPROFILE\.harnessclaw\harnessclaw-engine.yaml"
$content = Get-Content -Raw $yaml
sqlite3 $db "update config_documents set payload_text=$(ConvertTo-Json $content), storage_format='yaml', schema_version=2, updated_at=datetime('now') where scope='engine';"
```

If the Windows JSON quoting command gives trouble, open DB Browser for SQLite and update the `config_documents` row with `scope='engine'` manually from the YAML file.

## Start The App

Start the Electron app in development mode:

```bash
yarn dev
```

This opens the UI, but it only works if the native HarnessClaw engine runtime exists.

## Install Engine Runtime

If the UI shows `Harnessclaw websocket closed: 1006` or `Not connected to HarnessClaw`, install the bundled engine/runtime binaries:

```bash
yarn prepare:bin:release
```

Reason: the React/Electron app talks to a local websocket engine on port `8081`. Without `resources/bin/harnessclaw-engine-*`, the UI can open but cannot run tasks.

Restart after installing the runtime:

```bash
yarn dev
```

## Verify Local Engine

Check that the websocket engine is listening:

```bash
lsof -nP -iTCP:8081 -sTCP:LISTEN
```

Expected: a `harnessclaw-engine` process listening on TCP port `8081`.

Check that the engine management API is reachable:

```bash
curl -sS http://127.0.0.1:8090/api/v1/agent
```

Expected: JSON response from the local engine console API.

## Diagnose Hidden UI Errors

If chat shows `Request Failed / internal / 出了点意外情况`, check the real backend error in `service.log`:

```bash
grep -n "LLM call failed\|llm.call err\|bifrost\|model_error\|no LLM endpoint\|max_tokens" ~/.harnessclaw/log/service.log
```

The UI hides the specific backend reason, but `service.log` shows it.

## Common Model Routing Error

One common backend error is:

```text
manager: no LLM endpoint configured (agent.primary and agent.fallback_chain both empty)
```

Meaning: the OpenAI key/model may be saved in app config, but the engine has no provider endpoint and no `agent.primary` route.

Check current provider and agent state:

```bash
curl -sS http://127.0.0.1:8090/api/v1/providers
curl -sS http://127.0.0.1:8090/api/v1/agent
```

Expected after the fix:

```text
Provider: openai
Endpoint: gpt-4.1-mini
Primary: openai:gpt-4.1-mini
```

## Configure OpenAI Provider

Create the OpenAI provider if it is missing:

```bash
curl -X POST http://127.0.0.1:8090/api/v1/providers \
  -H "Content-Type: application/json" \
  -d '{"name":"openai","type":"openai","base_url":"https://api.openai.com","api_key":"YOUR_OPENAI_API_KEY"}'
```

Important: for this engine, OpenAI `base_url` must be `https://api.openai.com`, not `https://api.openai.com/v1`.

Create the model endpoint:

```bash
curl -X POST http://127.0.0.1:8090/api/v1/providers/openai/endpoints \
  -H "Content-Type: application/json" \
  -d '{"name":"gpt-4.1-mini","model":"gpt-4.1-mini","max_tokens":8192,"disabled":false}'
```

Reason: `agent.primary` references `provider:endpoint`, so the endpoint must exist before primary can be valid.

Set the primary model route and reduce `max_tokens`:

```bash
curl -X PATCH http://127.0.0.1:8090/api/v1/agent \
  -H "Content-Type: application/json" \
  -d '{"primary":"openai:gpt-4.1-mini","fallback_chain":[],"max_tokens":8192}'
```

Reason: the default `agent.max_tokens` was `50000`, which OpenAI rejected for `gpt-4.1-mini`.

## Expected Engine YAML

File:

```text
~/.harnessclaw/harnessclaw-engine.yaml
```

Relevant shape:

```yaml
llm:
  providers:
    openai:
      type: openai
      base_url: https://api.openai.com
      api_key: YOUR_OPENAI_API_KEY
      endpoints:
        gpt-4.1-mini:
          model: gpt-4.1-mini
          max_tokens: 8192

agent:
  primary: openai:gpt-4.1-mini
  max_tokens: 8192
```

## Sync SQLite-Backed Engine Config

HarnessClaw stores config in `~/.harnessclaw/db/harnessclaw.db` as well as YAML. If the SQLite document is stale, restart can bring back old values like `max_tokens: 50000`.

Sync the DB-backed engine config from the YAML file:

```bash
sqlite3 ~/.harnessclaw/db/harnessclaw.db \
  "update config_documents set payload_text=cast(readfile('$HOME/.harnessclaw/harnessclaw-engine.yaml') as text), storage_format='yaml', schema_version=2, updated_at=datetime('now') where scope='engine';"
```

## Normalize App Defaults

If model references look wrong, normalize app-side defaults.

Example issue observed:

```text
openai/openai:gpt-4.1-mini
```

Set app defaults to `provider=openai` and `model=gpt-4.1-mini`:

```bash
sqlite3 ~/.harnessclaw/db/harnessclaw.db \
  "update config_documents set payload_text=json_set(payload_text,'$.agents.defaults.provider','openai','$.agents.defaults.model','gpt-4.1-mini'), updated_at=datetime('now') where scope='app';"
```

## Restart After Config Changes

Stop `yarn dev` with `Ctrl+C`, then run:

```bash
yarn dev
```

## Force English Responses

If the assistant replies in Chinese, send this once in the chat:

```text
Please always respond in English.
```

## Enable Tavily Search

Edit this file:

```text
~/.harnessclaw/harnessclaw-engine.yaml
```

Add or update this block under `tools`:

```yaml
tavily_search:
  enabled: true
  api_key: "YOUR_TAVILY_API_KEY"
  max_results: 5
```

Sync Tavily config into HarnessClaw's SQLite-backed engine config:

```bash
sqlite3 ~/.harnessclaw/db/harnessclaw.db \
  "update config_documents set payload_text=cast(readfile('$HOME/.harnessclaw/harnessclaw-engine.yaml') as text), storage_format='yaml', schema_version=2, updated_at=datetime('now') where scope='engine';"
```

Restart the app/engine so Tavily is loaded:

```bash
yarn dev
```

Verify Tavily is enabled:

```bash
curl -sS http://127.0.0.1:8090/api/v1/tools
```

Expected: `tavily_search` should show `enabled=true` and `effective=true`.

Prompt example:

```text
Use tavily_search to find 5 recent sources about AI coding agents and summarize them in English with links.
```

## Permissions For Browser Agent

If tool permission prompts become a blocker, use this permission block in `~/.harnessclaw/harnessclaw-engine.yaml`:

```yaml
permission:
  mode: "dontAsk"
  allowed_tools:
    - browser_agent
    - ask_user_question
    - dispatch
  denied_tools: []
```

Then sync the SQLite-backed config again and restart.

## Browser Automation Notes

Browser tools may still fail even when permissions are allowed. Observed browser automation failures include:

```text
cdp_endpoint is required
invalid input for agent_browser_command
CDP WebSocket connect failed: Connection refused
```

These indicate browser-agent/CDP runtime issues, not normal permission denial.

## Security Notes

Do not commit real API keys.

If an API key is printed in terminal, logs, screenshots, or chat output, rotate it in the provider dashboard and update the local config with a fresh key.

## Demo Prompt: AI Chatbot Lead Generation For Dental Clinics

Use this prompt to demonstrate HarnessClaw as a lead-generation and research harness for AI chatbot services.

```text
You are an expert B2B lead research and outreach assistant.

Your task is to find high-quality leads for an AI chatbot service targeting dental clinics in London, UK.

Use tavily_search for online research.

Goal:
Find 10 dental clinics in London that could benefit from an AI chatbot on their website.

Ideal lead profile:
- Dental clinics, cosmetic dentistry clinics, orthodontic clinics, or private dental practices
- Located in London, UK
- Have a website
- Have booking, consultation, pricing, treatment, emergency dental, Invisalign, implants, cosmetic dentistry, or FAQ-related customer questions
- Do not appear to already have a strong AI chatbot on their website
- Have publicly available contact information or at least a contact page

Research requirements:
For each lead, collect:
1. Business name
2. Website URL
3. London area or borough if available
4. Contact email if publicly available
5. Contact page URL
6. Phone number if publicly available
7. LinkedIn, Instagram, or Facebook URL if available
8. Evidence that they are a good chatbot lead
9. Specific chatbot use case for that clinic
10. Suggested AI chatbot offer
11. Personalized cold email subject
12. Personalized cold email body

Important rules:
- Use tavily_search.
- Do not invent contact emails.
- If no email is found, write "Not found" and include the contact page URL.
- Do not invent phone numbers.
- Do not claim they lack a chatbot unless you have reasonable evidence from their website/search result.
- Prefer clinics with high-value treatments such as Invisalign, implants, cosmetic dentistry, emergency appointments, or private consultations.
- Prefer clinics where a chatbot could help with appointment booking, treatment FAQs, pricing questions, lead qualification, emergency triage, or after-hours inquiries.
- Keep email bodies short, natural, and personalized.
- Do not write spammy or exaggerated claims.
- Write in English.

Cold email requirements:
Each email should:
- Be 80-120 words
- Mention the clinic or a specific service they offer
- Explain one clear chatbot benefit
- Offer a quick mockup or short demo
- End with a soft call to action
- Avoid pushy language

Output format:
Return CSV only. Do not include extra explanation before or after the CSV.

Use these exact CSV headers:
Business Name,Website,London Area,Contact Email,Contact Page,Phone,Social URL,Lead Evidence,Chatbot Use Case,Suggested Offer,Email Subject,Email Body

Before finalizing:
- Make sure every row has a website.
- Make sure every row has either a contact email or a contact page.
- Make sure email bodies are wrapped safely for CSV.
- Make sure the CSV can be copied directly into Google Sheets.

Now find the top 10 leads.
```


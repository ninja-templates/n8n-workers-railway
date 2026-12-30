# n8n Workers Pro Self Hosted on Railway

Queue mode n8n 3 with worker, JavaScript/Python task runner, Redis and PostgreSQL 18 for heavier executions.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ)

## Why use this template

- 3.7.6 latest stable tested Dec 27, 2026
- Zero required deploy fields on Railway
- PostgreSQL persistence, private networking, generated secrets
- Healthcheck and persistent volumes wired for Railway
- Chat Trigger and AI Agent workflows supported for AI chat automation

## Architecture

| Service | Role |
|---|---|
| n8n-main | Editor, API, webhooks |
| n8n-worker | Queue executions, concurrency 10 |
| n8n-runner | JavaScript and Python Code nodes |
| PostgreSQL 18 | Workflows, credentials, executions, binary data |
| Redis | Execution queue |

## Local reference

`docker-compose.yml` is a simplified architecture reference. The Railway template includes the production wiring, generated secrets, healthchecks, volumes and private networking.

## Choose the right n8n template

- Simple cost effective n8n 3: https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ
- n8n Workers Pro queue mode: https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ
- n8n 2 maintenance line: https://railway.com/deploy/n8n-2-1?referralCode=gyhoiJ

Keywords: n8n self hosted, n8n 3, n8n workers, n8n queue mode, n8n AI agent, n8n chat, workflow automation, Railway template.

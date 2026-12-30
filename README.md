# n8n Workers Pro Self Hosted on Railway

Production queue mode n8n 3 with worker, JavaScript/Python runner, Redis and PostgreSQL 18. Built for heavy executions, busy webhooks and teams that cannot let one long workflow block everything.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ)

![n8n editor](https://raw.githubusercontent.com/ninja-templates/icons/main/n8n-editor.png)

## Why this template

- n8n 3.7.6 latest stable at build time, tested Dec 27, 2026
- Manual, webhook, JavaScript and Python executions verified on worker
- Queue mode separates editor traffic from execution load
- Code nodes isolated in dedicated task runner
- PostgreSQL 18 and Redis private by default
- Zero required deploy fields

### Use cases

- High volume webhook intake from stores, CRMs and payment systems
- Long running data processing and enrichment jobs
- Many simultaneous AI agent conversations
- Heavy JavaScript or Python Code nodes
- Agency or team automation where reliability matters more than lowest idle cost

## Architecture

| Service | Role |
|---|---|
| n8n-main | Editor, API and webhook intake |
| n8n-worker | Queue executions, concurrency 10 |
| n8n-runner | Isolated JavaScript and Python Code nodes |
| PostgreSQL 18 | Workflows, credentials, executions and binary data |
| Redis | Bull queue between main and worker |

Only the main service is public. Worker, runner, PostgreSQL and Redis stay private.

## Simple n8n 3 vs n8n Workers Pro

| | Simple n8n 3 | n8n Workers Pro |
|---|---|---|
| Services | n8n + PostgreSQL | Main + Worker + Runner + PostgreSQL 18 + Redis |
| Best for | Personal, freelance and small business workflows | Heavy executions and production traffic |
| Webhooks | Great for normal volume | Better when many webhooks arrive together |
| Code nodes | Runs inside main n8n service | JavaScript/Python isolated in task runner |
| Scaling | Vertical, increase service resources | Add worker capacity for queue execution |
| Cost | Lowest | Higher because five services stay online |
| Recommendation | Start simple | Upgrade when executions queue, time out or block the editor |

**Choose simple n8n 3** for lead capture, notifications, CRM updates, scheduled reports, AI chat agents and most small business automation.

**Choose Workers Pro** for high volume webhooks, long running jobs, many simultaneous executions, heavy Code nodes, or a team depending on n8n every day.


## Deploy in minutes

1. Click **Deploy on Railway**.
2. Railway creates the services, private networking, volumes and generated secrets.
3. Open the n8n domain, create your owner account, then build or import your first workflow.

No required deploy fields. No database connection string to copy. No Redis password to invent.

## Build AI agents with chat

n8n includes **Chat Trigger** and **AI Agent** nodes. Connect your model provider, add tools and memory, then chat with an agent that can search, query APIs, update records, send messages or run multi step workflows.

Good first agents:

- Support assistant that answers from your docs and creates a ticket when unsure
- Sales assistant that qualifies leads and updates your CRM
- Operations assistant that checks orders, invoices or inventory
- Personal assistant that reads email, summarizes tasks and schedules follow ups

## Backups and safety

- Export important workflows regularly.
- Keep your n8n encryption key backed up. Credentials cannot be decrypted without it.
- Use Railway volume backups where your plan supports them.
- Test workflow changes before activating production webhooks.


## FAQ

**Why five services?** Main handles users and webhooks, worker executes, runner isolates Code nodes, PostgreSQL stores state, Redis queues work.

**When is simple n8n enough?** Personal and small business workflows with normal volume. Start simple and upgrade when queues or timeouts appear.

**Can it scale?** Yes, worker capacity is the scaling point for execution load. Watch database, Redis and memory as volume grows.

## Other n8n templates

- Simple cost effective n8n 3: https://railway.com/deploy/n8n-3-1?referralCode=gyhoiJ
- n8n Workers Pro queue mode: https://railway.com/deploy/n8n-workers-1?referralCode=gyhoiJ
- n8n 2 maintenance line: https://railway.com/deploy/n8n-2-1?referralCode=gyhoiJ

Keywords: n8n self hosted, n8n 3, n8n 2, n8n workers, n8n queue mode, n8n AI agent, n8n chat, workflow automation, Railway template.

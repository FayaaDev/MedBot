# MedBot

![MedBot banner: medical literature in Telegram, illustrated with research records and a paper plane](docs/assets/medbot-banner.svg)

MedBot is a Telegram bot for medical literature. It searches PubMed, PubMed Central (PMC), and optionally Web of Science. Subscribers can schedule digests or run one-time searches. An optional Python service turns selected references from a review article into a CSV for [ASReview](https://asreview.nl/).

[Using the bot](#using-medbot) · [Local setup](#run-locally) · [Deployment](#deploy) · [Tests](#run-tests)

## Using MedBot

Send `/join` to request access. Once an admin approves you, open `/menu` and choose a workflow:

| Workflow | What it does |
| --- | --- |
| **Cron** | Save keywords and a daily delivery time in `Asia/Riyadh`. Scheduled digests look back 14 days and skip records already sent for those keywords. **Run Now** searches saved keywords over a longer range. |
| **One-time** | Search temporary keywords over 30 days, 1 year, or 5 years. Results can include previously sent articles and do not change your saved settings or delivery history. |
| **Review Articles** | Send a text-based PDF, public article URL, or DOI, then enter reference numbers such as `15-25,31`. The processor sends a CSV back to Telegram. It expects bracket-numbered references and does not perform OCR. |

Use commas to combine terms and semicolons or newlines to separate searches. For example, `dengue, vaccine; malaria, treatment` runs two searches: **dengue AND vaccine** and **malaria AND treatment**.

See the [Worker guide](docs/worker.md#using-the-bot) for Telegram commands, ranking, and delivery behavior.

## Run locally

Install [Bun](https://bun.sh/) and Node.js 22 or later (required by Wrangler). From the repository root:

```bash
bun install --frozen-lockfile
bun run dev
```

In another terminal:

```bash
curl --fail-with-body http://localhost:8787/ping
curl --fail-with-body http://localhost:8787/health
```

These checks require no credentials. To exercise features that use external services, copy [`.env.example`](.env.example) to `.dev.vars` and fill in the relevant values from the [credentials table](docs/worker.md#3-deploy-the-worker-and-configure-credentials).

Wrangler uses local KV storage. The `/__scheduled` development endpoint checks for due schedules and can send Telegram messages if a bot token is configured.

## Deploy

- **Cloudflare Worker:** Follow the [Worker deployment guide](docs/worker.md#worker-setup) to set up KV, configure credentials, deploy, and register the Telegram webhook. The guide also documents the [HTTP API](docs/worker.md#http-api).
- **Review processor:** Follow the [Docker service instructions](asreview/README.md#docker-http-service) and [connect the processor to the Worker](docs/worker.md#review-processor-deployment). This service is only needed for **Review Articles** and is deployed separately.

## Run tests

```bash
bun run check
bun test
```

For the Python processor, install [uv](https://docs.astral.sh/uv/) and Python 3.13+, then run:

```bash
cd asreview
uv run --no-project python -m unittest test_asreview test_server -v
```

## Repository layout

| Path | Contents |
| --- | --- |
| [`src/index.js`](src/index.js) | Worker routes, Telegram flows, scheduling, and literature search. |
| [`wrangler.jsonc`](wrangler.jsonc) | Worker entry point, KV binding, cron trigger, and runtime defaults. |
| [`test/`](test/) | Worker regression tests. |
| [`asreview/`](asreview/) | Python reference extractor, HTTP service, Dockerfile, and tests. |
| [`docs/`](docs/) | Worker guide and design notes. |
| [`scripts/`](scripts/) | KV maintenance tooling. |
| [`Notification-main/`](Notification-main/) | Standalone notification bot with its own dependencies and deployment instructions. It is not part of the MedBot Worker or review processor. |

<div align="center">

# Otari on Render

Deploy **Otari**, Mozilla AI's OpenAI-compatible LLM gateway, on Render with the official `mzdotai/otari` image and managed Postgres for keys, budgets, and usage.

<p>
  <a href="https://render.com/deploy-template/api/github/start?template_repo=otari-render-template">
    <img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render" />
  </a>
</p>

<p>
  <a href="https://render.com">
    <img src="https://img.shields.io/badge/Render-Web%20%2B%20Postgres-46e3b7?logo=render&logoColor=white" alt="Render" />
  </a>
  <a href="https://github.com/mozilla-ai/otari">
    <img src="https://img.shields.io/badge/Upstream-Otari-111111?logo=github&logoColor=white" alt="Otari" />
  </a>
  <a href="https://hub.docker.com/r/mzdotai/otari">
    <img src="https://img.shields.io/badge/Image-mzdotai%2Fotari-2496ED?logo=docker&logoColor=white" alt="Docker image" />
  </a>
  <a href="https://mozilla-ai.github.io/otari/">
    <img src="https://img.shields.io/badge/Docs-mozilla--ai-0ea5e9" alt="Docs" />
  </a>
</p>

</div>

![Otari](./assets/hero.png)

## What This Template Shows

This repo packages Mozilla AI's official Otari image as a one-click Render Blueprint. No Python/uv monorepo build on Render.

| Piece | Role |
| --- | --- |
| **[Otari](https://github.com/mozilla-ai/otari)** | OpenAI-compatible gateway: 40+ providers, virtual keys, budgets, usage |
| **[mzdotai/otari](https://hub.docker.com/r/mzdotai/otari)** | Official gateway image |
| **[Render Web Service](https://render.com/docs/web-services)** | Runs the image (`runtime: image`) |
| **[Render Postgres](https://render.com/docs/postgresql)** | Durable keys, budgets, usage, pricing rows |

Bring at least one provider key. Point any OpenAI client at your `*.onrender.com` URL.

## Architecture

```mermaid
flowchart LR
  clients["Apps / OpenAI SDKs"] --> otari["otari<br/>mzdotai/otari"]
  otari --> db[("otari-db<br/>Postgres")]
  otari -.->|"provider keys"| providers["OpenAI / Anthropic / …"]
```

### How It Works

1. Click **Deploy to Render**. Render forks this template into your GitHub account and applies [`render.yaml`](./render.yaml).
2. On Apply, enter at least one provider key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `MISTRAL_API_KEY`, or `GEMINI_API_KEY`). Leave unused keys blank.
3. Render pulls `mzdotai/otari:0.2.0`, starts on port `8000`, and wires `OTARI_DATABASE_URL` from Postgres.
4. On first boot, `auto_migrate` + `bootstrap_api_key` create the schema and print a one-time `gw-…` API key in the logs.
5. Call `/v1/chat/completions` (or other OpenAI-compatible routes) with that key.

| Resource | Type | Plan | Notes |
| --- | --- | --- | --- |
| `otari` | Web (`runtime: image`) | **starter** | Health check `/health`; pinned `0.2.0` |
| `otari-db` | Postgres 16 | **basic-256mb** | Private (`ipAllowList: []`) |

Default region: **oregon**. Keep both resources in the same region. Previews are off. This Blueprint does not include optional tool backends (code-exec, web search, guardrails).

## Quick Start

### Prerequisites

- A [Render account](https://dashboard.render.com/register?utm_source=github&utm_medium=referral&utm_campaign=ojus_demos&utm_content=readme_link)
- At least one LLM provider API key

### Deploy

1. Click **Deploy to Render** above and fork into your GitHub account.
2. On Apply, set at least one provider key. Confirm `otari` (Starter) and `otari-db` (Basic-256mb).
3. Wait until both are **Live** (~3–6 minutes; first image pull can take longer).
4. Open the `otari` service **Logs**, copy the bootstrap `gw-…` key printed once on first startup.
5. Hit health, then call the gateway with your OpenAI client pointed at the service URL.

Health check:

```bash
curl -sS https://<your-otari-service>.onrender.com/health
```

Smoke chat (replace URL, key, and model):

```bash
curl -sS https://<your-otari-service>.onrender.com/v1/chat/completions \
  -H "Authorization: Bearer gw-…" \
  -H "Content-Type: application/json" \
  -d '{"model":"openai:gpt-4o-mini","messages":[{"role":"user","content":"hi"}]}'
```

## Features

| Feature | Description |
| --- | --- |
| **Official image** | Uses maintained `mzdotai/otari` tags; no source build |
| **Managed Postgres** | `OTARI_DATABASE_URL` wired via `fromDatabase` |
| **One-click Blueprint** | Web + Postgres via `projects` / `environments` |
| **Bootstrap API key** | First-boot `gw-…` key in logs (`OTARI_BOOTSTRAP_API_KEY`) |
| **Auto migrate** | Schema ready on startup (`OTARI_AUTO_MIGRATE`) |
| **Pinned by default** | Image set to `0.2.0`; bump deliberately |

## Configuration

| Variable | Source | Description |
| --- | --- | --- |
| `PORT` / `OTARI_PORT` | Wired | `8000` (Otari listen port; both set for Render's scanner) |
| `OTARI_HOST` | Wired | `0.0.0.0` |
| `OTARI_DATABASE_URL` | Wired | From `otari-db` connection string |
| `OTARI_MASTER_KEY` | Auto-generated | Management / admin secret |
| `OTARI_REQUIRE_PRICING` | Wired | `false` for env-only deploys without a pricing table |
| `OTARI_AUTO_MIGRATE` | Wired | `true` |
| `OTARI_BOOTSTRAP_API_KEY` | Wired | `true` (prints first-use `gw-…` key once) |
| `OPENAI_API_KEY` | Optional (`sync: false`) | OpenAI provider |
| `ANTHROPIC_API_KEY` | Optional (`sync: false`) | Anthropic provider |
| `MISTRAL_API_KEY` | Optional (`sync: false`) | Mistral provider |
| `GEMINI_API_KEY` | Optional (`sync: false`) | Gemini provider |

See [`.env.example`](./.env.example) and upstream [configuration docs](https://mozilla-ai.github.io/otari/configuration/).

### Pin or float the image

```yaml
# render.yaml
image:
  url: docker.io/mzdotai/otari:0.2.0
  # floating:
  # url: docker.io/mzdotai/otari:latest
```

`autoDeployTrigger: off` so tag edits do not redeploy until you choose **Manual Deploy**.

## Cost

| Resource | Approx. monthly |
| --- | ---: |
| Web service (Starter) | ~$7 |
| Postgres (`basic-256mb`) | ~$6 |
| **Total** | **~$13** |

Provider tokens are billed by your LLM vendors. Starter is usually enough for light gateway traffic; raise the web plan if you see OOM or sustained CPU pressure.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Health check fails / no open ports | Confirm `PORT` and `OTARI_PORT` are both `8000`. Check logs for migrate errors. |
| No bootstrap `gw-…` key | Look at **first** deploy logs only; key is printed once. Or create a key via management APIs with `OTARI_MASTER_KEY`. |
| Provider errors / empty model | Set at least one provider key in Dashboard → Environment. |
| Pricing / require_pricing failures | Blueprint sets `OTARI_REQUIRE_PRICING=false`. Add pricing via API or `OTARI_CONFIG_YAML` when ready. |
| Image pull failures | Confirm `mzdotai/otari:0.2.0` on [Docker Hub](https://hub.docker.com/r/mzdotai/otari/tags). Retry deploy. |

## Project Structure

```
render.yaml       Render Blueprint (image + Postgres)
README.md         This file
LICENSE           MIT (template wrapper)
.env.example      Optional local / env notes
assets/           Hero / logo
```

## Learn More

**Render:**
- [Web Services](https://render.com/docs/web-services)
- [Deploy an image](https://render.com/docs/docker#deploy-an-image)
- [PostgreSQL](https://render.com/docs/postgresql)
- [Blueprints](https://render.com/docs/infrastructure-as-code)
- [Deploy to Render button](https://render.com/docs/deploy-to-render-button)

**Otari:**
- [Upstream repo](https://github.com/mozilla-ai/otari)
- [Documentation](https://mozilla-ai.github.io/otari/)
- [Docker Hub](https://hub.docker.com/r/mzdotai/otari)
- [Configuration](https://mozilla-ai.github.io/otari/configuration/)

## License

[MIT](LICENSE) for this template wrapper.

Upstream [Otari](https://github.com/mozilla-ai/otari) is Apache-2.0. Star that repo if this helped.

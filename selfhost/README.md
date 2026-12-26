# Plugsky Web — self-host pack (Open WebUI)

Run a full chat web UI against the Plugsky API in one command. Open WebUI is
preconfigured for Plugsky; there is nothing else to set up.

## Quick start

```bash
export PLUGSKY_API_KEY="sk-live-..."   # don't have one? https://plugsky.com/free-api-key
docker compose up -d
```

Open http://localhost:3000, create your local Open WebUI account (the first
account becomes admin), pick a Plugsky model, and chat. Model list comes live
from `GET https://api.plugsky.com/v1/models`.

To use a different host port: `OPENWEBUI_PORT=8080 docker compose up -d`.

## How it works

The compose file starts Open WebUI with:

- `OPENAI_API_BASE_URL=https://api.plugsky.com/v1` — Plugsky's OpenAI-compatible API
- `OPENAI_API_KEY=$PLUGSKY_API_KEY` — your own Plugsky key, read from your shell/`.env`

Your key stays on your machine: Open WebUI (running locally) calls
api.plugsky.com directly. Chat data is stored in the local `open-webui` Docker
volume on your machine.

## Stop / remove

```bash
docker compose down       # stop, keep your local data volume
docker compose down -v    # stop and delete local Open WebUI data
```

## Notes

- Open WebUI is third-party open-source software under its own licence; this
  pack is only configuration for it.
- Prefer no install at all? Use the hosted app instead: https://plugsky.com/app
  (bring your own key; it runs entirely in your browser).
- Source configs for many other tools: the Plugsky agent-configs pack
  (github.com/coinplannet/plugsky-agent-configs).

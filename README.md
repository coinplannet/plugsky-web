# Plugsky Web

The browser client served at [plugsky.com/app](https://plugsky.com/app) —
chat with every Plugsky model from a single static page.

**Bring your own key, and it never leaves your browser.** The page talks
directly to `https://api.plugsky.com`; your API key is kept only in your
browser's localStorage and is sent only to the Plugsky API. There is no
Plugsky web server in between.

## Usage

Open `index.html` in any modern browser (or serve this folder with any
static file server), paste your Plugsky API key (`sk-live-…`) when asked,
pick a model and start chatting. Replies stream in live, and each reply
shows the model that actually served it.

You can also just use the hosted version: <https://plugsky.com/app>

## Self-hosting with Open WebUI

Prefer a full-featured chat UI on your own machine? The [`selfhost/`](selfhost/)
folder contains a ready-made Open WebUI (Docker Compose) setup pre-wired to
the Plugsky API — see [`selfhost/README.md`](selfhost/README.md).

## Contributing

Issues and pull requests are welcome. The client is intentionally a single
self-contained `index.html` with no build step and no dependencies — please
keep it that way, and never commit API keys or other secrets.


## Links

- Website: https://plugsky.com
- Pricing: https://plugsky.com/pricing
- API docs: https://plugsky.com/docs
- Downloads: https://plugsky.com/downloads

## License

MIT — Copyright (c) 2026 Plugsky Inc.

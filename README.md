# MakanAgent SG

![MakanAgent SG banner](docs/banner.png)

Live: https://mohammadharrisbin.github.io/makan-agent/

Chat your craving and get Singapore dining picks, grounded in Qloo Taste AI. Built for the Qloo Agentic Hackathon.

## What it does

- Type a craving (for example "spicy halal dinner") or pick a cuisine chip.
- Resolves cuisine tags with Qloo `/v2/tags`, then ranks places with Qloo `/v2/insights`.
- Demo mode works with no key and uses bundled fallback data.
- Your Qloo API key stays in your browser. It is never committed.

## Screenshots

![Home screen](docs/screenshots/01-home.jpg)

![Demo results](docs/screenshots/02-results.jpg)

## Try it

- Live: https://mohammadharrisbin.github.io/makan-agent/
- Local: open `index.html`, or run `python3 -m http.server` in this folder.

Demo mode needs no key. For live results, paste a Qloo hackathon API key in the app.

## How it works

Cuisine chip -> Qloo `/v2/tags` resolve -> `/v2/insights` with `filter.type=urn:entity:place` -> ranked place cards. The key is sent in the `X-Api-Key` header. An offline demo fallback is included.

## Stack

Vanilla JavaScript, HTML and CSS. No build step. Hosted on GitHub Pages.

## License

MIT

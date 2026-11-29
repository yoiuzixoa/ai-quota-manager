# AI Quota Manager （AI 额度管家）

A single-file web app that tracks all your AI service quotas in one place — balances, expiry dates, and a suggested "spend order" so nothing goes to waste.

Built for the Kiroween 2026 hackathon (Frankenstein category): stitching together scattered quota trackers, expiry reminders, and spend-order logic into one page.

## Features

- **Quota cards** for each AI service: total quota, used amount, remaining balance, progress bar, expiry / reset date with countdown.
- **Suggested spend order**: unstable third-party credits first, then nearest expiry — so the credits most likely to vanish get used first.
- **Daily-reset group**: quotas that reset every day are grouped separately.
- **Add / edit / delete cards** with name, source tag (official / third-party / daily), total, used, and expiry.
- **Local-only storage**: everything lives in your browser's `localStorage`. No backend, no account, and **no API keys are ever stored** — only balances and dates.

## Run it

Just open `index.html` in any modern browser. No build step, no server, no dependencies.

## License

MIT

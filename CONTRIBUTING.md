# Contributing to CulinAIry

Thanks for helping improve CulinAIry. The project is maintained by [Humza Butt](https://github.com/Hum2a).

By participating, you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## What to work on

- Bug fixes in recipe generation, sign-in, saved recipes, or the meal planner
- Clearer setup and deployment notes
- Small UI improvements that keep the current React and Tailwind styles

Open an issue before a large change so the approach can be agreed.

## Development setup

See [Getting started](README.md#getting-started) in the README, and [docs/development.md](docs/development.md) for how the client and server fit together.

- Use Node.js 18 or newer.
- Keep secrets in untracked `.env` files and a local Firebase service-account JSON. Never commit them.
- The client calls a fixed API host in source. If you point it at a local server, say so in the pull request.

## Pull requests

1. Fork the repository and branch from `master`.
2. Keep the change focused. Documentation-only pull requests are welcome.
3. Run the client (`npm start` in `client/`) and, if you touched the API, the server (`npm run dev` in `server/`).
4. Fill in the pull request template: what changed, how you tested it, and that no secrets are included.

`client/npm test` runs Create React App's test runner. `server` has no automated test suite; `npm test` there exits with an error on purpose.

## Commit style

Write the subject in the imperative mood and mention the area you touched, for example `Document local Firebase credentials`. Match the tone of recent history: short, specific subjects.

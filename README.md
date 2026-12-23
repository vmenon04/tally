# tally

[![CI](https://github.com/vmenon04/tally/actions/workflows/ci.yml/badge.svg)](https://github.com/vmenon04/tally/actions/workflows/ci.yml)

A personal finance tracker that keeps your money in a plain-text
[Beancount](https://beancount.github.io/) ledger you own.

- Brings in your bank and card transactions through
  [SimpleFIN Bridge](https://bridge.simplefin.org), including pending ones.
- Sorts them into your budget categories with simple rules, or with Claude if you have
  [Claude Code](https://claude.com/claude-code).
- Checks itself: every transaction once, and each account's balance against the bank's.
- Shows the ledger in [Fava](https://beancount.github.io/fava/), and writes a weekly summary of
  your spending against your plan.

Optional extras: an emailed weekly summary, push notifications to your phone, a web and phone UI
through [Sure](https://github.com/we-promise/sure), and running it all on a home server.

![The made-up demo in Sure: a month's income flowing into spending categories](docs/images/sure-demo.png)

*The made-up demo in Sure, the optional web and phone app. Without it, you browse the same
ledger in Fava.*

## Try it with made-up data

To look around first, or to record a demo without showing your own money, make a folder of
invented accounts and transactions and point tally at it. You need git and
[uv](https://docs.astral.sh/uv/):

```sh
git clone https://github.com/vmenon04/tally.git
cd tally
uv sync
uv run python demo/make_demo.py /tmp/tally-demo
export TALLY_DATA_DIR=/tmp/tally-demo TALLY_SECRETS_DIR=/tmp/tally-demo/secrets
uv run tally summary
uv run tally fava
```

Fava then serves the ledger at http://localhost:5000 until you stop it with Ctrl-C.

Nothing in it is real, and it never touches your `data/` or `secrets/`.

To see it in Sure as well, add `--sure` (it needs [Docker](https://www.docker.com)):

```sh
uv run python demo/make_demo.py --sure /tmp/tally-demo-sure
```

That starts a Sure of its own in Docker at http://127.0.0.1:3201, apart from any real one, and
fills it through the same sync. Sign in as `demo@example.com` with the password `tally-demo`.
The script prints the command that removes it afterwards.

## Get started

You need git, [uv](https://docs.astral.sh/uv/) and a SimpleFIN Bridge account. Clone tally as
above, then in its folder:

```sh
cp -R example data
```

Then follow [Getting started](docs/getting-started.md) to link your accounts and run your first
sync. It takes about half an hour.

## Docs

- [Getting started](docs/getting-started.md): set it up on your own computer
- [Reference](docs/reference.md): commands, settings, secrets, ledger metadata, rules
- [Where transactions come from](docs/transactions.md)
- [The Beancount ledger](docs/ledger.md): categories, your plan, goals, investments, Sure
- [Weekly summary](docs/summary.md)
- [Pending purchases and notifications](docs/notifications.md)
- [Running on a server](docs/server.md): scheduled syncs, Sure, backups
- [Architecture](docs/architecture.md) and [Development](docs/development.md)

I built tally for my banks and my server, but nothing about them is in the code: your settings,
secrets and accounts all live in your own `data/` and `secrets/` folders. It's shared as is,
under the MIT license. Each version tag gets a Docker image, `ghcr.io/vmenon04/tally:<version>`,
published by CI; `main` is what's current.

---
description: A personal finance tracker that keeps your money in a plain-text Beancount ledger you own, filled from your banks and checked against them.
---

# How tally works

tally is a personal finance tracker that keeps your money in a plain-text [Beancount](https://beancount.github.io/) ledger you own. It brings in your bank and card transactions, sorts them into your budget categories, checks itself against your banks, and tells you each week how your spending compares with your plan.

The rest of the documentation covers each part in detail: a [quick start](../README.md), [getting started](getting-started.md), [where transactions come from](transactions.md), [the ledger](ledger.md), [the weekly summary](summary.md), [pending purchases and notifications](notifications.md), [running it on a server](server.md), the [reference](reference.md), [architecture](architecture.md) and [development](development.md).

## The idea

Budgeting apps keep your history in their own database, in their own format, for as long as they exist. tally keeps it in a few text files you can read, edit, search and put in git. The app is only the plumbing that keeps those files up to date and correct.

## From the bank to the ledger

1. **Fetching.** [SimpleFIN Bridge](https://bridge.simplefin.org), a read-only service of about $15 a year, holds the connections to your banks. Each `tally sync` asks it for the last 14 days of transactions, pending ones included, plus each account's balance and any brokerage holdings. tally holds only a read-only access URL, which it never prints or logs.
2. **Once and only once.** A row counts as already stored when a stored row of the same account has the same posted date and amount. Every answer from the bridge is kept on disk, so the database can be rebuilt from it.
3. **Categorizing.** New transactions are sorted by simple rules first. Categories you set in the ledger become rules. A merchant no rule covers can be categorized by Claude, if you use [Claude Code](https://claude.com/claude-code).
4. **Writing.** Posted transactions are appended to the ledger. Purchases still pending go in a separate file that is rewritten on every sync, so they show up at once but never pile up.
5. **Checking.** Every sync confirms that each bank row is in the ledger exactly once, that Beancount's own checker passes, and that each account's balance matches what the bank reports. Anything off appears in the sync's output, the weekly summary and a notification.

## What you get out of it

- **The ledger itself,** browsable and editable in [Fava](https://beancount.github.io/fava/), Beancount's web interface.

  ![The made-up demo in Fava: monthly income and spending by category](images/fava-demo.png)

- **A weekly summary** of the week's purchases against your plan, each category's month so far, what to look out for, and what's coming up. It can be emailed, and Claude can add a short note of advice and, once a month, a review of the month before.
- **Push notifications** to your phone through [ntfy](https://ntfy.sh): new pending purchases, a bank that needs you to sign in again, a balance that doesn't match, a bridge that has stopped answering. They carry headlines and counts only, never merchants or amounts.
- **Optionally, a web and phone app,** [Sure](https://github.com/we-promise/sure), kept in step with the ledger, with a chat that answers questions from your ledger.

  ![The made-up demo in Sure: a month's income flowing into spending categories](images/sure-demo.png)

## What leaves your machine

Your banks' data reaches tally through SimpleFIN Bridge. The ledger stays in your own folders, or in a git repository you choose. If you use Claude, the summary's figures (or, for the monthly review, the ledger's numbers written out as sentences) go to Anthropic. A note or review that quotes a dollar amount those figures don't contain is refused, and the summary goes out without it. Notifications carry no merchants or amounts.

## Where it runs

On your own computer, tally is a command you run when you like. On a home server it runs in Docker, syncing every two hours and emailing the summary on Sunday evenings. The containers run as a user with no login, no sudo and no Docker access, and can write only to tally's data folder. See [running it on a server](server.md).

The code is open source under the MIT licence: [github.com/vmenon04/tally](https://github.com/vmenon04/tally). Each version tag gets a Docker image, `ghcr.io/vmenon04/tally:<version>`, published by CI; `main` is what's current.

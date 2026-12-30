# SettleDesk

**Money in. Clarity out.** A merchant workbench demo: invoices, payments, pending funds, partial refunds and payout recovery.

[Open the live demo](https://pushpendramishra35.github.io/settledesk-demo/) · [Five-minute walkthrough](docs/demo.md)

![Desktop workbench](docs/screenshots/desktop.jpg)

## What you can try

Create an invoice, confirm a synthetic payment, release its pending funds and issue a partial refund. Review a failed payout destination and follow its retry to confirmation. Replay a provider event without duplicating funds. Search payments, export CSV, inspect balanced ledger entries and download an HTML receipt.

The demo runs entirely in your browser. Each visitor gets their own sample data, and Demo controls has a reset.

## How it's built

- React and strict TypeScript, with Zod checks on commands and saved data.
- Integer USD minor units, reservation accounts and balanced double-entry transactions.
- A repeated request or event is recognised and doesn't move funds twice.
- A failed command leaves the previous state untouched. Failed payouts and their retries stay separate.
- Native HTML dialogs with Escape and focus return, and reduced-motion styles.

![Mobile payment sheet](docs/screenshots/mobile-sheet.jpg)

## Scope

This is a portfolio sample by [Pushpendra Mishra](https://pushpendramishra35.github.io/aboutme/), made for conversations about merchant dashboards, payment operations and frontend work. One synthetic merchant, USD only, sample data. No real charges, bank connections, KYC checks or compliance claims.

This repository holds the built demo. The source code is private. Licences of the included libraries are in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).

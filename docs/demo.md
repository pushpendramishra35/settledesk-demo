# A five-minute walkthrough

## Collect a payment

Create an invoice for Cedar Workshop, amount $100, description “December design sprint”. Start its demo payment. Processing has not moved any funds. Confirm payment under Demo processor actions. The illustrative fee is $3.20; $96.80 is pending. Release pending funds to make that net amount available.

## Reserve and confirm a partial refund

Issue a $20 refund on the new payment. It remains processing and reserves $20 from available funds. Expand Demo processor actions and confirm the refund. The payment becomes partially refunded, the original gross stays $100, and the confirmed refund becomes $20. Download its HTML receipt to inspect the explicit breakdown.

## Recover a failed settlement

Review the failed $1,480 payout from Overview. Confirm the synthetic destination, then retry. A new attempt is in transit; the original failure is preserved. Confirm the new payout to simulate bank delivery. A second retry on the original failure is refused.

## Inspect resilience

Demo controls can replay the last event with its original identity. The version, balances and history remain unchanged. It can also try settling the seeded processing payment before capture, which is rejected without mutation. Activity shows events and the underlying balanced entries. Two tabs share one browser workspace and serialize competing commands.

## Start over

Export the ledger if needed, then choose Reset synthetic workspace in Demo controls and type RESET. Reset affects only this site’s synthetic data, not a real customer or account.

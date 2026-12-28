# Vyldor

[Vyldor](https://www.vyldor.com/?from=githubprofile) helps teams that sell AI subscriptions compare each customer's payment with the cost of serving them. [Check one customer in your browser](https://vyldor.github.io/voice-ai-margin/quick.html) with just the monthly payment and AI cost. No account or file needed.

For a recurring check, [run a monthly report on your own SQLite data](https://github.com/Vyldor/ai-usage-cap-replay/blob/main/MONITOR.md). It reconciles two closed months and counts loss-making accounts even when the business is profitable overall.

### Did all of your extra minutes make it onto the invoice?

[Check one invoice](https://vyldor.github.io/voice-ai-margin/recovery.html) or [connect Vapi and Stripe locally](https://github.com/Vyldor/ai-usage-cap-replay/blob/main/RECOVERY.md). Pool minutes across dedicated assistants and subtract the included allowance and free minutes. The monitor flags discrepancies for review without changing the invoice.

### Are long calls eating the monthly fee?

[Compare two voice AI accounts](https://vyldor.github.io/voice-ai-margin/#compare) · [Source and tests](https://github.com/Vyldor/voice-ai-margin)

Suppose an AI receptionist sells for $49/month. At an illustrative $0.10 per minute, 100 calls averaging two minutes leave $29 after usage. At eight minutes the same number of calls leaves a $31 loss. The calculator finds the break-even duration and ranks accounts from two pasted columns. It also [runs offline](https://github.com/Vyldor/voice-ai-margin/releases/tag/v1.0.0).

### Will a monthly request cap hold up next month?

[Reproduce a 1,056,000-request replay](https://github.com/Vyldor/ai-usage-cap-replay)

We tested a $29 subscription and a 1,200-request cap on a public trace. In this simulation, the share left after model costs dropped from 50.21% to 34.51% the following month. The code, assumptions and data source are linked in the repository. The prices and margins are simulated.

### Which subscriptions cost more than customers pay?

[Open the interactive example](https://www.vyldor.com/sample?from=githubprofile) · [Check a month locally](https://www.vyldor.com/check?from=githubprofile)

Try changing prices for 100 fictional customers. For your own business, compare payments and AI costs for the same month. Use anonymous account IDs.

Questions about a spending limit? Write to [hello@vyldor.com](mailto:hello@vyldor.com) with a fictional example. Keep API keys, invoices and customer information private.

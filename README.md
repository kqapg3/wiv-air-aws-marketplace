# wiv.ai AWS Marketplace Pricing: Why Two Wiv AIr Listings Quote $5 per Seat Differently, Is It Hourly or Monthly, and Does the $100,000 Annual Subscription Apply to You? (Billing Dimensions, Refunds, and Limits Compared)

wiv.ai AWS Marketplace pricing comes down to which of two listings you open at checkout. One sells Wiv AIr at **$5.00 per user per hour** with no end date. The other sells the same product at **$5.00 per user per month** and adds a **$100,000 annual subscription** for a one-year term. Both pages are live, both describe AI spend management, and neither acknowledges the other's numbers.

What follows is what each page actually states, what a first year costs under each structure, and the operational limits that the feature bullets leave out.

> **Quick take:** note the listing ID on the page before you click Subscribe. A 50-seat team on the annual-subscription listing pays roughly **$103,000 in year one** by the page's own arithmetic, most of it platform fee rather than seats. The hourly listing meters every provisioned seat continuously, so a seat left running for a month prices out nothing like $5. 👉 [Check the current Wiv AIr AWS Marketplace offers](https://wivy.ai/?ref=likk)

## Wiv AIr on AWS Marketplace: every billing dimension, side by side

| Listing | Billing dimension | Price | Commitment | Refund | Offer page |
| --- | --- | --- | --- | --- | --- |
| Wiv AIr (prodview-4heuqpkbkye4q) | Users Seat | **$5.00 per user / hour** | No end date, cancel anytime | No refunds | [View this listing](https://wivy.ai/?ref=likk) |
| Wiv AIr (prodview-bmpzk44fbd5ro) | Users Seat | **$5.00 per user / month** | Tied to the annual term below | No refunds | [View this listing](https://wivy.ai/?ref=likk) |
| Wiv AIr (prodview-bmpzk44fbd5ro) | Annual Subscription 1 Year | **$100,000.00** | One-year term | No refunds | [View this listing](https://wivy.ai/?ref=likk) |

Prices above come from the two Wiv AIr listings on AWS Marketplace reviewed for this article. The first listing carries a single dimension and no free-trial flag. The second carries a Free Trial / AWS Free Tier badge, though the page does not state the trial length, what happens when it ends, or whether the annual subscription starts on day one.

### Listing A: hourly seats, open-ended

The page is explicit about metering. Charges accrue per user seat per hour, they begin when a seat is provisioned and stop when it is removed, and billing is based only on seats rather than on monitored AI spend or the number of connected providers. Subscriptions have no end date and may be canceled at any time. There is no refund policy beyond "There are no refunds available," and no annual or trial option is listed.

A seat is defined as one person who accesses the platform: the people who build workflows, review dashboards, or approve automations. At $5 per seat per hour, a seat left provisioned for a 730-hour month comes to **$3,650**. Fifty such seats would run about $182,500 a month. That is arithmetic on the published rate, not a quote, and it is the reason the hourly listing rewards provisioning seats narrowly and turning them off.

### Listing B: monthly seats plus a six-figure commitment

Here the seat rate is $5 per user per month, and a second dimension, a one-year annual subscription at $100,000, bills alongside it. Wiv's own description says the two dimensions work together: the seat charge covers each licensed user, and the annual subscription sets the overall commitment period. The page also notes there are no agents or gateways to install, and repeats the no-refunds policy.

Running the page's numbers:

| Licensed seats | Seat fees, year 1 | Annual subscription | Year-1 total |
| --- | --- | --- | --- |
| 50 | $3,000 | $100,000 | **$103,000** |
| 500 | $30,000 | $100,000 | **$130,000** |

At 50 seats the subscription accounts for 97% of the bill. At 500 it is still 77%. Wiv describes Wiv AIr's range as a 50-person startup up to a 500-person engineering organization, so across the product's stated sweet spot the fixed annual dimension, not the per-seat rate, is what you are actually buying.

### A different listing with three tiers is not Wiv AIr pricing

Separate AWS Marketplace pages for Wiv's FinOps automation platform carry tiered monthly plans: Starter at $6,000/month with up to $5M managed cloud spend, 10 workflows and 100 executions; Pro at $15,000/month with up to $15M, 20 workflows and 300 executions; Premium at $45,000/month with up to $50M, 30 workflows and 600 executions. The Token Ledger, which documented those tiers, notes it is not stated whether Wiv Air or its AI cost features are included. Budgeting Wiv AIr from those numbers would be guesswork.

👉 [Compare the Wiv AIr offer pages directly](https://wivy.ai/?ref=likk)

## What Wiv AIr does, in plain terms

You connect the AI tools your organization already pays for, and the platform shows usage and cost broken down by person, team, model and vendor. Two figures sit side by side on every view: list value, meaning what the usage would cost at published rates, and charged cost, meaning what you were actually billed. That comparison is where billing discrepancies surface, and it is the part finance teams tend to care about most.

License waste detection uses seat prices you enter rather than vendor list prices, so it works off your negotiated rates. Reporting runs by team, and the example workflow Wiv gives is straightforward: connect tools, set a seat price per tool, generate a monthly chargeback report for each business unit. Every view carries a data-freshness indicator.

Supported connections include OpenAI, Anthropic, Cursor, Amazon Bedrock, Azure OpenAI and Vertex AI. The product is built for organizations consolidating spend across several AI vendors, which is also the situation that makes the problem real: in a survey of nearly 400 businesses reported by The Wall Street Journal, only 11% could accurately forecast their AI spending.

## Budget enforcement: what happens at 70% and at the cap

Wiv AIr does not sit in the request path. It connects through provider APIs, installs no gateway or proxy, and adds no latency to AI requests. Enforcement therefore runs on usage the platform has already seen.

At 70% of an employee's allocated budget, the platform can restrict access to premium models while leaving cheaper ones available. At the spending cap, it pauses the associated access through the provider's API, at employee or API-key level. Managers can move unused budget between people and teams, and top-up requests route through approval workflows in Slack, Microsoft Teams, email or Jira, configured by the organization. A Cursor extension shows developers their own usage and remaining budget inside the editor.

For Amazon Bedrock the mechanics are documented in more detail, and they are worth reading before you assume real-time control. The connector reads new invocation logs every 15 minutes and prices each call at public list rates. Billed amounts, including discounts and private pricing, arrive once a day at 06:00 UTC from the Cost and Usage Report, and the day's estimate is scaled to match the invoice. A spend change applies after the next sync. Denials are written as an IAM policy attached to Identity Center permission sets, which means users reaching Bedrock through other IAM roles are attributed but never blocked, and a person with no known session cannot be denied yet. In "Record only" mode the platform reports spend and denies nobody.

A third-party review scores Wiv AIr's hard budgets as partial for exactly this reason: it is closed-loop at the provider API, but the loop closes on reported usage.

## Four limits to weigh before you subscribe

**FOCUS works in one direction only.** Wiv AIr ingests Azure FOCUS cost exports, delivered as daily Parquet files. A FOCUS export out of the platform is not documented. If your FinOps pipeline expects standardized AI cost data downstream, confirm this first.

**EU data residency is unconfirmed.** GDPR compliance is claimed, but no EU hosting option appears in public documentation. Organizations with a residency requirement should get the hosting region confirmed in writing by support@wiv.ai.

**Nothing is refundable.** Both listings state "There are no refunds available." A trial, a demo, or a small pilot is the only way to test the fit.

**There are zero public reviews.** Both listings show 0 ratings and 0 reviews. The only named production reference is Amdocs, whose cloud center of excellence director describes governing AI usage "across tens of thousands of users" with centralized budgets, alerts and approval workflows. Wiv's broader customer list includes Check Point and Cyera, and the company holds AWS Generative AI Competency status.

On the privacy side the architecture is narrow by design: Wiv AIr stores usage metadata only, never prompts or source code, and runs as multi-tenant SaaS on AWS. The platform meets SOC 2 and ISO 27001. For teams worried that a cost tool becomes another place sensitive content lives, that is a genuine advantage.

## Who Wiv AIr fits, and who should keep looking

It fits organizations running several AI vendors at once that need per-person, per-team, per-model attribution and chargeback reports finance will accept, and that are comfortable with enforcement executed through provider APIs a few minutes behind actual usage. Consolidated AWS billing helps too: subscribing through Marketplace puts the cost on the AWS invoice rather than a separate procurement cycle, and AWS Marketplace accepts PNC Vendor Finance line-of-credit payments for select US customers, excluding Nevada, North Carolina, North Dakota, Tennessee and Vermont.

It does not fit teams whose problem is cloud spend rather than AI tool spend; that is a different Wiv product on a different listing. It does not fit anyone who needs request-level blocking in the path of the call, since Wiv AIr deliberately stays out of that path. It does not fit organizations that cannot buy without confirmed EU hosting. And it does not fit a small team that would have to sign the $100,000 annual subscription to get access at all, because at that scale the platform fee dwarfs the spend it manages.

## Pre-purchase checklist

1. Write down which listing ID your checkout page shows, and whether the annual subscription dimension is present.
2. Confirm whether the seat unit on that page is per hour or per month.
3. Confirm whether the annual subscription is mandatory or optional on the contract you are signing.
4. Get the free-trial length and the post-trial conversion rule in writing; the page does not publish them.
5. Accept that the refund policy is none, on both listings.
6. Ask support@wiv.ai about EU hosting if residency matters, and about FOCUS export if your pipeline needs it.
7. For hourly contracts, decide in advance who genuinely needs a provisioned seat, since charges run continuously.

## FAQ

**Is Wiv AIr free on AWS Marketplace?**
No. One listing carries a Free Trial / AWS Free Tier badge, but the page states no trial length and no post-trial terms. The other listing shows no trial at all.

**Does Wiv AIr store prompts or source code?**
No. It stores usage metadata only. Prompts, code and conversation content stay in your AI tools.

**Can I get a refund?**
No. Both listings state there are no refunds available.

**Does it block AI usage in real time?**
No. It sits outside the request path and acts through provider APIs on reported usage. The Bedrock connector syncs invocation logs every 15 minutes and reconciles against the daily Cost and Usage Report.

**Can I cancel anytime?**
The hourly listing says subscriptions have no end date and may be canceled at any time. The annual-subscription listing sets a one-year term; early-termination terms are not described on the page, so ask before signing.

**Which AI providers are supported?**
OpenAI, Anthropic, Cursor, Amazon Bedrock, Azure OpenAI and Vertex AI.

## Which offer to pick

If you need AI spend visibility for a team under 50 and can live with hourly metering, the hourly listing is the one to inspect, provided you provision seats only for people who actually use dashboards, workflows or approvals. If procurement requires a one-year contract and you want a trial period, the annual-subscription listing is the relevant page, but budget **$103,000 for 50 seats** and **$130,000 for 500 seats** in year one and check that the AI spend you are governing is large enough for that fee to be a rounding error. If you need request-level blocking, confirmed EU hosting, or a documented FOCUS export, settle those three questions with Wiv before any subscription starts, because nothing on either page commits them to it and nothing is refundable afterward.

👉 [Open the current Wiv AIr AWS Marketplace offer and confirm the billing dimensions at checkout](https://wivy.ai/?ref=likk)

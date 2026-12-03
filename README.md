# AI Chatbot Rebilling: Per-Message, Markup or Prepaid Wallet? What Each Model Costs You and How to Set It Up (With a CloseBot Plan Comparison)

Three billing models cover almost every AI chatbot reseller arrangement: a flat price per message, a percentage markup on what the platform charges you, and a prepaid wallet the client tops up. The one that quietly loses money is the flat rate. Your cost per message doesn't move when you set your client price below it, and you keep paying the platform for every message either way.

What follows is the margin math for each model, the real floor cost on CloseBot and on HighLevel, and the setup steps for both. Rates and plan details were checked against vendor documentation in November 2026.

> **Quick pick:** If you resell chat agents to small businesses and want the margin without chasing invoices, run a prepaid client wallet with a markup. On CloseBot's Agency plan you're billed **$0.012 per message** and set your own upcharge on messages, user seats and storage; the client's wallet pays you through your own Stripe account, and a separate agency wallet pays CloseBot. 👉 [Start a CloseBot agency account and set your first client rate](https://app.closebot.com/a?fpr=li87)
>
> Skip it if you only run agents for your own company. Rebilling sits behind the Agency plan, and the Business plan has no rebilling or white-label view at all.

## CloseBot's plans, side by side

| Plan | Who it's for | Message cost | What you get, and what's missing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Trying the builder, one-person shops, low volume | No platform fee to start; message responses are the ongoing charge | Build and run your own agent, no commitment | [Start free](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running agents for themselves | 500 messages included; pay more monthly to raise the ceiling; **2x overage** per message beyond it, drawn from your wallet | No rebilling, no white-label client portal | [Open a Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies selling done-for-you agents | **$0.012 per message**, rebillable at your own markup | Rebilling on messages, user seats and storage; white-label client portal; 7-day trial | [Start the 7-day Agency trial](https://app.closebot.com/a?fpr=li87) |
| **Growth** | Agencies needing SLAs, compliance, quarterly audits or high volume | Custom | Custom | [Ask about Growth pricing](https://app.closebot.com/a?fpr=li87) |

CloseBot doesn't publish a single monthly figure for Business or Agency, because the message ceiling you pick sets the price. The per-message rates in that table are the ones that decide your rebilling margin, so they matter more than the subscription line for anyone reselling.

## What each model does to your margin

| Model | What the client sees | Who absorbs the variance |
| --- | --- | --- |
| Fixed rate | The same dollar amount per message every cycle | You, whenever your cost per message exceeds the rate |
| Markup | Your cost multiplied by 1.5x, 2x, or whatever you set, so the bill moves with usage | The client |
| Prepaid wallet | A balance draining at your published rates | You front the platform cost; the client fronts you |

HighLevel runs the first two side by side. Under a markup model the sub-account is charged a multiplier on the actual token cost, and their bill tracks usage. Under a fixed-rate model the billing engine applies your flat price at charge time and skips the markup calculation entirely. Both are configured per product, so the same sub-account can pay a flat rate for Conversation AI and a markup for Voice AI. Changes apply to future charges only, and the invoice shows the product name and the cycle total without labelling which model was used.

CloseBot runs the third. You set an upcharge per rebilled item, the client's wallet is charged at those rates, and the wholesale cost comes out of your agency wallet. The two wallets are separate. Client top-ups pay you; they don't refill the balance that covers CloseBot's charges, so you fund that side yourself.

## What your floor cost per message actually is

CloseBot bills agencies **$0.012 per message** and lets you rebill that number at whatever markup you choose. That isn't your whole cost. CloseBot V2 runs on your own Anthropic or OpenAI API key, so the token bill for every conversation lands on your card separately from the $0.012. A markup that looks like 50% on the platform fee can land well under 50% once tokens come out of it.

Message counting adds a second variable. One message equals one segment by default, but agents built with the Agent Node bill token costs instead, which can mean several segments charged for a single message. A bot with a long instruction set and a dozen tools costs more per reply than a simple qualifier bot, and the client sees the same conversation either way. If you quote a flat rate, price it against your heaviest agent, not your simplest one.

One older CloseBot help article still quotes $0.006 per message. The plans page and the current agency rebilling documentation both say $0.012, so budget at $0.012 and confirm the figure in your own account before you publish client rates.

HighLevel's floor is different in kind. Conversation AI costs **$0.02 per message** sent to a contact or shown to a sub-account user as a suggestion, or **$49 per subaccount per month** for unlimited messages. That $0.02 includes the AI itself, so there's no separate token line to track. Rebilling is available on the $497 plan and on the $297 plan with a lower permitted markup.

Voice is messier. Per-minute rates from Retell AI, Vapi and ElevenLabs are quoted separately from telephony, the LLM and the voice, so the number on a pricing page is rarely the number on the invoice. Pull your real all-in cost per minute from a provider invoice before setting a client rate, and count demo and test calls, which use billable minutes too.

## Where the money leaks

**A fixed rate below cost.** On HighLevel, your agency is charged by the platform on actual token consumption no matter what you charge the sub-account. Set a flat rate under that cost and you absorb the difference on every transaction, with a negative margin on each one. The same arithmetic applies on CloseBot: the wholesale $0.012 and your token bill are due regardless of what the client wallet pays.

**Runaway usage.** A busy season or a large outbound campaign raises your provider bill before you invoice anyone. An analysis of voice AI rebilling from Voice AI Portal works through three arrangements with explicitly illustrative figures, not real quotes: at £0.12 a minute all-in, a flat £400 monthly plan leaves £40 of margin in a busy month, a plan with 2,000 overflow minutes leaves £740, and a client-pays-provider setup leaves a flat £300 either way.

**Cash flow timing.** You pay the provider on its schedule and the client pays you on yours. Prepaid wallets fix this on the client side; post-paid markups don't.

**Currency.** Retell AI, Vapi and ElevenLabs all quote in US dollars. If you bill in pounds or euros, a weaker home currency raises your cost per minute without raising your price, so build a buffer into the overflow rate.

**Payment processing.** Stripe's standard UK card rate was 1.5% + 20p when checked in November 2026, and Stripe Billing charges 0.7% of billed volume for usage-based invoicing. On a $0.024 message that's rounding. On a $400 monthly plan it comes straight out of a margin you already calculated tightly.

## The markup-versus-margin arithmetic that eats your spread

Markup is calculated on your cost. Margin is calculated on your price. A $0.10 cost sold at a 50% markup is $0.15. The same $0.10 cost sold at a 50% margin is $0.20. Same word, different number, and the gap is a third of your revenue.

| Cost | 50% markup | 50% margin | 100% markup |
| --- | --- | --- | --- |
| $0.10 | $0.15 | $0.20 | $0.20 |
| $0.012 (CloseBot) | $0.018 | $0.024 | $0.024 |

At CloseBot's $0.012, doubling to $0.024 is a 100% markup and a 50% margin at the same time. Decide which of those two you're quoting before a client asks, because "I add 50%" and "I keep 50%" produce very different invoices. 👉 [See the current CloseBot agency rate and start a trial account](https://app.closebot.com/a?fpr=li87)

## Setting up rebilling on CloseBot

1. Move onto an Agency plan. The 7-day trial covers the rebilling view; the Business plan doesn't have it.
2. Go to **Account Settings → Agency → Rebilling**.
3. Connect your Stripe account.
4. Toggle **Enable Rebilling** on. You can switch it off again later without losing the configuration.
5. Create a new customer in Stripe or select an existing customer object from the dropdown. If the client won't get a user seat but still needs to pay, generate a payment method link and send it over so they can add a card.
6. Set your upcharge for each rebilled item: message responses, user seats, storage. Rates can differ per client, so a high-touch account can carry a different markup from a self-serve one.
7. Fund the agency wallet to cover CloseBot's wholesale charges. Client wallet top-ups land in your Stripe account and don't top up the agency side.

Two items on that list are pure margin. CloseBot doesn't charge you for user seats or for knowledge-library storage, so whatever you bill for them is yours, and seats are charged to the client hourly so mid-month additions and removals settle correctly. Storage grows as clients upload their own documents, which means a client who uses the knowledge library heavily pays more without you renegotiating anything.

## Setting up rebilling on HighLevel

If you're on HighLevel instead, the sequence is shorter. Switch the sub-account into SaaS mode first, then open **Manage Client → Rebilling**, find Conversation AI, toggle it on, and set the slider. You can also configure it at the SaaS plan level so every sub-account on that plan inherits the same model, or from the AI Usage dashboard. Click **Save Markups** to apply. Validators block a fixed-rate setting with no amount and a markup setting carrying a stale fixed price, and the same configuration is available through the subscription plan and bulk rebilling APIs if you're provisioning at volume.

## Which model fits which client

- **Steady volume, one number on the invoice.** Fixed rate works, provided you price from your all-in cost plus tokens and leave a buffer for heavy agents. Small businesses on tight budgets tend to prefer this, and fewer billing questions is a real saving.
- **Seasonal or campaign-driven volume.** Bundle a set number of messages or minutes into a monthly plan and charge overflow above it. This keeps the busy month profitable instead of turning it into a loss.
- **Procurement that wants to hold the vendor contract.** Let the client pay the provider directly and charge a management fee. You give up usage margin and some control over the agent, and you stop carrying the provider risk.
- **Many small clients, no appetite for collections.** Prepaid wallets. The client funds before they consume, so a non-payer stops consuming instead of running up a bill you've already paid for.

## FAQ

**Can I run a flat rate on one product and a markup on another?**
Yes on HighLevel, which configures each AI product independently. On CloseBot you set a separate upcharge per rebilled item, so messages can carry one rate while seats and storage carry another.

**Do price changes affect invoices already issued?**
No on either platform. New rates apply to future charges only.

**What happens if my flat rate is lower than my cost?**
You absorb the difference and take a negative margin on that transaction. Neither platform adjusts your wholesale cost to match your client price.

**Will the client see my wholesale cost?**
HighLevel's invoice shows the AI product name and the cycle total without labelling the pricing model. CloseBot charges the client wallet at the rates you configure, so the $0.012 wholesale line isn't part of what they see.

**Is there a free trial?**
CloseBot runs a 7-day Agency plan trial that includes the rebilling and white-label views. The Free plan has no platform fee, and message responses are the ongoing charge.

## Pick the model before you pick the plan

- Under about 2,000 messages a month per client, and a single predictable line on the invoice matters: fixed rate, priced from $0.012 plus your token cost, not from what the agency down the road charges.
- Volume you can't forecast: included messages plus an overflow rate.
- A client who insists on holding the AI vendor relationship: they pay the provider, you charge a management fee and keep control of the agent build.
- Margin without collections work: prepaid wallet on CloseBot's Agency plan, where seats and storage are billable to the client at no cost to you.

Two things to confirm before you order. First, whether your agents will use the Agent Node, since token-based segment billing changes your cost per reply and makes flat rates riskier. Second, whether you need white labelling, because that sits on Agency and above, not Business.

👉 [Compare CloseBot's plans and start the 7-day Agency trial](https://app.closebot.com/a?fpr=li87)

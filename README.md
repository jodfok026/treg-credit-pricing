# treg free credit: how much you get, what $1 buys at real per-call prices, and what is never metered (no card required)

A new verified treg account gets **$1.00 of credit, once**, on its first eligible team, with no card required. After that dollar is spent, calls served on treg's own provider accounts come out of a prepaid balance, metered per call at the provider's own rate with 0% markup. No subscription, no seat, no monthly minimum to cancel.

The dollar is the smaller half of the free allowance. Calls made with a provider key your team registered are never metered, and neither are your own tools or most connected accounts, so a team can work for a while without touching the credit at all. Below: the conditions attached to the $1, what it covers at published rates, where the meter starts, and the limits that decide whether a runaway agent can drain a balance overnight.

> treg has no plans to pick between. You choose one number, the top-up amount. New verified accounts start with $1.00 free and no card, the team ceiling defaults to $5 a day, and metered calls return a 402 when the balance hits zero. 👉 [Create an account and claim the $1 credit](https://go.treg.to/frvps)

## There are no plans, only a top-up amount

treg's public pages don't state a minimum top-up. The open-source code defaults to a **$10 minimum and a $2,000 maximum per top-up**, suggests four amounts, and adds bonus credit of 5% to 15% on top-ups of $50 or more. The hosted service runs its own settings, so treat the ladder below as the shape of the offer and confirm the number on the billing page.

| Top-up (open-source default) | Bonus credit | What it buys you | Start |
| --- | --- | --- | --- |
| $10 | none | The code's default minimum; enough for thousands of cheap per-row calls | [Top up $10 and keep the $1 credit](https://go.treg.to/frvps) |
| $50 | 5%–15% promo credit | First tier that earns bonus credit | [Check the $50 bonus tier](https://go.treg.to/frvps) |
| $100 | 5%–15% promo credit | Mid tier, same bonus range | [Open the top-up screen](https://go.treg.to/frvps) |
| $200 | 5%–15% promo credit | Largest suggested amount | [See current top-up options](https://go.treg.to/frvps) |

Bonus credit is promotional. treg's terms say promotional, bonus and referral credit is never refundable and never redeemable for cash, so a $50 top-up does not turn into withdrawable money. It buys calls and nothing else.

## What the $1 free credit actually is

Four conditions decide whether you get it, and all four come from treg's own documentation.

- **Once per verified account.** Not once a month, not once a year.
- **First eligible team only.** Spinning up a second team does not mint a second dollar.
- **Aliases of one inbox share it.** Plus-addressing the same mailbox doesn't create a new account.
- **No card at signup.** The credit lands before any payment method exists.

There is also a referral side. treg's terms describe a partner offer under which a team arriving through a partner link gets **$5 of bonus credit, once, when its paid top-ups first reach $10**, and treg reserves the right to change or end the offer at any time. A third-party breakdown from September 2026 described the referral as $5 to each side once the referred team adds funds. The terms version is the one to rely on, and the $10 paid-top-up threshold is the part people miss.

## What $1 buys at published rates

treg shows each tool's price before the call, with the source and the date it was checked. Rates below come from the catalog as published in December 2026.

| What your agent calls | Published rate | Roughly what $1 covers |
| --- | --- | --- |
| X profiles and posts | from $0.0001 per success | ~10,000 calls |
| Open web and SEO results | under $0.0001 per result | 10,000+ results |
| Company data | from $0.000178 per call | ~5,600 calls |
| People and contact data | from $0.00038 per result | ~2,600 results |
| TikTok | from $0.0005 per success | ~2,000 calls |
| Instagram, YouTube, Douyin | from $0.001 per success | ~1,000 calls |

Those are floors, and floors are what make "how many calls does $1 buy" a bad question in the abstract. Real runs from treg's own receipts put the range in context:

- **50 keywords of research** (search ideas, volume, trend): $0.11
- **50 companies filtered into 20 deliverable leads**: $2.33, or $0.12 per lead
- **Instagram creator discovery**: $0.20, or $0.008 per creator
- **A Google Ads lookup**: $0.015. The same Meta lookup on a team's own Apify key: $0.00
- **A morning follower brief**: 50 new followers narrowed to 3 worth a hello and 1 decision-maker, 5 calls, $0.0025. Run daily for a month, about $0.08

So on cheap social and SEO endpoints, $1 stretches into the thousands of calls. On anything that ends in a verified contact record, it doesn't cover a single run: one 20-lead list at $2.33 already costs more than the free credit. Plan the $1 as a test budget for the cheap stuff, not as a free sample of the expensive stuff. 👉 [See per-tool prices before your agent spends anything](https://go.treg.to/frvps)

You may have seen a claim that $1 buys 5,000 API calls. That figure comes from a reseller README that prices every endpoint at SpyFu's roughly $0.0002 per row. It holds for cheap per-row SEO endpoints and for nothing else.

## What you never pay for

This is the part that keeps a small team at zero spend for weeks.

- **Your own provider keys.** treg uses your key first and never meters the call. If you already pay Hunter, SerpApi or an Apify actor directly, routing through treg costs nothing extra.
- **Your team's own registered tools, skills and vendor CLIs.** They go through the same endpoint and stay unmetered.
- **Connected accounts.** Google Analytics, Search Console, Google Ads, Business Profile, Tag Manager, Meta Ads, TikTok Ads, Microsoft Advertising, Pinterest, Snapchat, YouTube, LinkedIn, Slack, X, TikTok, Instagram and Facebook Pages are not billed.
- **X through treg's own X app is the exception.** X charges the app owner per use, so those calls are metered. Bring your own X developer app and it goes back to free.
- **Verified free public routes and catalog tools marked free**, such as company job boards on Greenhouse, Lever and Ashby.
- **Market data trial pools.** Finnhub runs 50 calls per team per day at no charge, Twelve Data 20, Tiingo 20. Past the allowance they return a 429.
- **Repeat questions.** After your team's first call on a question, an answer served from the team archive costs a tenth of the price, and is free if the original call used your own key. Teams can opt out of the archive.
- **Retries.** The same `Idempotency-Key` returns the stored answer and charges nothing.
- **Failed generation jobs.** Video and image tasks reserve their price upfront and release the whole hold when they fail or get moderated.

## Billing rules that change the invoice

| Rule | What it means for your balance |
| --- | --- |
| Billing unit | Per call, per returned row, per successful answer or per target such as a domain or keyword. A per-row price scales with the limit you send, so a large `limit` multiplies the charge. |
| Misses | Per-success tools cost nothing when they miss. Per-call tools bill every call, whatever comes back. |
| Failed calls | A 4xx or 5xx relayed from the provider is free. A per-call tool can still bill a 4xx caused by your own bad input. Credential and quota errors are never billed. |
| Routed tools | You pay the provider that answered, plus any provider tried before it that bills a miss. A **$1 per-call ceiling** caps the whole attempt by default. |
| Overflow relay | If treg's own provider account runs dry, a call may be served through a relay account at the relay's real price, flagged in the `X-Treg-Served-Via` header. `treg org overflow off` disables it. |
| Cost visibility | Every tool's price is in the catalog and returned by `catalog_get` before the call. Actual cost comes back in the `X-Treg-Cost-Micro` header or as `cost_usd` over MCP. |

## Limits that stop a runaway agent

The prepaid balance is the hard wall. When it runs out, metered calls return **402** with `balance_micro`, `estimated_cost_micro` and a `topup_url`. Calls on your own keys and tools keep working.

On top of the balance:

- **Team daily ceiling: $5 by default.** Metered calls are refused until the reset.
- **Member daily spend caps**, set by an admin, resetting at 00:00 UTC.
- **Per-call ceiling** via the `X-Treg-Route-Max-Cost` header. A call whose reservation would exceed it is refused before anything is charged.
- **Agent token limits** on which tools a token can reach and how many calls it can make.
- **Per-customer daily caps**, tagged by customer ID. treg calls these advisory, since concurrent calls can overshoot.
- **Auto top-up**, off until an admin turns it on and agrees to an amount, with a monthly cap and automatic shutdown after repeated card failures.

## After the free credit runs out

A few things worth knowing before a large top-up.

**Refunds.** treg's terms, last updated 20 November 2026, do not say whether unspent purchased balance can be refunded. Promotional, bonus and referral credit is explicitly never refundable. If a refund policy matters to your decision, ask before you pay: dev@treg.to handles billing questions.

**Early access.** The hosted service describes itself as early access, with no uptime commitment and no support commitment. Support answers by email with a stated aim of two working days, and bugs go to public GitHub issues. Liability is capped at the greater of what you paid in the previous 12 months or $100.

**Overflow pricing.** If treg's own account with a provider is exhausted, a relay can serve the call at the relay's real price, which may differ from the catalog price you saw. The `X-Treg-Served-Via` header tells you when that happened, and `treg org overflow off` prevents it. 👉 [Open treg and check the top-up screen before committing](https://go.treg.to/frvps)

**No SDK.** Connection options are a remote MCP server with OAuth or a token header, an HTTP API, a CLI and an agent skill. If your build depends on a typed SDK, this isn't the tool for you yet. The code is on GitHub under Apache 2.0 with added terms: self-hosting for your own team is allowed, reselling it as a hosted service needs permission.

## Who the $1 suits, and who should keep a subscription

The free credit suits anyone who wants to see real per-call prices with their own workload before committing money. It suits teams that already hold provider keys, because those calls stay free and the balance only covers what you can't cover yourself. It also suits agents that touch many providers at low volume, where a single vendor subscription would be mostly unused seats.

It's a poor fit for heavy use of one vendor. At treg's published rates, Hunter's $34 monthly seat is worth about **1,388 email finds** at $0.0245 per success, and Semrush's $139 monthly seat is worth roughly **1,544 DataForSEO keyword batches**. Past those volumes the subscription is cheaper. Semrush in particular only runs on your own key inside treg, so compare jobs rather than vendors when you do the math.

For reference, AnyAPI runs a similar prepaid wallet with no subscription, but its free-credit numbers contradict each other: the homepage promises around 160 free requests while the FAQ describes $0.10 of credit. Treat that as an unresolved detail rather than a selling point.

## FAQ

**Do I need a credit card for the $1?**
No. The credit is applied to a verified new account before any payment method is added.

**Can I claim the $1 twice?**
No. It is once per verified account, restricted to the first eligible team, and aliases of the same inbox share the single allowance.

**Does the $1 expire?**
treg doesn't publish an expiry. Nothing in the terms or pricing documentation states one, so don't assume it will sit indefinitely.

**Why are calls on my own keys free?**
treg uses your provider key first and never meters those calls. You're paying the provider directly at whatever rate you already negotiated, and treg only routes.

**Why is X charged when Google Analytics isn't?**
X bills the app owner per use, so a connection made through treg's own X app carries a per-call charge. Bring your own X developer app and those calls stop being metered.

**Is there a plan or a seat?**
No. Tool calls are purely prepaid and metered. The only subscription described in treg's terms and billing code is an enterprise SSO add-on, billed monthly and not publicly priced.

## Before you sign up

If your workload is light, spread across several providers, or already backed by your own API keys, start with the free $1 and a $10 top-up and watch the cost headers for a week. That path costs you a dollar of someone else's money to evaluate.

If your workload is concentrated in one vendor, price the seat first. Hunter past roughly 1,388 finds a month and Semrush past roughly 1,544 keyword batches come out cheaper on their own subscriptions than at per-call rates.

Two things to confirm on the billing page before a top-up above $50: the hosted minimum and the exact bonus tier, since the $10 minimum and 5%–15% bonus are open-source defaults rather than published hosted terms; and whether unspent purchased balance is refundable, which the terms leave unstated. One email to dev@treg.to settles both.

👉 [Start with the free $1 credit and see what your own workload costs](https://go.treg.to/frvps)

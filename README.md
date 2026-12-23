# FXVM Money Back Guarantee: What the 7-Day Refund Really Covers, What It Excludes, and a $0.99 Way to Test First

If you're reading this, you're probably one click away from an FXVM VPS but want to know exactly what happens if it doesn't work out. Good instinct — because FXVM's plan cards say "7-day money-back guarantee on all plans," while the actual Terms of Service are considerably narrower. The guarantee is real, and people do get refunds under it, but several details on the checkout path can quietly take it off the table. Here's everything, checked against the terms and pricing pages, so you can decide in the next five minutes.

One thing up front so we're honest with each other: the links below are affiliate links. If you buy through them I earn a commission at no extra cost to you. That's exactly why this page leans into the fine print — a reader who buys the wrong plan and refunds it a week later helps nobody, least of all you with a live trading strategy mid-move.

## The plans, at current prices

All four VPS plans are month-to-month, no contract, and each plan card lists Windows Server 2019/2022/2025 (Lite: 2022/2025). There's currently a 30% winter promo shown on the pricing page, which changes the effective price but — as you'll see below — may also change your refund rights. All plans, the Virtual Desktop and dedicated servers are on the same page:

| Plan | List price | Specs | Terminals (FXVM's figure) | Where |
| --- | --- | --- | --- | --- |
| Lite VPS | $25/mo | 2 cores, 1.5 GB RAM, 60 GB SSD | 1–2 | 16 cities |
| Basic VPS | $35/mo | 2 cores, 2.5 GB RAM, 80 GB SSD | 3–4 | 16 cities |
| Advanced VPS | $50/mo | 2 cores, 4 GB RAM, 90 GB SSD | 4–6 | 16 cities |
| High Freq VPS | $69/mo | 1 core (3.4 GHz+), 3 GB RAM, 110 GB SSD | 1–2 | New York, London, Tokyo only |
| Virtual Desktop | $15/mo | 2 cores, 3 GB RAM, 10 GB SSD | One platform only | Restricted to a single trading platform |

👉 [See all FXVM plans and current promo pricing on the official page](https://fxvm.net/en/forex-vps-hosting/?aff=129142)

The 16 cities: London, Manchester, New York, Washington DC, Chicago, Miami, Amsterdam, Zurich, Frankfurt, Singapore, Tokyo, Mumbai, Sydney, Hong Kong, Dubai and Seoul. Nine of those sit in Equinix facilities (LD4 in London, NY4 in New York, AM6 in Amsterdam, TY8 in Tokyo), and FXVM publishes measured latency from those nine locations to the MT4 servers of over 100 brokers — for example 1 ms from London to Admiral Markets and LMAX, and 1 ms from New York to IC Markets, Oanda and Pepperstone. Note the small print on that latency page: the tests were run against MT4 servers, not MT5.

## The 7-day money-back guarantee, as the terms actually write it

The ToS are specific about how this works, and it's worth following the steps exactly:

1. **You have 7 days from your initial order.** Not from when you first log in — from when the order was placed. Contact customer support within that window and request cancellation.
2. **You must provide your full name, email address, telephone number, and the reason for cancellation.** Missing any of these can hold up the refund.
3. **If you qualify, you get a full refund** — the guarantee "applies to fully paid VPS products."

Now the parts the plan cards don't say:

- **It covers VPS products only.** Dedicated servers are non-refundable, and the terms also exclude discounted products — which raises an awkward question about the current 30% promo code. The terms don't define whether a site-wide seasonal code makes your order "discounted." If a refund window matters to you, the safe play is ordering at list price, or using the $0.99 trial first (below) and then paying the discounted price once you're sure.
- **Only the initial purchase.** Upgrades, downgrades, product transfers and any optional add-ons you attach to the order are never refundable.
- **No pro-rated refunds** on anything, and payment-provider transaction fees don't come back either.
- **Crypto payments are refunded as FXVM account credit**, not back to your wallet.
- **You lose the guarantee entirely** if you've breached any terms or your account was suspended for a breach.
- **FXVM reserves the right to amend or withdraw the guarantee at any time, without notice.** That clause is in the terms right now; screenshot the terms page on the day you order if this matters to you.

One practical wrinkle: the order store lists smaller storage figures than the plans page for the same plans (40/60/70/90 GB versus 60/80/90/110 GB), and the High Freq clock appears as 3.4 GHz+ in one place and 3.8 GHz+ in another. If disk space is part of why you're picking a plan, check what the checkout actually shows before paying.

## The cheaper way to test: the $0.99 trial

If your only reason for wanting the money-back guarantee is "I want to try before I commit," there's a better instrument. FXVM sells a 7-day trial for $0.99 (€1 if the site shows you euro prices) on a server with 2 vCPUs, 1.5 GB RAM and 40 GB SSD, in the nine Equinix cities. For a dollar you can install your EA, connect to your broker, and measure real latency from the location you'd actually order — without touching the refund process at all.

Two caveats from the terms: trial availability is not guaranteed and access can be restricted at any time, and services renew automatically unless you cancel. Set a calendar reminder for day 6.

👉 [Start the $0.99 seven-day trial and test your own setup](https://fxvm.net/trial-forex-vps/?aff=129142)

## The uptime guarantee is a different guarantee — and the numbers don't agree with each other

This trips people up, so let's be precise. FXVM's marketing says 100% uptime. The legal documents say three different things:

- **Section 2 of the Terms of Service** guarantees 99.99% availability per month.
- **Section 17 of the same terms** guarantees 99.9% for network, data centre and power, with a stepped credit ladder — 10% of the fee back at 99.8% uptime, rising to 100% below 99.0%.
- **The standalone SLA** says "more than 99.99%" and pays 5% of your most recent payment per hour below the guarantee, capped at the fees of the billing period, claimed within 30 days.

The SLA carries a 2015 update date while being linked from current pages, so it's fair to ask FXVM support which schedule governs your specific order before you rely on it. What's consistent everywhere: **downtime is compensated as account credit, not cash**, and credits that sit on your account for more than 6 months can no longer be reversed or refunded to your original payment method — they become usable only for FXVM services. If you get a credit and later want out, spend it or request the refund well inside six months. FXVM also states it won't remind you when that window is closing.

## Cancelling: how to avoid a renewal bill you didn't want

FXVM bills month-to-month with no long-term contract and no cancellation penalties, but the service renews automatically and your payment method gets charged at the end of each period for the same length as before. To stop it, cancel through the FXVM Client Panel or directly on the PayPal subscription page before the renewal date. There's no in-between state here: if you cancel your account, all hosted data and services are terminated immediately — so download your EA files, settings and logs first.

## Who this setup actually suits

FXVM (operated by ThinkHuge Ltd., Hong Kong, in business since 2013) fits MetaTrader and NinjaTrader traders running one to six terminals who want a Windows VPS close to their broker's server, with published latency figures they can verify against their own broker. The plans top out at 2 cores and 4 GB RAM on SSD storage, and no page names the processor model — if you need more memory, NVMe storage, or more than 4 GB on a VPS, other specialist providers serve that range and FXVM's own answer for more power is a dedicated server from $270/mo running up to 64 platforms.

Memory math worth doing before you pick: an idle MT5 terminal with a couple of charts typically uses roughly 150–300 MB, and FXVM's own capacity figures shift between its plan cards and knowledge base articles. The Lite plan's 1.5 GB leaves little headroom under Windows Server once Windows itself takes its share — fine for one terminal and one scalping EA, tight for anything more.

## The short answers

**Does the money-back guarantee cover all plans?** No — VPS products only, initial purchase only, fully paid. Dedicated servers and discounted products are excluded, and upgrades or add-ons are never refundable.

**How do I claim?** Contact support within 7 days of placing the initial order, with your full name, email, phone number and cancellation reason.

**What if I paid with crypto?** Any refund arrives as FXVM account credit, not back to your wallet.

**Is the "100% uptime" promise the same as the money-back guarantee?** No, and it isn't a promise of zero downtime either. The enforceable version is 99.99% (or 99.9% in another section), compensated in account credit under the SLA.

**Can I test first without relying on the refund?** Yes — $0.99 for 7 days on a 2-core/1.5 GB server, which is honestly the lowest-friction way to evaluate the service.

**Anything that can void the refund?** Breaching the terms or having your account suspended does. FXVM can also change or withdraw the guarantee at any time without notice — one more reason the $0.99 trial, not the refund window, is the better safety net.

If you've read this far, you already know more about FXVM's refund terms than most people who've been paying them for years. Pick your city near your broker, run the trial, and only then commit to a plan:

👉 [Order your FXVM VPS with the 7-day money-back guarantee in place](https://fxvm.net/?aff=129142)

# Fish Audio free credits: how many you get, what 8,000 credits actually cover, and when paying starts to make sense (all four plans compared)

Fish Audio's free tier gives you **8,000 credits a month**, which works out to roughly **6.4 minutes of speech** at the platform's own rate of 1,250 credits per minute. Each generation stops at **500 characters**, and the audio is licensed for personal, non-commercial use. No credit card is needed to sign up.

That's the short answer to the number question. What follows covers what those 8,000 credits buy in real scripts, which features stay locked, what every paid tier costs on monthly and annual billing, where Fish Audio's own pages contradict each other on commercial rights, and the API model priced at $0.00 if you'd rather never touch a subscription.

> **Quick pick:** Testing voices for a personal project? Stay on Free. Publishing anything with a sponsor, a client or a monetized channel behind it, or needing a private voice clone? Go to **Plus: $15/month, or $11/month billed yearly at $132 up front.** 👉 [Check the current Free plan limits](https://fish.audio/plan?fpr=updths)

## All four Fish Audio plans at a glance

Free costs $0 for 8,000 credits. Plus is $15/month for 250,000 credits. Pro is $100/month for 2,000,000. Max bills $8,988 a year for 25,000,000.

| Plan | Monthly price | Annual billing | Credits (listed speech) | What you get and what caps you | Link |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 8,000 (~6.4 min) | 500 chars per generation, 3 public voice slots, standard speed, personal use only | [Start on the free tier](https://fish.audio/plan?fpr=updths) |
| **Plus** | $15 | $11/mo · $132/yr | 250,000 (~200 min) | 15,000 chars, unlimited public + 10 private + 1 professional voice slot, Voice Design, priority generation, commercial use on voices you own or are licensed for | [See what Plus unlocks](https://fish.audio/plan?fpr=updths) |
| **Pro** | $100 | $75/mo · $900/yr | 2,000,000 (~1,620 min) | 30,000 chars, unlimited voice slots, 5 professional slots, 3 team seats, 7-day money-back guarantee | [Compare Pro's limits](https://fish.audio/plan?fpr=updths) |
| **Max** | $999 | $749/mo · $8,988/yr | 25,000,000 (~20,000 min) | 30,000 chars, 15 professional slots, 10 team seats | [See Max for teams](https://fish.audio/plan?fpr=updths) |

Annual billing is where the discounts sit, and the savings the pricing page advertises match the arithmetic:

- **Plus:** $132/year instead of $180 at monthly rates, a $48 saving.
- **Pro:** $900/year instead of $1,200, a $300 saving.
- **Max:** $8,988/year instead of $11,988, a $3,000 saving.

The Max card shows $749/month next to a struck-through $999 and the $3,000 annual saving, so $749 is the annual-billing rate and $999 the monthly one. Everything is billed in US dollars, Visa, MasterCard, American Express, debit cards and various regional payment methods are accepted, and you can switch between monthly and yearly at any time with the change landing on your next billing cycle.

## What 8,000 credits actually buy you

Fish Audio meters speech at **1 credit per UTF-8 byte** of input text, and its FAQ states that a minute of English speech is about 1,250 bytes. That gives you two ways to budget the free allowance.

**In characters:** 8,000 credits is 8,000 characters of English text. At the 500-character cap, that's 16 full-length generations a month and not one more.

**In minutes:** 8,000 ÷ 1,250 = 6.4 minutes. The plan card rounds this up to "up to 7 minutes," so budget against 6.4 and you won't get caught short.

A 500-character generation comes to roughly 75–90 English words, or under 35 seconds of narration. A five-minute YouTube script needs nine to twelve separate generations at that cap, and the finished audio alone consumes about 6,250 credits. One video, most of the month gone, with roughly 1,750 credits left for the retakes that every script needs once you hear it read aloud. Mispronounced names and awkward emphasis are fixed by regenerating, which costs credits again.

There's no way to save up for a bigger project. Monthly quotas reset at the beginning of each billing cycle and unused minutes don't roll over, so the allowance is use-it-or-lose-it by design.

## What the free tier locks (and the commercial-use contradiction)

**Commercial rights.** This is the part worth reading twice. The Free column on Fish Audio's pricing page lists "Commercial use" among its features. The FAQ on Fish Audio's own voice generator page says the opposite: *"Commercial use requires an eligible paid plan and the rights to the voice and content you use. Free-plan audio is for personal, non-commercial use."* Two independent trackers that checked these same pages both concluded the free tier is personal and non-commercial, and one of them flagged the pricing-page listing as a known discrepancy. Treat free audio as personal-only. If a client, a sponsor or a monetized channel is involved, you need a paid plan, and even then the license only covers voices you own or have permission to clone.

Worth knowing: free-tier output carries no watermark or audible badge. A clean file that sounds ready to publish is still licensed for personal use only, so the restriction is legal rather than technical.

**Voice slots.** Free gives you 3 public voice slots and zero private ones. A clone you make from 10–30 seconds of audio goes into public rotation unless you upgrade, which rules out keeping a brand voice or an unreleased character voice under wraps.

**Voice Design and priority generation.** Both are listed under Plus and up. Free runs at standard generation speed, so during busy periods you're queued behind paying accounts.

👉 [See what Plus unlocks for $15 a month](https://fish.audio/plan?fpr=updths)

## The genuinely free route if you can write a bit of code

Fish Audio's API is billed separately from subscriptions, on pay-as-you-go credits, and you don't need a monthly plan to use it. Its developer documentation lists a model called `s2.1-pro-free` at **$0.00 per million UTF-8 bytes**, callable with no prepaid balance on the account, subject to the Starter tier's limit of **5 concurrent requests**.

For scale, the paid `s2.1-pro` and `s2-pro` models run **$15.00 per million UTF-8 bytes**, which is roughly 12 hours of English speech. That's the same order of magnitude as the web plans, priced per byte instead of bundled into a quota.

Two things to keep straight. First, **web credits and API credits are separate balances** — a Plus subscription does not give you API credits, and API spend doesn't touch your monthly quota. Second, listings of the free model sometimes describe it as evaluation use, so read the current documentation before you ship it into a production product. For prototyping, batch-generating test audio, or building a side project, it's the only path on Fish Audio that costs nothing at volume.

👉 [Read the API pricing and free model docs](https://fish.audio/developers/?fpr=updths)

## Which tier actually fits

**Stay on Free** if you're checking whether the voice library has the accent you need, dubbing a short personal video, or generating a handful of lines a month. 16 maximum-length generations goes further than it sounds when your clips are 15 seconds each.

**Buy Plus** when the first commercial project shows up, or when you need a private clone. It also lifts the per-generation cap from 500 to 15,000 characters, which matters more than the credits for anyone narrating long-form content. At $11/month on annual billing, it's the cheapest legitimate way to publish Fish Audio output.

**Buy Pro** for volume or for single passes over 15,000 characters. Two million credits is ten times Plus, and the 30,000-character cap covers most podcast episodes and course modules in one submission. You also get 5 professional voice slots, 3 team seats and the only advertised money-back guarantee on the page.

**Buy Max** only if you're running production at team scale. It shares Pro's 30,000-character cap, so the jump from $900 to $8,988 a year buys credits (25 million), seats (10) and professional slots (15), nothing else. A solo creator paying for Pro's 3 seats and 5 professional slots is mostly buying capacity they won't use; the honest reason to leave Plus is minutes or script length.

👉 [Compare Pro and Max side by side](https://fish.audio/plan?fpr=updths)

## Before you enter card details

The 7-day money-back guarantee appears **only on the Pro card**. Plus and Max cards carry no equivalent promise, and cancellation stops the next renewal rather than refunding the period you're in. If you're unsure whether a plan fits, start monthly and switch to annual later, since billing changes take effect at your next cycle anyway.

Annual billing saves at least 25% but asks for the whole year up front: $132, $900 or $8,988 depending on tier. Credits reset monthly regardless of how you pay, so an annual plan doesn't let you stockpile a big allowance for one launch month.

Fish Audio's pricing page has been edited repeatedly in the past few weeks, and one offer tracker flagged a fresh change on December 11, 2026 that hadn't yet been reviewed by a human. Confirm the numbers on the plan page at checkout rather than trusting any screenshot, including the table above.

## FAQ

**Does the free plan need a credit card?** No. Sign-up alone gets you the 8,000 monthly credits.

**When do the credits reset?** At the beginning of each billing cycle. Unused minutes expire rather than carrying over.

**Can I generate a 600-character script in one go?** Not on Free, which caps at 500 characters per generation. Plus raises it to 15,000, and Pro and Max to 30,000.

**Can I monetize audio made on the free plan?** Not according to Fish Audio's product-page FAQ, which limits free output to personal, non-commercial use. Paid plans grant commercial rights, but only for voices you own or are licensed to use.

**Is the API really free?** The `s2.1-pro-free` model is listed at $0.00 per million UTF-8 bytes with no prepaid balance required, capped at 5 concurrent requests. Paid models on the same API bill at $15.00 per million bytes.

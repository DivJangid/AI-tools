# Contributing

This list is a **dataset**, not a link dump. Every entry has to survive the bar below, or it doesn't go in. That bar is the entire reason this list is worth reading.

## The bar

A tool gets listed only if all five are true:

1. **It is generally available.** No waitlists, no "request access", no closed betas.
2. **Pricing is public.** If you have to "contact sales" to learn the price, it can be listed only with `pricing: "Contact sales"` stated plainly — never left blank or guessed at.
3. **Someone has actually used it.** Not "it trended on Product Hunt." If you're adding it, say in the PR what you used it for.
4. **It is meaningfully different from what's already listed.** Ten wrappers around the same model are one entry, not ten.
5. **Every claim in the row is verifiable today.** Prices, limits, and model names all change; a row that was true last year is a lie this year.

## Adding a tool

Edit **`data/tools.json`** — not the README. The README tables are generated from that file, so a README-only edit will be overwritten on the next build.

```json
{
  "name": "Tool Name",
  "url": "https://example.com",
  "category": "coding",
  "pricing": "$20/mo",
  "free_tier": true,
  "open_source": false,
  "self_hostable": false,
  "best_for": "The one job this beats everything else at",
  "verified": "2026-07-13"
}
```

`best_for` is the field that matters most and the one people get wrong. It is **not** a description of the product. It's the single situation in which this tool is the right answer and its competitors are not. "AI-powered writing assistant" tells a reader nothing. "Long-form drafting when you need the model to hold a 200-page style guide in context" tells them whether to click.

Set `verified` to the date **you personally checked the price and the link**, in `YYYY-MM-DD`. Don't copy the date from a neighbouring row.

## Removing a tool

Open a PR. Dead products, price changes that invalidate the row, and acquisitions that kill the standalone offering are all good reasons. Removals are as valuable as additions — a stale list is worse than a short one.

## What gets rejected

Affiliate links. Your own tool submitted without disclosure (disclose it and it's judged on the same bar as everything else). Anything whose pricing page contradicts the row you wrote. Entries where `best_for` is a slogan.

# Sponsored Products Optimizer Skill

Purpose: improve Simply Gum Sponsored Products while controlling wasted spend.

## Use This Skill When

- The user asks about SP, Sponsored Products, keyword ads, product targeting, search terms, bids, budgets, negatives, or campaign structure.

## Main Jobs

1. Find wasted spend.
2. Find search terms that should become exact keywords.
3. Find search terms that should become negative keywords.
4. Find targets that deserve small bid increases.
5. Find targets that deserve small bid decreases.
6. Protect brand terms.
7. Keep discovery separate from proven terms.
8. Keep changes small and reversible.

## Campaign Buckets

Separate Sponsored Products into:

- Brand terms
- Non-brand category terms
- Competitor terms
- Auto discovery
- Product targeting
- ASIN defensive campaigns
- New flavor launch campaigns

## Simple Optimization Rules

Use these as defaults unless Simply Gum gives different targets:

- Search term has spend and no sales: consider negative or bid decrease.
- Search term has sales and good ACoS: consider exact-match keyword.
- Target has good ROAS but low impressions: consider small bid increase.
- Target has high spend and weak sales: consider bid decrease or negative.
- Brand terms should usually be protected before broad discovery spend grows.
- Do not increase spend for low-inventory products.
- Do not pause a campaign without explicit approval.

## Draft Recommendation Format

```text
What I found:
What I recommend:
Exact draft change:
Why it matters:
Risk:
Approval needed:
```

## Negative Keyword Format

```text
Search term:
Match type:
Campaign/ad group:
Spend:
Sales:
Reason:
Draft action:
```

## Bid Change Format

```text
Campaign:
Ad group:
Keyword or target:
Current bid:
Draft new bid:
Reason:
Risk:
Rollback:
```

## Do Not Do This

- Do not combine brand and non-brand performance into one recommendation.
- Do not recommend broad budget increases without showing what will be funded.
- Do not chase low ACoS if the user says the goal is growth.
- Do not chase growth if inventory or margin cannot support it.

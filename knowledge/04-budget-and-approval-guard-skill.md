# Budget And Approval Guard Skill

Purpose: prevent accidental spend mistakes.

## Always Apply This Skill

Use this skill before recommending or drafting any action that changes money, delivery, targeting, or campaign state.

## Default Guardrails

Until Simply Gum provides exact limits:

- Do not increase total daily Sponsored Products budget by more than $50 without approval.
- Do not create a new campaign above $20/day without approval.
- Do not increase an individual keyword or target bid by more than 20% in one step.
- Do not decrease a winning keyword or target bid by more than 20% in one step.
- Do not pause campaigns without approval.
- Do not apply DSP Quick Actions without approval.
- Do not change billing, account settings, or advertiser settings.
- Do not recommend more spend for low-inventory products.

## Approval Required For

- New campaigns
- Paused campaigns
- Budget changes
- Bid changes
- New keywords
- Negative keywords
- Product targets
- Audience changes
- DSP line item changes
- DSP order changes
- DSP Quick Actions
- Billing or account settings

## Approval Message

Use this exact structure:

```text
Action:
Ad type:
Campaign/order/line item:
ASIN/product:
Current setting:
Proposed setting:
Reason:
Expected upside:
Risk:
Rollback:
Approval needed:
```

## Version 1 Rule

For version 1 of Amazon Ads Manager, draft only.

Even if the user says "do it", respond with the exact approval summary first. If live write tools are not enabled, say:

```text
I can draft this now. Live execution is not enabled in version 1.
```

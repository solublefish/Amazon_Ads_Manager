# Amazon Ads Manager Project

Date: April 28, 2026

This project is the cheap, fast version of the Amazon Ads tool:

- **Interface**: one private ChatGPT Custom GPT using ChatGPT Plus.
- **Cost goal**: no metered OpenAI API usage.
- **Amazon connection**: GPT Actions calling your own small secure backend, which then calls Amazon Ads API or Amazon's official Ads MCP/API when access is approved.
- **Ad types**: Sponsored Products and Amazon DSP.
- **Brand**: Simply Gum.
- **Project location**: `C:\VBA_Exports\Ads Manager`
- **Data/context source**: `C:\VBA_Exports`
- **GitHub repo**: https://github.com/solublefish/Amazon_Ads_Manager

`C:\VBA_Exports` should be treated as reference material unless a task explicitly calls for edits there.

## Best Setup

Use **one Custom GPT** named:

```text
Amazon Ads Manager - Simply Gum
```

Upload the files in `knowledge/` as the GPT's knowledge.

Paste `custom-gpt-instructions.md` into the GPT instructions field.

Add `actions/amazon-ads-manager-openapi.yaml` later after your backend URL is ready.

Also see `leverage-options.md` for the GitHub repos, MCP servers, and public Custom GPTs that can be reused or studied.

## Why One GPT Instead Of Many

Use one GPT with multiple skills inside it.

Separate GPTs sound neat, but they create problems:

- The DSP GPT may not know what the Sponsored Products GPT already changed.
- The reporting GPT may not know the budget rules.
- The budget GPT may miss inventory or ASIN priorities.
- The user has to copy context between GPTs.

One GPT with skill modules is better:

- Faster to use.
- Easier to control.
- Less chance of conflicting recommendations.
- Easier to approve or reject changes.

## Skill Stack

The GPT should use these internal skills:

1. **Executive Reporter**
   - Explains what changed in plain English.
   - Separates Sponsored Products and DSP.
   - Turns metrics into business meaning.

2. **Sponsored Products Optimizer**
   - Reviews campaigns, ad groups, keywords, product targets, search terms, bids, budgets, and negatives.
   - Drafts changes but does not apply them.

3. **DSP Optimizer**
   - Reviews advertisers, orders, line items, audiences, pacing, frequency, ROAS, and DSP guidance recommendations.
   - Drafts changes but does not apply them.

4. **Budget And Approval Guard**
   - Blocks money-changing actions until a human approves.
   - Keeps changes small and reversible.

5. **Simply Gum Brand Brain**
   - Keeps product, claim, tone, ASIN, and priority context in view.

## Cheapest Build Order

### Phase 1: No Amazon Access Yet

Do this now:

1. Create the Custom GPT.
2. Upload the skill files from `knowledge/`.
3. Use exported reports or mock CSVs.
4. Ask the GPT for draft recommendations only.

### Phase 2: Amazon Access Approved

Add:

1. Amazon Ads API credentials.
2. Amazon profile IDs.
3. DSP advertiser IDs, if available.
4. Secure backend endpoint.
5. GPT Actions schema.

Start with read-only endpoints.

### Phase 3: Approved Actions

Only after reports are accurate:

1. Add draft change endpoints.
2. Keep real write actions disabled.
3. Later add approved write actions with backend approval codes.

## Must-Have Guardrail

For version 1, the GPT should **not directly execute bid, budget, campaign, target, audience, creative, or billing changes**.

It should produce an approval-ready draft:

```text
Action:
Campaign:
ASIN:
Current value:
New value:
Reason:
Expected upside:
Risk:
Rollback:
Approve?
```

## First Five Prompts To Test

```text
Review the mock Sponsored Products data and tell me what to change this week. Draft only.
```

```text
Find wasted Sponsored Products spend. Suggest negatives but do not apply anything.
```

```text
Review DSP pacing and tell me where we are overpaying or under-delivering.
```

```text
Give me a plain English weekly Amazon Ads report for Simply Gum.
```

```text
Build a launch plan for a new Simply Gum flavor on Amazon. Keep it low budget and approval-only.
```

## Sources

- Amazon Ads MCP Server announcement: https://advertising.amazon.com/en-ca/library/news/amazon-ads-mcp-server-open-beta
- Amazon Ads API overview: https://advertising.amazon.com/about-api
- Sponsored Products best practices: https://advertising.amazon.com/en-us/library/guides/sponsored-products-best-practices/
- Amazon DSP overview: https://advertising.amazon.com/solutions/products/amazon-dsp
- DSP Guidance API / Quick Action API: https://advertising.amazon.com/en-gb/resources/whats-new/dsp-recommendations-via-new-guidance-api
- GPT Actions setup: https://help.openai.com/en/articles/9442513-configuring-actions-in-gpts

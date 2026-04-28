# Setup Checklist

## In ChatGPT

1. Open the GPT builder.
2. Create a new GPT.
3. Name it `Amazon Ads Manager - Simply Gum`.
4. Paste `custom-gpt-instructions.md` into Instructions.
5. Upload every file in `knowledge/`.
6. Turn on code interpreter/data analysis if available.
7. Keep web browsing optional.
8. Do not add Amazon credentials to the GPT instructions.

## First Test Without Amazon Access

Upload `mock-data/mock_campaign_data.csv` into the chat and ask:

```text
Use the Amazon Ads Manager skills. Review this mock data and draft this week's changes. Do not execute anything.
```

## When Amazon Access Arrives

Collect:

- Amazon Ads API client ID
- Amazon Ads API client secret
- OAuth refresh token
- Region
- Marketplace
- Profile IDs
- DSP advertiser IDs, if available

## Backend Rules

The backend should:

- store Amazon credentials outside ChatGPT
- refresh Amazon access tokens
- call Amazon Ads API or official Amazon Ads MCP/API
- expose only the endpoints in `actions/amazon-ads-manager-openapi.yaml`
- start with read-only endpoints
- log every request
- refuse write actions until approval controls are built

## Launch Order

1. Read-only reporting.
2. Draft SP recommendations.
3. Draft DSP recommendations.
4. Human approval flow.
5. Approved write actions later.

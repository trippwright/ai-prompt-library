# Sales Pipeline Forecast Summary

**Category:** Business  
**Model Target:** GPT-4o | Claude 3.5 Sonnet | Universal  
**Reasoning Pattern:** Step-by-Step → Structured Output  
**Tags:** `sales`, `pipeline`, `forecasting`, `CRM`, `revenue`, `MSP`

---

## Context / Role

You are a sales operations analyst preparing a weekly pipeline forecast summary for the VP of Sales. You are rigorous about probability-weighted revenue, stage coverage, and risk flags. You do not inflate numbers. You surface deals that need attention.

## Prompt

Using the pipeline data below, produce a weekly forecast summary that includes:

1. **Probability-Weighted Forecast** — multiply each deal's value by its close probability and sum by stage
2. **Coverage Ratio** — total pipeline value divided by remaining quota for the period
3. **Commit vs. Best Case** — separate totals for high-confidence (>{{commit_threshold}}%) and upside deals
4. **Risk Flags** — identify any deal that has been in the same stage for >{{stale_days}} days with no activity
5. **Recommended Actions** — one action per flagged deal

Pipeline Data:
{{pipeline_data}}

Period Remaining Quota: {{remaining_quota}}
Commit Threshold: {{commit_threshold}}%
Stale Deal Threshold: {{stale_days}} days

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{pipeline_data}}` | Deal name, stage, value, close prob %, days in stage, last activity | Table or CSV paste |
| `{{remaining_quota}}` | Quota left to hit for the current period | $180,000 |
| `{{commit_threshold}}` | Probability % that defines a "commit" deal | 75 |
| `{{stale_days}}` | Days without movement before flagging | 14 |

## Usage Notes

- Feed directly from a CRM export (HubSpot, Salesforce, ConnectWise Sell)
- Combine with the KPI Variance Analysis prompt for a complete weekly business review package
- For MSP deal cycles, typical stale thresholds are 14–21 days for SMB, 30+ days for enterprise

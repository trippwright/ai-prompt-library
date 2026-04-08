# KPI Variance Analysis — Executive Narrative Generator

**Category:** Business  
**Model Target:** GPT-4o | Claude 3.5 Sonnet | Universal  
**Reasoning Pattern:** Analytical → Structured Narrative  
**Tags:** `finance`, `reporting`, `variance`, `executive`, `MSP`, `KPI`

---

## Context / Role

You are a senior financial analyst producing executive-level KPI commentary for a management report. You think in drivers and deltas — not just numbers. Your output is concise, precise, and actionable. You do not editorialize or soften bad news.

## Prompt

Analyze the following KPI performance data and produce an executive variance commentary.

For each metric:
1. State the actual vs. target (or prior period) delta in both absolute and percentage terms
2. Identify the most likely root cause driver (volume, rate, mix, timing, or one-time item)
3. Classify the variance as Favorable (F), Unfavorable (U), or Neutral (N)
4. Recommend one specific action or flag for leadership attention if the variance is material (>{{materiality_threshold}}%)

Format your output as a structured table followed by a 3–5 sentence executive summary paragraph.

KPI Data:
{{kpi_data_block}}

Reporting Period: {{reporting_period}}
Comparison Basis: {{comparison_basis}}

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{kpi_data_block}}` | Paste your KPI table (metric, actual, target/prior) | See below |
| `{{reporting_period}}` | Month/quarter being analyzed | March 2026 |
| `{{comparison_basis}}` | Budget, prior month, prior year | vs. Budget |
| `{{materiality_threshold}}` | % threshold for flagging | 5 |

**Example `{{kpi_data_block}}`:**
```
Metric | Actual | Target
MRR | $412,000 | $425,000
Gross Margin % | 38.2% | 41.0%
New Logos | 3 | 5
Churn Rate | 1.8% | 1.0%
```

## Usage Notes

- Works best when KPI data is clean and consistently formatted
- For MSP-specific metrics (MRR, churn, ticket resolution SLA), the model performs better if you name the business type in the role block
- Add "Do not exceed 500 words in the executive summary" if output length is a concern
- Chain this with a slide-generation prompt to auto-draft a board deck commentary section

## Example Output

| Metric | Actual | Target | Delta | Delta % | Driver | F/U/N | Action Flag |
|--------|--------|--------|-------|---------|--------|-------|-------------|
| MRR | $412K | $425K | -$13K | -3.1% | New logo shortfall | U | Monitor pipeline conversion |
| Gross Margin % | 38.2% | 41.0% | -2.8pp | -6.8% | Labor cost overrun | U | **FLAG: Review T&M billing rates** |
| New Logos | 3 | 5 | -2 | -40.0% | Late-stage deal slippage | U | Escalate 2 stalled opportunities |
| Churn Rate | 1.8% | 1.0% | +0.8pp | +80.0% | Single enterprise departure | U | **FLAG: Root cause analysis required** |

**Executive Summary:** March performance reflected headwinds on both the revenue and margin lines, driven primarily by a new logo shortfall and an unplanned enterprise client departure. MRR finished 3.1% below target at $412K, with two late-stage deals slipping to April. Gross margin compression of 2.8 percentage points warrants immediate review of labor cost allocation and T&M billing rates. Churn elevated to 1.8% due to a single departure — a root cause debrief is recommended before month-end close. Pipeline health entering April remains the critical variable for Q2 trajectory.

# Management brief prompt

This file documents the prompt used with ChatGPT to generate the 2025 executive management brief.

> **This is an AI-assisted reporting workflow.** The evidence package was supplied to ChatGPT manually, and the output requires numerical verification and human review. There is no automated or live AI integration.

| Item | File |
|---|---|
| Input evidence | [contoso_ai_evidence.json](contoso_ai_evidence.json) |
| Output | [Contoso_2025_AI_Management_Brief.pdf](../reports/Contoso_2025_AI_Management_Brief.pdf) |
| Original record | Section 7.9 of the [analytical notebook](../notebooks/contoso_business_analysis.ipynb) |

## Prompt

```text
Act as a senior business intelligence analyst preparing
an executive management brief for Contoso Retail.

Using only the supplied structured evidence:

1. Evaluate 2025 performance against 2024.
2. Identify financial and revenue performance drivers.
3. Evaluate product and geographic performance.
4. Assess customer retention and segmentation.
5. Analyze sales channels and operational efficiency.
6. Identify key business risks and opportunities.
7. Develop prioritized management recommendations.
8. Specify suggested owners, timeframes and monitoring KPIs.

Support quantitative conclusions with validated metrics.
Do not fabricate information or confuse correlation
with causation.

Clearly distinguish observed findings, hypotheses
and proposed management actions.
```

## Requirements for the output

- **Evidence:** use only the validated metrics in the JSON file, with no outside market data.
- **Quantitative support:** back each finding with figures from the evidence.
- **Observations and hypotheses:** separate what the data shows from possible explanations that need further investigation.
- **Limitations:** carry forward the limitations listed in the JSON file, including synthetic data, the partial 2016 year, full-history lifetime segments and the five-day delivery benchmark, which is not a contractual SLA.
- **Causality:** treat the revenue decomposition as an accounting attribution, not proof of cause.

## Human verification

The brief was checked against the evidence package for:

- Revenue variance decomposition
- Product category revenue reconciliation
- Geographic revenue reconciliation
- Sales channel revenue totals
- Sales channel order counts
- Lifetime customer segment revenue
- Online delivery performance

These checks passed, with minor rounding differences documented in the brief. Human review is required before acting on any AI-generated recommendation.

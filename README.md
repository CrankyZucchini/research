# research

Personal research notes built entirely from public sources: bank disclosures, vendor case studies and media reporting. Each write-up tries to separate what an organisation has actually said from what a vendor claims and from my own analysis.

## Reports

| Report | Topic | As of |
|---|---|---|
| [NAB vs CBA: Data Platform Comparison](nab-vs-cba-data-platform-comparison.md) | How National Australia Bank and Commonwealth Bank structure their data, analytics and AI platforms | 15 Dec 2026 |

### NAB vs CBA: Data Platform Comparison

A side-by-side look at two of Australia's largest banks and the different bets they have made on data infrastructure.

- **NAB** consolidates data engineering, BI, ML and GenAI onto a single Databricks lakehouse (its "Ada" platform), governed through Unity Catalog.
- **CBA** runs a layered estate: AWS for core banking, data and AI infrastructure, with Snowflake as a governed SQL analytics layer in domains such as fraud, financial crime, Bankwest and CommBank iQ.

The report compares the two across strategy, cloud, architecture, migration, AI/ML, real-time, governance, cost, lock-in, data products and risk. It also covers why CBA likely uses Snowflake, the main caveats on the evidence, and when each approach makes sense for a bank.

> NAB uses a unified platform to buy efficiency. CBA uses a layered architecture to buy scale and optionality.

## How to read the reports

Every factual claim carries a source tag so you can judge how much weight it deserves:

| Tag | Source type | How to treat it |
|---|---|---|
| `[B#]` | Bank-official or quasi-official (newsrooms, annual reports, shareholder letters, job ads) | Strongest public evidence |
| `[V#]` | Vendor case studies (Databricks, Snowflake, AWS, Fivetran) | Public but vendor-reported and not independently audited |
| `[M#]` | Media reports | Useful context; may paraphrase rather than quote |
| *(no tag)* | Analytical inference | My interpretation of the evidence, labelled as such in the text |

Each report ends with an evidence-quality section listing known gaps, such as metrics that use different definitions or dates and cannot be compared directly.

## Disclaimer

This is independent personal research based only on publicly available information. It is not affiliated with or endorsed by any organisation mentioned, it does not use any non-public information, and it is not investment, procurement or professional advice. Figures reflect sources as of the date on each report and may since have changed.

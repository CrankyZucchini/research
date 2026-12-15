# NAB vs CBA: Data Platform Comparison

*Public-source comparison as of 15 December 2026. Bank-official facts, vendor case studies, media reports and analytical inferences are labelled separately. Vendor-reported figures are not independently audited.*

## Executive summary

**NAB is the platform-consolidation bank.** Its Ada platform converges data engineering, BI, machine learning and GenAI onto Databricks, with Unity Catalog as the common governance layer.

**CBA (CommBank) is the layered-architecture bank.** AWS is the enterprise cloud, core-banking and AI-infrastructure base. Snowflake is an important governed SQL analytics layer for areas such as fraud, financial crime, Bankwest and CommBank iQ. Public sources do **not** prove that all CBA enterprise data sits only in Snowflake, so describing CBA simply as “Snowflake-primary” is an overstatement.

In short:

> **NAB uses a unified platform to buy efficiency. CBA uses a layered architecture to buy scale and optionality.**

## Multi-dimensional comparison

| Area | NAB | CBA |
|---|---|---|
| Strategy | “Data like electricity.” Ada is described as the single platform for data, tooling and consumption needs. [M1] | Modernise core and data onto AWS first, then layer AI and domain data platforms on top. [B1] |
| Cloud / core | Ada runs on AWS. NAB reports about 90% of applications migrated to public cloud, and operates across AWS, Azure and Google Cloud. [B5][M3] | AWS is the preferred cloud provider. CBA has migrated its data platform and core banking platform to AWS. [B1] |
| Architecture | Databricks lakehouse with medallion layers, Auto Loader, Declarative Pipelines and Unity Catalog. [V1][V2] | AWS data foundation, including MSK and S3, with Snowflake, dbt and Airflow in domain platforms. Bankwest uses Snowflake, dbt, GitHub Actions and AWS in a federated model. [V6][B4] |
| Migration | Teradata has been decommissioned. Databricks reports 95% of critical reporting, analytics and ML workloads migrated to Databricks SQL, with 1,200+ users enabled. The previous fragmented stack also included Redshift, Snowflake and Informatica. [V1][V3] | CBA reports more than 61,000 data pipelines migrated to AWS. Some teams were still transitioning from legacy warehouse and big-data technologies toward AWS and Snowflake in 2026. [B1][B4] |
| AI / ML | Ada is the data foundation for Customer Brain and the GenAI platform. Genie, model serving and AI Gateway are being pulled into the Databricks estate. [M1][V3][V4] | The Customer Engagement Engine has operated since 2015 and runs more than 2,000 real-time ML models. CBA also reports more than 2,000 AI models, about 157 billion data points and around 55 million AI decisions per day. [B3][B1] |
| Real-time | Streaming-first and “batchless” direction. One Databricks customer story reports 1,600+ pipelines, 300–400 engineers, 100% of Bronze pipelines declarative and roughly 50% of Silver migrated. [V2] | AWS reports about 26 million core-banking events per day streamed through Amazon MSK into an S3 data repository. The Customer Engagement Engine supports real-time customer decisioning. [V6][B3] |
| Governance | Unity Catalog links PII, sensitive-PII and jurisdiction metadata to access controls, lineage and masking. [M2] | Snowflake supports governed analytics in sensitive domains. CBA’s agentic fraud system is built on Snowflake’s data cloud and its cloud-based core banking platform. [B2] |
| Efficiency | Standardising hundreds of engineers onto Declarative Pipelines should improve reuse and consistency, based on the vendor-reported adoption figures. [V2] | Migrating 61,000+ pipelines to AWS is a very large engineering programme. [B1] |
| Cost | Fivetran reports ingestion costs fell by about 50% within the first year after introducing Fivetran into the Databricks lakehouse. This is a combined Fivetran + Databricks effect, not a Databricks-only saving. [V5] | A media report paraphrasing an AFR interview says CBA expected cloud migration costs to be “neutral or slightly better” than legacy infrastructure. No CBA official source for that exact line was found. [M4] |
| Lock-in | Delta Lake and Iceberg make the file layer relatively portable, but Unity Catalog, pipeline code, Genie and model-serving workflows still create platform lock-in. This is an analytical inference. | Snowflake supports Iceberg, but no public evidence was found that CBA has adopted Iceberg at large scale. CBA also has high AWS concentration across core, data and AI infrastructure. This is an analytical inference. |
| Data products | Genie primarily serves internal analysts, bankers and economists. [V4] | CommBank iQ commercialises a de-identified transaction dataset. It previously avoided AI on the core dataset because of security, governance and risk concerns, then adopted Snowflake-native AI tools. [M5] |
| Main risk | Databricks becomes a single strategic platform, concentrating vendor leverage, failure radius and skills dependency. This is an analytical inference. | AWS concentration across core, data and AI, plus the governance and semantic fragmentation risk of a multi-platform estate. This is an analytical inference. |

### Row-by-row takeaways

- **Strategy and architecture:** NAB is more unified; CBA is more layered and flexible.
- **Cloud and core:** CBA has closer core-to-data proximity; NAB has greater hyperscaler diversification.
- **Migration:** NAB is further along in data-platform consolidation; CBA is further along in core-banking cloud migration.
- **AI and real-time:** NAB has the more unified data-to-AI loop and clearer pipeline standardisation; CBA has stronger publicly reported AI production scale and core-event decisioning. Model and pipeline counts use different definitions and dates, so they are not directly comparable.
- **Governance:** Both are strong. NAB uses a single-catalog model; CBA uses layered governance.
- **Cost:** Neither bank publishes a comparable platform TCO, so there is no public basis to declare either platform cheaper overall.
- **Lock-in and risk:** NAB has an advantage at the data-file layer, but both banks still face platform-layer lock-in. Their risk profiles differ; neither is simply “safer.”
- **Data products:** CBA is clearly ahead on external data-product commercialisation.

## Interpretation

### Where NAB is stronger

NAB’s public story is unusually coherent: decommission the heritage Teradata platform, converge a fragmented stack onto Databricks, govern through Unity Catalog, and use the same foundation for BI, ML, Customer Brain and GenAI.

The advantages are:

- one permission and lineage model across data products, BI, ML and GenAI;
- one pipeline paradigm for hundreds of engineers;
- less time deciding which platform should host each new use case;
- a more portable open-table-format file layer if compute engines change later.

The trade-off is deep organisational and vendor commitment to Databricks. “Open” mainly describes the file format layer. Catalogues, access policies, pipeline code, Genie spaces and model-serving workflows still create switching costs.

### Where CBA is stronger

CBA’s public numbers describe AI operating at production scale: more than 61,000 pipelines migrated to AWS, more than 2,000 AI models, about 157 billion data points and around 55 million AI decisions per day. [B1]

CBA does not ask Snowflake to solve every layer:

- core banking runs on AWS;
- real-time core events stream through MSK into S3;
- Snowflake supports governed analytics in fraud and other sensitive domains;
- the Customer Engagement Engine handles real-time customer decisioning;
- separate AWS AI infrastructure supports model development and GenAI.

The advantage is best-of-breed choice at each layer and close proximity between core systems and data. The cost is complexity: catalogue, lineage, permissions, cost attribution and metric definitions must be maintained across multiple platforms. CBA can absorb that complexity because of its engineering scale; a smaller bank copying the pattern could easily create fragmentation.

## Why CBA uses Snowflake

CBA has not published a Snowflake-versus-Databricks selection report. The following is therefore an inference from its public architecture and use cases, not CBA’s stated rationale:

1. **AWS-first fit.** Snowflake runs inside CBA’s chosen AWS estate, close to core systems and data pipelines.
2. **Governed SQL workload fit.** Public Snowflake use cases emphasise fraud, financial crime, regulatory-style reporting, customer data products and dbt-based analytics engineering rather than Spark-first ML.
3. **AI in place on sensitive data.** CommBank iQ’s experience suggests value in applying AI inside the governed data platform instead of moving sensitive data to an external AI environment. [M5]
4. **ML and GenAI already have other homes.** CBA’s Customer Engagement Engine and AWS AI infrastructure mean it does not need Databricks to unify every data and AI workload.
5. **Path dependency.** CBA’s data lake was already hosted on Snowflake within AWS before the core migration, according to media reporting. [M4]

## Evidence quality and caveats

1. **CBA scope caveat.** Public evidence supports Snowflake as an important governed analytics layer in several CBA domains. It does not prove Snowflake is CBA’s only enterprise data platform.

2. **Vendor-metric caveat.** Most NAB platform metrics come from Databricks or Fivetran customer stories. They have public sources, but they are vendor-reported and not independently audited.

3. **Pipeline-count caveat.** NAB pipeline figures vary by date and definition across vendor materials. CBA’s official 61,000+ figure also lacks a public definition that would make it directly comparable.

4. **Cost caveat.** The NAB ingestion-cost reduction is a combined Fivetran + Databricks result. The CBA “neutral or slightly better” cost line is a media paraphrase, not a CBA official source found for this comparison.

5. **Inference caveat.** Judgements such as “NAB wins on convergence” and “CBA wins on scale” are analytical conclusions from the public evidence, not statements by either bank.

## Bottom line

If the criterion is **data-platform unification, engineering standardisation and the data-to-AI loop**, NAB is ahead.

If the criterion is **overall AI production scale, core-to-data synergy, real-time customer decisioning and data commercialisation**, CBA is ahead.

If the question is simply **Databricks or Snowflake for a bank**, the answer depends on the starting estate:

- A bank with an AWS core, strong SQL/dbt teams and a separate AI stack can reasonably choose Snowflake.
- A bank trying to converge BI, ML, GenAI, governance and pipelines onto one platform will find Databricks more attractive.
- The decisive factor is not the vendor logo. It is whether the bank can retire legacy platforms, unify permissions and metric definitions, and get business teams to reuse governed data products.

## Sources

### Bank-official and quasi-official sources

- **[B1]** CBA, “CommBank accelerates AI integration with major data migration to cloud”: https://www.commbank.com.au/articles/newsroom/2025/06/cba-ai-migration-cloud.html
- **[B2]** CBA, “CommBank develops AI agent that spots new fraud and helps build defences”: https://www.commbank.com.au/articles/newsroom/2026/04/ai-agent-spots-fraud-in-real-time.html
- **[B3]** CBA Letter to Shareholders, February 2026, Customer Engagement Engine: https://www.commbank.com.au/content/dam/commbank-assets/investors/2026/CBA%20Letter%20to%20Shareholders%20%E2%80%93%20February%202026.pdf
- **[B4]** CBA Workday, Bankwest Staff Data Engineer role describing Snowflake, dbt, GitHub Actions and AWS: https://cba.wd3.myworkdayjobs.com/en-US/Bankwest_Careers/job/Perth-Central/Staff-Data-Engineer_REQ265615
- **[B5]** NAB 2025 Annual Report, 90% of applications migrated to public cloud: https://www.nabcapital.com.au/content/dam/nab-capital/documents/funding-programmes/2025-Annual-Report.pdf
- **[B6]** NAB 2024 Full Year U.S. Disclosure Document, Ada and Customer Brain: https://capital.nab.com.au/content/dam/nab-capital/documents/supplementary-business-and-financial-disclosure/2024-Full-Year-U.S.-Disclosure-Document.pdf.coredownload.pdf

### Vendor case studies

- **[V1]** Databricks, “Decommissioning a Heritage Data Warehouse for a Modern Lakehouse Future”: https://www.databricks.com/customers/nab/dbsql
- **[V2]** Databricks, “How NAB’s journey to 100% Declarative Pipelines is helping data flow like electricity”: https://www.databricks.com/customers/national-australian-bank-nab
- **[V3]** Databricks, “Serverless at Bank Scale: NAB’s Complete Workload Migration”: https://answers.databricks.com/serverless-at-bank-scale-nab-s-complete-workload-migration-oaDJOMRgfzY
- **[V4]** Databricks, “NAB Democratizes Insights with Genie Agents”: https://www.databricks.com/customers/nab/genie
- **[V5]** Fivetran, “National Australia Bank enhances customer experiences and powers GenAI”: https://wf.fivetran.com/case-studies/national-australia-bank-enhances-customer-experiences-and-powers-genai
- **[V6]** AWS, “Commonwealth Bank modernizes core banking with AWS”: https://aws.amazon.com/solutions/case-studies/commonwealth-bank-case-study

### Media reports

- **[M1]** iTnews, “State of Data & AI: Model or Service Selection”: https://www.itnews.com.au/state-of-data-ai/state-of-data-ai-model-or-service-selection-618604?eid=1&edate=20250716&utm_source=20250716_AM&utm_medium=newsletter&utm_campaign=daily_newsletter
- **[M2]** iTnews, “NAB breaks cover with new data platform ‘Ada’”: https://www.itnews.com.au/news/nab-breaks-cover-with-new-data-platform-ada-587772
- **[M3]** Fintech Futures, “National Australia Bank adopts Google Cloud”: https://www.fintechfutures.com/cloud-services/national-australia-bank-adopts-google-cloud
- **[M4]** w.media, “Commonwealth Bank completes full data and core migration to AWS cloud”: https://w.media/commonwealth-bank-completes-full-data-and-core-migration-to-aws-cloud/
- **[M5]** iTnews, “CommBank iQ is putting AI to work on its core dataset”: https://www.itnews.com.au/news/commbank-iq-is-putting-ai-to-work-on-its-core-dataset-627505

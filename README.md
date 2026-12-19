# AI-Enhanced Business Performance Intelligence System

**An end-to-end business intelligence and AI-assisted management reporting solution built with Python, SQL, Power BI, DAX and generative AI.**

![Executive Overview dashboard](powerbi/executive_overview.png)

> All monetary figures are in **USD**. The dataset is **synthetic**: Contoso is a fictitious retailer, and no real customers or transactions are represented.

## Contents

- [Project overview](#project-overview)
- [2025 executive KPI results](#2025-executive-kpi-results)
- [Key business findings](#key-business-findings)
- [Project architecture](#project-architecture)
- [Data preparation and transformation](#data-preparation-and-transformation)
- [SQL business analysis](#sql-business-analysis)
- [Dimensional modelling](#dimensional-modelling)
- [Power BI dashboards](#power-bi-dashboards)
- [AI-enhanced management intelligence](#ai-enhanced-management-intelligence)
- [Repository structure](#repository-structure)
- [Dataset source](#dataset-source)
- [Reproducibility](#reproducibility)
- [Analytical limitations](#analytical-limitations)
- [License](#license)
- [Author](#author)

## Project overview

This project analyzes synthetic global retail transactions to identify business performance drivers and support evidence-based management decisions. It integrates Python, SQL, Power BI, dimensional data modelling, DAX and generative AI in one documented workflow, from raw source files to a management brief.

### Project scale

| Measure | Value |
|---|---:|
| Sales transaction line items | 223,974 |
| Distinct orders | 93,470 |
| Purchasing customers | 52,189 |
| Distinct products sold | 2,517 |
| Store-dimension records | 74 |
| Customer countries | 8 |
| Historical period | May 2016 – December 2025 |
| Historical revenue | $218.81 million |
| Historical gross profit | $122.33 million |

### Technology stack

| Area | Tools |
|---|---|
| Data preparation | Python, Pandas, NumPy |
| Querying and analysis | SQL, DuckDB |
| Notebook environment | DataCamp DataLab |
| Modelling and reporting | Microsoft Power BI, DAX, Excel |
| AI-assisted reporting | JSON, ChatGPT / Generative AI |
| Version control | GitHub |

## 2025 executive KPI results

| KPI | 2025 result |
|---|---:|
| Revenue | $29,277,489.59 |
| Gross profit | $16,389,172.36 |
| Gross profit margin | 55.98% |
| Total orders | 15,709 |
| Purchasing customers | 13,834 |
| Units sold | 118,053 |
| Average order value | $1,863.74 |
| Revenue YoY growth | -7.47% |
| Gross profit YoY growth | -7.39% |
| Repeat customer rate | 12.17% |
| Online revenue share | 54.86% |
| Average online delivery duration | 2.97 days |
| Online orders exceeding five days | 5.04% |

## Key business findings

1. **Revenue declined by approximately $2.36 million in 2025**, a 7.47% year-over-year decrease.
2. **Lower average order value accounted for 83.99% of the net revenue decline** under the selected accounting decomposition. Reduced order volume accounted for the remaining 16.01%.
3. **Channel results diverged.** Online revenue declined 17.97%, while physical-store revenue increased 9.59%.
4. **TV and Video recorded the largest product category revenue decline**, at approximately $1.45 million.
5. **The United States recorded the largest geographic revenue decline**, at approximately $3.34 million.
6. **Germany generated approximately $717,000 of additional revenue** and had the highest annual repeat customer rate, at 16.84%.
7. **Repeat and frequent lifetime customer segments generated approximately 71.59% of 2025 revenue.**
8. **Online orders exceeding five days increased** from 4.00% in 2024 to 5.04% in 2025.

> These findings describe patterns in synthetic data. They do not establish causal relationships.

## Project architecture

```mermaid
flowchart TD
    A[Contoso Retail Data] --> B[Data Acquisition]
    B --> C[Python Cleaning and Validation]
    C --> D[Financial Feature Engineering]
    D --> E[SQL Business Analysis]
    E --> F[Dimensional Data Model]
    F --> G[Power BI Reporting]
    C -->|Validated data| H[Structured JSON Evidence]
    H --> I[AI-Assisted Management Brief]
    I --> J[Numerical Validation and Human Review]
```

The steps were carried out manually. There is no automated API integration between the notebook, Power BI and the AI tool.

## Data preparation and transformation

| Step | Purpose |
|---|---|
| Data profiling and schema inspection | Understand the structure, volume and content of each source file |
| Data type standardization | Apply consistent date, numeric and text types |
| Missing value and duplicate checks | Identify gaps and repeated records |
| Primary and foreign key validation | Confirm unique keys and matching records between tables |
| Transaction integrity checks | Confirm that orders and line items are consistent |
| Financial calculation validation | Check revenue, cost, discount and gross profit calculations |
| Customer segmentation | Group customers by lifetime order history |
| Delivery duration calculations | Measure days from order to delivery |
| Reconciliation | Compare results across Python, SQL and DAX |

## SQL business analysis

SQL was run with DuckDB in the notebook.

| Technique | Application |
|---|---|
| Joins | Combine sales with products, customers, stores and dates |
| Common table expressions | Break multi-step analysis into readable stages |
| Window functions | Rank results and compare periods |
| Aggregations | Summarize revenue, profit, orders, customers and units |
| Year-over-year comparisons | Measure annual change in financial results |
| Revenue variance decomposition | Separate average order value effects from order volume effects |
| Product rankings | Identify leading and declining products and categories |
| Customer segmentation | Compare one-time, repeat and frequent customers |
| Geographic analysis | Compare performance by customer location |
| Channel and operational analysis | Compare online and physical-store sales and delivery performance |

## Dimensional modelling

The Power BI model is a five-table star schema.

| Table | Role | Contents |
|---|---|---|
| `FactSales` | Fact | Sales transaction line items |
| `DimProduct` | Dimension | Products, brands and categories |
| `DimCustomer` | Dimension | Customer geography and lifetime segments |
| `DimStore` | Dimension | Stores and sales channels |
| `DimDate` | Dimension | Calendar attributes |

Each of the four dimension tables has an active one-to-many relationship with `FactSales`. Filters flow in a single direction, from the dimensions to the fact table.

![Power BI star schema](powerbi/star_schema.png)

## Power BI dashboards

### Page 1 — Executive Overview

- Financial KPIs
- Historical and monthly financial trends
- Revenue by product category
- Sales channel contribution

![Executive Overview](powerbi/executive_overview.png)

### Page 2 — Product & Profitability

- Category revenue and gross profit
- Year-over-year revenue variance
- Discount band profitability
- Top-performing products
- Product profitability matrix

![Product and Profitability](powerbi/product_profitability.png)

### Page 3 — Customer & Regional Intelligence

- Customer purchasing behavior
- Repeat customer rate
- Lifetime customer segmentation
- Geographic performance
- Regional performance matrix

![Customer and Regional Intelligence](powerbi/customer_regional.png)

### Page 4 — Operations & Channel Performance

- Online versus physical-store performance
- Monthly channel revenue
- Delivery duration distribution
- Delayed online orders
- Physical store rankings

![Operations and Channel Performance](powerbi/operations_channel.png)

## AI-enhanced management intelligence

Validated aggregate metrics were exported from the analysis into a structured JSON evidence package. ChatGPT was then used to generate an executive management brief grounded in that package.

| File | Contents |
|---|---|
| [ai/contoso_ai_evidence.json](ai/contoso_ai_evidence.json) | Structured evidence package |
| [ai/management_prompt.md](ai/management_prompt.md) | Documented prompt and review requirements |
| [reports/Contoso_2025_AI_Management_Brief.pdf](reports/Contoso_2025_AI_Management_Brief.pdf) | Final management brief |

The brief includes:

- Executive summary
- Financial performance
- Revenue variance analysis
- Product and geographic analysis
- Customer and operational intelligence
- Prioritized management recommendations
- Evidence reconciliation
- Analytical limitations

This is an **AI-assisted workflow with numerical verification and human review**. It is not an automated or live AI integration.

## Repository structure

```text
ai-business-performance-intelligence/
├── README.md
├── LICENSE
├── .gitignore
├── notebooks/
│   └── contoso_business_analysis.ipynb
├── powerbi/
│   ├── executive_overview.png
│   ├── product_profitability.png
│   ├── customer_regional.png
│   ├── operations_channel.png
│   └── star_schema.png
├── ai/
│   ├── contoso_ai_evidence.json
│   └── management_prompt.md
├── reports/
│   └── Contoso_2025_AI_Management_Brief.pdf
└── data/
    └── README.md
```

## Dataset source

The project uses the **SQLBI Contoso Retail V2** synthetic retail dataset, at a size of approximately 100,000 orders.

- **Source repository:** [sql-bi/Contoso-Data-Generator-V2-Data](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data)
- **Release:** [Ready to use data](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data/releases/tag/ready-to-use-data)
- **Archive used:** `csv-100k.7z`

The dataset was created and published by SQLBI, not by the author of this project. Raw data is not included here. See [data/README.md](data/README.md) for download instructions.

## Reproducibility

1. Obtain the original Contoso dataset from the source above.
2. Extract the required source files.
3. Open the [analytical notebook](notebooks/contoso_business_analysis.ipynb) in DataCamp DataLab or a compatible notebook environment.
4. Install any necessary Python libraries.
5. Adapt local file paths and DataLab-specific SQL cells if necessary.
6. Run the data preparation, analytical and evidence-generation sections.
7. Export the cleaned Power BI model tables.
8. Recreate the Power BI relationships and report visuals.
9. Use the generated JSON evidence and the [documented AI prompt](ai/management_prompt.md) to produce an executive brief.
10. Verify generated numerical claims against the source evidence.

The Power BI PBIX file is not included, and the notebook is not a standalone executable pipeline. The dashboards are documented through screenshots.

## Analytical limitations

- The retail dataset is synthetic.
- 2016 is a partial reporting year.
- Lifetime segments use the entire historical dataset.
- The annual repeat customer rate does not directly measure churn.
- The five-day delivery duration is an analytical benchmark, not a contractual SLA.
- The revenue decomposition does not establish causality.
- AI-generated recommendations require human review.
- Some notebook functionality may depend on the DataLab environment.

## License

The [MIT License](LICENSE) in this repository applies to the original project code and documentation, subject to applicable third-party dataset rights. The Contoso dataset remains subject to the terms of its original publisher.

## Author

**Noel John Thomas**  
Honours Bachelor of Commerce — Business Analytics & Information Systems  
Lakehead University

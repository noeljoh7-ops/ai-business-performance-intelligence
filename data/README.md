# Data source

Raw data is not stored in this repository. This page documents the original source and how to obtain it.

| Item | Details |
|---|---|
| Dataset | SQLBI Contoso Retail V2 |
| Publisher | SQLBI |
| Source repository | [sql-bi/Contoso-Data-Generator-V2-Data](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data) |
| Release | [Ready to use data](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data/releases/tag/ready-to-use-data) (tag `ready-to-use-data`) |
| Archive used | `csv-100k.7z` |
| Format | CSV files in a 7-Zip archive |
| Published size | Approximately 100,000 orders |
| Status | Synthetic |

## Size of the analyzed data

| Measure | Value |
|---|---:|
| Sales transaction line items | 223,974 |
| Distinct orders | 93,470 |
| Purchasing customers | 52,189 |
| Distinct products sold | 2,517 |
| Store-dimension records | 74 |
| Historical period | May 2016 – December 2025 |

## Synthetic data

Contoso is a fictitious company. The transactions, customers and results are generated and do not describe real people or a real business.

## How to obtain the data

1. Open the [Ready to use data release](https://github.com/sql-bi/Contoso-Data-Generator-V2-Data/releases/tag/ready-to-use-data).
2. Expand **Assets** and download `csv-100k.7z`.
3. Extract the archive with 7-Zip or another tool that supports the `.7z` format.
4. Place the CSV files in your working directory and update the file paths in the [analytical notebook](../notebooks/contoso_business_analysis.ipynb).

The publisher may update the release. A later download could differ from the version analyzed here, so compare your row counts with the table above.

## Why raw data is not included

- The original publisher already provides it, and linking to that source keeps attribution clear.
- The files are large and are better downloaded as a release than stored in Git.
- The source contains customer-level fields. These are synthetic, but they are not needed to review the project.
- The dataset is a third-party work. This repository's MIT License covers only the original project code and documentation.

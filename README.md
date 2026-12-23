# Pulse Commerce Analytics | Power BI

A portfolio-ready analysis of anonymized e-commerce sessions, built from a documented public research dataset. The report explores how purchase conversion varies across observed months, visitor types and traffic codes, and compares engagement signals for purchasing and non-purchasing sessions.

![Desktop overview design preview](assets/desktop-overview.png)

*Source-backed design preview, not a screenshot of the Power BI engine. The PBIP source contains native, interactive report pages.*

## What it covers

- **Overview:** sessions, purchasing sessions, conversion, mean bounce-rate feature, monthly volume and outcome / visitor composition.
- **Acquisition:** traffic groups, visitor cohort conversion, a traffic-code scorecard and weekday/weekend comparison.
- **Engagement:** page counts, recorded duration, mean bounce and exit features, and purchase-outcome comparison.
- **Data model:** five lookup dimensions and one session-grain fact, with original measures and methodology.
- **Light overview:** the same overview metrics in an alternate light palette.
- **Phone layout:** native PBIR per-visual mobile placements for all five pages; the desktop navigation/background is excluded from phone view to avoid shrinking text.

![Phone layout design preview](assets/mobile-overview.png)

## Report page design previews

![Acquisition design preview](assets/acquisition.png)

![Engagement design preview](assets/engagement.png)

![Light overview design preview](assets/light-overview.png)

## Dataset and attribution

Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset* [Dataset]. UCI Machine Learning Repository. [DOI 10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q).

[Primary dataset and documentation](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) · [Kaggle mirror listing](https://www.kaggle.com/datasets/imakash3011/online-shoppers-purchasing-intention-dataset) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

This project uses the primary UCI download, not a Kaggle competition submission. The original source has 12,330 session feature vectors, 1,908 of which end in a purchase. It contains no missing fields. We retain all rows, including 125 feature-identical records, because the source has no original unique session IDs. The transformation adds an internal row key, derives page count and duration sums, and gives encoded categories readable labels without assigning invented channels, countries or device names.

![Data model page design preview](assets/data-model.png)

## Data model

![Model diagram](assets/Star-Schema.svg)

Five active, single-direction, one-to-many relationships connect Month, Visitor, Traffic, Day Type and Purchase Outcome to Sessions. The model stores all original observations in a compressed, embedded Power Query CSV, so the project can refresh without local file dependencies or credentials.

The README diagram is a separate original vector, not a Desktop Model view screenshot.

## Metric definitions and observed results

| Metric | Definition | All sample |
|---|---|---:|
| Sessions | Count of sampled records | 12,330 |
| Purchasing sessions | Count of records with purchase flag true | 1,908 |
| Conversion rate | Purchasing sessions / sessions | 15.47% |
| Mean bounce rate | Arithmetic mean of the source-derived bounce feature | 2.22% |
| Mean exit rate | Arithmetic mean of the source-derived exit feature | 4.31% |
| Average product minutes | Mean recorded product-page duration, converted from seconds | 19.91 |

The dataset describes a historical research sample, not a complete site analytics feed. January and April have no sampled rows; they are not zero-traffic months. The site, monetary revenue, channel names and region/browser/OS label mappings are not supplied. Page value is a source analytic feature, not actual revenue, and no currency is assigned. No claims of causal effects or site-wide extrapolation are made.

## Technical details

- Power BI Project (**PBIP**), enhanced report (**PBIR**), TMSL semantic model (**model.bim**), Power Query M and DAX.
- Native Power BI line, clustered column/bar, donut, table, slicer and navigation visuals. Native Card image measures handle the decorative frames and dynamic KPI sparklines using original SVG, not HTML or third-party visual packages.
- Download or clone all project files together. Open `Pulse Commerce.pbip` in current Power BI Desktop, enable PBIP/PBIR preview features if needed, select Refresh and open the report. Desktop page navigation may require Ctrl+Click; report tabs remain available.
- Select **View → Mobile layout** to inspect the phone layout, then publish to an authorized Power BI workspace if desired.
- Validation: report authoring CLI found zero errors and one warning due to unreachable PBIP root schema. Embedded fact data, relationships and every visual's model references were independently checked. Each mobile layout definition passed the official Microsoft mobile state schema. The report has not yet been rendered by a Power BI Windows or Service engine, so visual and interactive verification there remains necessary.

See `docs/data-dictionary.md`, `docs/audit.json`, `docs/validation.json` and `docs/walkthrough.md`.

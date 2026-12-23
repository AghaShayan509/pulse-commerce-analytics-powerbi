# E-commerce Customer Analytics | Power BI

## Video walkthrough

[![Watch the 60-second Power BI walkthrough](assets/live/overview.png)](https://raw.githubusercontent.com/AghaShayan509/pulse-commerce-analytics-powerbi/main/assets/live/E-commerce-Customer-Analytics-Power-BI-Walkthrough.mp4)

[▶ Watch or download the 60-second walkthrough (MP4)](https://raw.githubusercontent.com/AghaShayan509/pulse-commerce-analytics-powerbi/main/assets/live/E-commerce-Customer-Analytics-Power-BI-Walkthrough.mp4) · [English captions (SRT)](assets/live/E-commerce-Customer-Analytics.en.srt)

The video uses actual Power BI Service PDF-captured report states, including the verified May month filter; it is an edited walkthrough of those live exports, not a continuous screen recording.

## Live report captures

The clickable overview image above is the clean, actual published report canvas.

| Report state | Sessions | Purchasing sessions | Conversion |
|---|---:|---:|---:|
| All observed months | 12,330 | 1,908 | 15.5% |
| May filter selected | 3,364 | 365 | 10.9% |

![Actual Power BI May-filtered overview](assets/live/may.png)

![Actual published Power BI semantic model page](assets/live/data-model.png)

| Acquisition | Engagement |
|---|---|
| ![Actual Power BI acquisition page](assets/live/acquisition.png) | ![Actual Power BI engagement page](assets/live/engagement.png) |

![Actual Power BI light overview](assets/live/light-overview.png)

The six clean screenshots above come from the published report canvas, without Microsoft account details or browser interface. [Walkthrough source and media verification](assets/live/walkthrough-verification.json).

An interactive customer analytics report built on the documented, public UCI e-commerce session dataset. The report examines purchase intent, monthly session activity, visitor cohorts, anonymized traffic types and engagement patterns.

## Report design concepts

![Dark executive overview design concept](assets/desktop-overview.png)

*The following concept illustrations were used to plan the revised report direction. Actual Power BI Service renders are above.*

| Acquisition | Engagement |
|---|---|
| ![Acquisition design preview](assets/acquisition.png) | ![Engagement design preview](assets/engagement.png) |

### Alternate theme and phone layout

![Light executive overview design concept](assets/light-overview.png)

![Mobile design concept](assets/mobile-overview.png)

## Interactive features

- **Metric switch:** the native Volume / Conversion slicer controls a disconnected selector table and three DAX trend measures. Volume mode compares purchasing with non-purchasing sessions. Conversion mode shows the observed purchase rate in percent.
- **Filter-aware KPI storytelling:** native Card visuals render original DAX SVG images featuring dynamic miniature charts, gradient fills, contextual values and color accents. Month, visitor and traffic-code slicers filter the model.
- **Native analytical visuals:** smooth area-shaded line trends, segmented purchase-outcome bars, native donut charts, stacked page-depth columns and traffic scorecards. Chart tooltips include relevant session counts and conversion metrics.
- **Dynamic cohort composition:** DAX renders a segmented share strip showing returning, new and other visitors within the selected session population. The native visitor donut remains interactive.
- **Navigation:** transparent native navigation controls provide page access, a direct traffic-scorecard link and a switch between dark and light overview pages.
- **Mobile:** each of the five report pages has explicit native PBIR per-visual phone placements. Wide desktop backgrounds and sidebar navigation are excluded from the phone canvas.

## Data model

![Semantic model page design preview](assets/data-model.png)

![Actual semantic model relationship diagram](assets/Star-Schema.svg)

The report contains five active single-direction, one-to-many lookup relationships connected to the fact table at sampled-session grain. The Trend metric table is intentionally disconnected: its selection changes the trend measures rather than filtering the fact. All source observations are included in an embedded compressed CSV used by Power Query.

## Observed results

| Metric | Definition | Selected full sample |
|---|---|---:|
| Sessions | Count of sampled records | 12,330 |
| Purchasing sessions | Count with source purchase outcome true | 1,908 |
| Conversion rate | Purchasing sessions / sessions | 15.47% |
| Mean bounce rate | Arithmetic mean of the source bounce feature | 2.22% |
| Mean exit rate | Arithmetic mean of the source exit feature | 4.31% |
| Average product minutes | Mean recorded product-page duration, converted from seconds | 19.91 |

The source is a historical research sample, not a complete site analytics feed. January and April have no sampled rows; they are not zero-traffic months. The site, monetary revenue, channel names and region/browser/OS label mappings are not supplied. The revenue column is a Boolean purchase-outcome flag. Page value is an analytics feature, not actual revenue, and no currency is assigned. Relationships between browsing behavior and purchase outcome are descriptive, not causal.

## Dataset attribution

Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention Dataset* [Dataset]. UCI Machine Learning Repository. [DOI 10.24432/C5F88Q](https://doi.org/10.24432/C5F88Q).

[Primary dataset and documentation](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) · [Kaggle mirror listing](https://www.kaggle.com/datasets/imakash3011/online-shoppers-purchasing-intention-dataset) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The original UCI CSV is included unmodified. All 12,330 records are retained, including 125 feature-identical rows, because no source session identifiers are supplied. A sequential internal key is added, page count and duration sums are derived, and encoded categories receive readable labels without invented channel, country or device names.

## Desktop compatibility patch

Power BI Desktop rejected the reserved table name `Measures`. The table is now named `Analytics Measures`, and all native report field bindings and semantic model references have been migrated. The remaining model tables use explicit Dim, Fact or Selector names to avoid exact engine-keyword collisions. The source rows, measures, report design, mobile layouts and project filenames are unchanged. The compatibility patch was validated structurally, and the corrected report was opened in Power BI Desktop and published to Power BI Service.

## Implementation and validation

- Power BI Project (PBIP), enhanced report (PBIR), TMSL semantic model (model.bim), Power Query M and DAX.
- 85 native visual containers, 53 explicitly configured mobile placements across five report pages, 50 measures, 16 native charts with tooltip fields and 122 checked model-field references.
- Microsoft report authoring CLI: **0 errors** for the Desktop compatibility patch; one warning because the remote root PBIP schema was unreachable (the root file is unchanged). All five model relationships, compressed fact data, SVG frame XML, selector bindings and official mobile layout schema were independently validated.
- Actual Power BI Service rendering is verified for all five report pages. The May month filter was applied and exported from the published report, and its session counts and conversion rate match the model. The walkthrough is an edited sequence of genuine report exports, not a continuous screen recording. Other interactions and phone rendering have not been independently recorded.

Download or clone all project files together. Open `E-commerce Customer Analytics.pbip` in current Power BI Desktop, refresh, and test the navigation, filters and trend selector. Select **View → Mobile layout** to inspect the phone placements. No external credentials or absolute file paths are required to refresh the embedded data.

See [data dictionary](docs/data-dictionary.md), [audit](docs/audit.json), [validation](docs/validation.json) and [original walkthrough plan](docs/walkthrough.md).

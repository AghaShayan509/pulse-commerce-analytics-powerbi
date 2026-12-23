# Data dictionary

## Session fact
Each of the 12,330 original observations is retained as a unique row using a generated sequential Session ID. The original dataset has no session identifier; this key is not a user ID.

| Model field | Original source / transformation |
|---|---|
| Session ID | Added row number |
| Month Key | Month converted to calendar month order; no year/date is inferred |
| Visitor Key | New, returning, or other visitor |
| Traffic Key | Original anonymized TrafficType code |
| Day Key | Weekend boolean mapped to 0/1 |
| Outcome Key | Revenue boolean mapped to 0/1 (purchase occurrence, not amount) |
| OS Code, Browser Code, Region Code | Original categorical integers; mappings unavailable |
| Administrative Pages / Seconds | Administrative / Administrative_Duration |
| Information Pages / Seconds | Informational / Informational_Duration |
| Product Pages / Seconds | ProductRelated / ProductRelated_Duration |
| Total Pages | Sum of three page counts |
| Total Seconds | Sum of three recorded durations, treated as seconds |
| Bounce Rate, Exit Rate | Google Analytics-derived source features, decimal proportions |
| Page Value | Original PageValues feature; no currency supplied |
| Special Day Score | Source value representing proximity to special day |

## Dimensions
Month: all 12 month labels, chronological sorting and derived quarter. Only ten months have actual observations.
Visitor: exact three groups, displayed as readable labels.
Traffic: all 20 numeric source codes; group top five by total sample (01, 02, 03, 04, 13) plus Other codes, with ungrouped code available.
Day Type: weekday / weekend.
Purchase Outcome: no purchase / purchase.

## Checks
All fact keys resolve to unique dimension keys. No source missing values. 125 duplicated feature vectors retained because no actual source identifier exists. Monetary revenue, live traffic total, real channel names, exact dates and identities are not available.

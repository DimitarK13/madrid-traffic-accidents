# Madrid Traffic Accidents

## 1. Project Overview

This project analyses traffic accidents recorded by Madrid's Municipal Police (Policía Municipal) in the city of Madrid between 2019 and 2025, using the open dataset Accidentes de tráfico de la Ciudad de Madrid published on the City Council's open data portal (datos.madrid.es).

## 2. Objectives

- Measure the trend in accidents, casualties and serious outcomes from 2019 to 2025, including the COVID-19 disruption in 2020 and the recovery afterwards.
- Identify temporal patterns: the hours, weekdays and months with the most accidents, and those with the highest share of serious outcomes.
- Identify spatial patterns: the districts and specific locations (hotspots) with the most accidents and the most killed-or-seriously-injured (KSI) casualties.
- Find out which factors are linked to serious outcomes: accident type, road-user type, vehicle type, age group, weather, and positive alcohol or drug tests.
- Communicate the findings in an interactive dashboard and concrete, data-backed recommendations.

## 3. Research Questions

1.  How have the number of accidents in Madrid changed from 2019 to 2025?
2.  Are serious accidents concentrated at specific times of day?
3.  Which districts and specific locations have the most accidents and the most KSI (killer-or-seriously-injured) casualties?
4.  Which accident types are associated with more severe outcomes?
5.  Which road users and age groups are most likely to be killed or seriously injured when involved in an accident?

## 4. Data Quality Assessment

- Grain is one row per person, not per accident.
- Injury severity is a numeric code (01–07, 14, 77, blank)

## 5. Analysis

<!-- One subsection per research question, for example:

### <Research question>

#### Approach

Which columns, groupings and metrics you used, and why.

#### Key findings

The numbers and what they mean. Embed the chart:

![Chart title](../visualizations/chart-title.png)
-->

## 6. Conclusions and Recommendations

<!-- A short answer to each research question, then concrete recommendations. -->

## 7. Limitations

- Severity is recorded early. Injury severity reflects medical care at or shortly after the accident (e.g. "died within 24 hours"). Later deterioration or deaths may not be captured, so serious outcomes may be slightly undercounted.
- Coding and missing values. Weather, vehicle type, age and sex include "unknown" values, and categories are entered by officers on scene, so some misclassification is likely.
- Alcohol and drug results are incomplete. A positive result is only recorded when a test was done, and testing isn't universal, so the absence of a positive result doesn't mean the person was sober.

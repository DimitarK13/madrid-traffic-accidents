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
3.  Which districts and specific locations have the most accidents and the most KSI (killed-or-seriously-injured) casualties?
4.  Which accident types are associated with more severe outcomes?
5.  Which road users and age groups are most likely to be killed or seriously injured when involved in an accident?

## 4. Data Quality Assessment

- Grain is one row per person, not per accident.
- Injury severity is a numeric code (01–07, 14, 77, blank)

## 5. Analysis

### How have the number of accidents in Madrid changed from 2019 to 2025?

To answer this question, I looked at the number of accidents, number of fatal accidents and number of serious accidents over the years. Besides that I wanted to see if there's a trend in alcohol use and drug use.

#### Key findings

During the Covid years (2020 and 2021), accidents dropped significantly.

However, the amount of fatal accidents didn't drop. In fact, the most amount of fatal accidents recorded was in 2020, in the year with the least amount of accidents.

Overall there seems to be no general trend during the 7 year time period.

### Are serious accidents concentrated at specific times of day?

To answer this question, I looked at the number of accidents and number of fatal accidents grouped by the hour of day.

#### Key findings

The hours with most fatal accidents are mostly concentrated in the later hours of the day - the top 4 are between 17:00 and 21:00, with after 00:00 being the hours with least amount of fatal accidents.

The tables seem to somewhat correlate - the most amount of accidents also happen after noon and before midnight, but they don't align 100%.

### Which districts and specific locations have the most accidents and the most KSI (killed-or-seriously-injured) casualties?

To answer this question, I looked at the number of accidents, number of serious accidents (death within 24 hours and hospitalization for more than 24 hours) and the rate of serious accidents, grouped by districts.

#### Key findings

Chamberi has the highest rate (**3.14%** of accidents being serious), and Barajas has the lowest rate (**1.62%** of accidents being serious).

### Which accident types are associated with more severe outcomes?

To answer this question, I looked at the number of accidents, number of serious accidents (death within 24 hours and hospitalization for more than 24 hours) and the rate of serious accidents, grouped by accident types.

#### Key findings

Pedestrians getting hit by a vehicle result in the most amount of serious accidents - **12.57%** of accidents end up as serious.

The second category with highest rate of serious accidents are 'drops' with **3.69%** of accidents being serious.

### Which road users and age groups are most likely to be killed or seriously injured when involved in an accident?

To answer this question, I looked at two things:

1. Number of people involved, number of serious accidents and rate of serious accidents, grouped by vehicle type.
2. Number of people involved, number of serious accidents and rate of serious accidents, grouped by age groups.

#### Key findings

People on motorcycles of all categories have the highest risk of serious accidents.

People above 74 years old have the highest rate of serious accidents - involving death or hospitalization for more than 24 hours.

The age group with most amount of people involved in accidents are from 25, all the way up to 49, all age groups having more than 30,000 people involved.

## 6. Conclusions and Recommendations

<!-- A short answer to each research question, then concrete recommendations. -->

1. Overall there seems to be no general trend during the 7 year time period.
2. The hours with most fatal accidents are mostly concentrated in the later hours of the day.
3. Chamberi has the highest rate (**3.14%** of accidents being serious), and Barajas has the lowest rate (**1.62%** of accidents being serious).
4. Pedestrians getting hit by a vehicle result in the most amount of serious accidents - **12.57%** of accidents end up as serious.
5. People above 74 years old have the highest rate of serious accidents - involving death or hospitalization for more than 24 hours.

## 7. Limitations

- Severity is recorded early. Injury severity reflects medical care at or shortly after the accident (e.g. "died within 24 hours"). Later deterioration or deaths may not be captured, so serious outcomes may be slightly undercounted.
- Coding and missing values. Weather, vehicle type, age and sex include "unknown" values, and categories are entered by officers on scene, so some misclassification is likely.
- Alcohol and drug results are incomplete. A positive result is only recorded when a test was done, and testing isn't universal, so the absence of a positive result doesn't mean the person was sober.

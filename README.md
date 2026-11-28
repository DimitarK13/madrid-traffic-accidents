# Madrid Traffic Accidents

## Overview

This project aims to investigate traffic accidents in Madrid, Spain, from 2019 to 2025. The data was obtained from Madrid City Council's open data portal.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
# put the yearly CSVs from datos.madrid.es (dataset 300228) into data/raw/
python scripts/profile_data.py    # writes a data-quality profile to reports/data-profile.md
```

## Dataset

- Source: Madrid City Council open data portal (datos.madrid.es), dataset 300228, "Accidentes de tráfico de la Ciudad de Madrid" (Policía Municipal)
- Geographic coverage: Madrid, Spain
- Time period: 01.01.2019 - 31.12.2025

## Research Questions

1.  How have the number of accidents in Madrid changed from 2019 to 2025?
2.  Are serious accidents concentrated at specific times of day?
3.  Which districts and specific locations have the most accidents and the most KSI (killer-or-seriously-injured) casualties?
4.  Which accident types are associated with more severe outcomes?
5.  Which road users and age groups are most likely to be killed or seriously injured when involved in an accident?

## Technologies

- Python
- Pandas
- NumPy
- Tableau
- Jupyter Notebook

## Project Structure

```text
madrid-traffic-accidents/
├── data/
│   ├── raw/        # Original data as downloaded (not committed)
│   └── processed/  # Cleaned data from 02-data-preparation (not committed)
├── notebooks/      # 01 initial analysis, 02 data preparation, 03 exploratory analysis
├── reports/        # report.md (analytical report), data-profile.md (generated)
├── visualizations/ # Exported charts used in the report
├── scripts/        # download-data.py, profile_data.py
├── README.md
├── requirements.txt
└── .gitignore
```

# Madrid Traffic Accidents

## Overview

_TODO_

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
- Geographic coverage: _TODO_
- Time period: _TODO_

## Research Questions

- _TODO_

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

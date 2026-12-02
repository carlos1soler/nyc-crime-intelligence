# NYC Crime Intelligence

## Project Overview

NYC Crime Intelligence is a data analytics project designed to explore, process, and visualize reported crime complaints across New York City from 2006 to 2026.

The project combines Python, SQL, geospatial analysis, and Power BI to identify patterns in reported crime, examine temporal trends, and understand geographic distributions across NYC.

## Objectives

- Analyze long-term trends in reported crime complaints.
- Identify the most frequently reported crime categories.
- Explore crime patterns across NYC boroughs and ZIP Code Tabulation Areas (ZCTAs).
- Examine temporal patterns by year, month, day, and time.
- Develop interactive dashboards to communicate findings.

## Technology Stack

- Python: Data acquisition, cleaning, processing, and analysis.
- Pandas / PyArrow: Data manipulation and Parquet storage.
- SQL / PostgreSQL: Data management and analytical queries.
- Geospatial analysis: Geographic mapping and spatial joins.
- Power BI: Interactive dashboards and visualizations.

## Data Sources

- NYC Open Data - NYPD Complaint Data (Historic).
- NYC Open Data - NYPD Complaint Data (Current).

The raw datasets are stored locally and are intentionally excluded from this repository due to their size.

## Project Structure

```text
NYC CRIME/
|-- data/
|   |-- raw/
|   |-- processed/
|   |-- reference/
|   |-- aggregated/
|-- notebooks/
|-- powerbi/
|-- reports/
|-- sql/
|-- src/
|   |-- analytics/
|   |-- database/
|   |-- extraction/
|   |-- geospatial/
|   |-- processing/
|-- .gitignore
|-- README.md
|-- requirements.txt
```

## Project Status

**Current phase:** Data acquisition completed for 2006-2026. Data validation, standardization, and analytical development are forthcoming.

## Disclaimer

This project analyzes reported crime complaints. Complaint records do not necessarily represent confirmed criminal offenses or actual crime prevalence.
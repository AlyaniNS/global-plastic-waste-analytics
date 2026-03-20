# Environmental Waste - Global Plastic Waste Analytics

A portfolio project where I built an end-to-end analytics workflow: from raw multi-source data to a published Power BI dashboard.

## Why I Built This

I wanted to demonstrate practical analytics skills on a real environmental topic with messy, non-uniform public data.

Plastic waste is a good case for this because it involves:

- Different sources with different schemas
- Mixed country naming standards
- Aggregate rows mixed with country-level rows
- Different time coverage across datasets

The latest data in this project mostly reaches 2023, so this is positioned as a data engineering and analytics case study, not a real-time monitoring system.

## Project Goals

- Build a clean, reliable master dataset for country-level analysis
- Create additional time-series outputs for trend visuals
- Publish an interactive dashboard that is easy to explore and explain

## Power BI Dashboard

Live dashboard:

[Open Live Dashboard](https://app.powerbi.com/view?r=eyJrIjoiZjUwOWVmYzgtNjViMS00MjlhLWIzMjYtZDNjMWVjYmJlMjk3IiwidCI6ImQ3NTYxZDFkLTI4MDctNDYwNy1iMjE2LTQ2Y2QxNTg2ZTQ4ZSIsImMiOjEwfQ%3D%3D)

Preview:

![Power BI Dashboard Preview](assets/dashboard_preview.png)

## Business Questions Answered

- Which countries generate the highest total plastic waste?
- Which countries have the highest mismanaged plastic waste per capita?
- How has global plastic production changed over time?
- How does plastic fate differ across regions (recycled, incinerated, mismanaged, landfilled)?
- Which countries rely heavily on plastic waste imports?

## Data Sources

Raw files are in the `dataset/` folder.

- Kaggle: Plastic Waste Around the World
- Our World in Data (OWID):
  - Mismanaged plastic waste per capita
  - Plastic fate (absolute)
  - Share plastic fate (percent)
  - Global plastics production
  - Plastic waste imports
  - Share of global plastic waste emitted to the ocean

## Data Processing Workflow

Main notebook: `notebook/cleaning_merging.ipynb`

1. Load and inspect all source datasets
2. Standardize column names and data types
3. Resolve country entities with ISO3 mapping
4. Remove non-country aggregate rows for country analysis
5. Build snapshot tables for comparable joins
6. Merge into a master table
7. Export BI-ready outputs to `cleaned_data/`

## Tech Stack Used

- Python
- Pandas
- NumPy
- PyCountry
- Jupyter Notebook
- Power BI
- GitHub

## Key Skills Demonstrated

- Data cleaning and schema harmonization
- Entity resolution (country + ISO3 standardization)
- Snapshot and time-series dataset design
- Handling incomplete and mixed-granularity data
- BI data modeling preparation
- Data storytelling through dashboard design

## Output Files

Primary outputs in `cleaned_data/`:

- `master_plastic_waste.csv`
- `global_production_trend.csv`
- `plastic_fate_timeseries.csv`

## Project Structure

- `dataset/` - raw source data
- `notebook/` - cleaning and merging notebook
- `cleaned_data/` - final analytics-ready outputs
- `assets/` - dashboard preview image

## Limitations

- Source years are not fully aligned across datasets
- Several metrics have partial country coverage
- Some fate metrics are limited to a small set of countries at country-level granularity

These limitations are documented and handled during transformation so the dashboard remains interpretable.

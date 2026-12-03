<p align="center">
  <a href="https://github.com/Nora-Research-Lab">
    <img src="https://img.shields.io/badge/GitHub-NORA%20Research%20Lab-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://huggingface.co/NoraResearchLab">
    <img src="https://img.shields.io/badge/Hugging%20Face-NoraResearchLab-FFD21E?style=for-the-badge&logo=huggingface&logoColor=yellow" alt="Hugging Face"/>
  </a>
  <a href="https://www.linkedin.com/company/nora-research-lab">
    <img src="https://img.shields.io/badge/LinkedIn-NORA%20Research%20Lab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/noraresearchlab">
    <img src="https://img.shields.io/badge/X-@noraresearchlab-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/>
  </a>
</p>

<p align="center">
  🌐 <a href="https://www.noraresearchlab.site">www.noraresearchlab.site</a>
</p>

# The Heat Trend of South Africa

> Analysis of land surface temperature trends in South Africa from 2019 to 2023 using MODIS LST and ERA5 data.

## 🔗 Quick Links

- [🌐 Website](https://www.noraresearchlab.site)
- [📰 Project update](https://www.noraresearchlab.site/#/publication/heat-trend-south-africa)
- [🤗 Hugging Face](https://huggingface.co/datasets/NoraResearchLab/heat-trend-south-africa)
- [💻 GitHub](https://github.com/Nora-Research-Lab/heat-trend-south-africa)
- [💼 LinkedIn](https://www.linkedin.com/company/nora-research-lab)

## Overview
This repository contains the results of a study on the heat trend of South Africa from 2019 to 2023. The analysis uses MODIS Land Surface Temperature (daytime) and ERA5 reanalysis air temperature data to compute annual, monthly, and spatial statistics.

## Contents
| File | Description |
|------|-------------|
| `the-heat-trend-of-south-africa-research-report.pdf` | Full PDF report with methodology, figures, and conclusions |
| `the-heat-trend-of-south-africa-report.json` | Structured JSON record of the research |
| `assets/chart_timeseries.png` | Time‑series plot of annual mean temperatures |
| `assets/chart_timeseries-1.png` | Alternative time‑series plot |
| `assets/chart_monthly_climatology.png` | Monthly climatology plot |
| `assets/chart_monthly_climatology-1.png` | Alternative monthly climatology plot |
| `assets/chart_annual_trend.png` | Annual trend plot |
| `assets/chart_annual_trend-1.png` | Alternative annual trend plot |
| `assets/chart_distribution.png` | Distribution of temperature values |
| `assets/chart_distribution-1.png` | Alternative distribution plot |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/charts/series/annual-aggregation.csv` | Annual mean, max, min temperatures (2019‑2023) |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/charts/series/monthly-climatology.csv` | Monthly mean and median temperatures |
| `turns/turn-02-what-is-the-land-surface-temperature-trend-sen-s-slope-for-each-major/charts/series/annual-aggregation.csv` | Annual statistics for Sen’s slope analysis |
| `turns/turn-02-what-is-the-land-surface-temperature-trend-sen-s-slope-for-each-major/charts/series/monthly-climatology.csv` | Monthly climatology for Sen’s slope analysis |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/datasets/csv/grid_statistics.csv` | Grid‑cell statistics |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/datasets/geojson/study_area.geojson` | GeoJSON of the study area |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/datasets/json/analysis_result.json` | JSON of analysis results |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/datasets/json/analysis_statistics.json` | JSON of analysis statistics |
| `turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/datasets/json/final_answer.json` | Final answer JSON |

## Data Structure
The dataset includes CSV files with annual and monthly temperature statistics, a GeoJSON file defining the study area, and JSON files summarising analysis results and statistics.

## Usage
```python
import pandas as pd

# Load annual aggregation
annual = pd.read_csv('turns/turn-01-what-is-the-land-surface-temperature-trend-over-south-africa-16-e-33-e/charts/series/annual-aggregation.csv')
print(annual.head())
```

## Methodology and Sources
The analysis follows the workflow described in the PDF report:
1. Extract MODIS LST daytime data (8‑day composites, 1 km resolution) for 2019‑2023.
2. Aggregate to annual and monthly means.
3. Compute linear trends and Sen’s slope for each grid cell.
4. Overlay country boundaries to summarise by country.
5. Validate with ERA5 Land monthly air temperature.

Sources: MODIS Terra LST Day, ERA5Land monthly air temperature.

## Limitations
- The study area GeoJSON is provided but not validated against official administrative boundaries.
- No rows were produced for pixel sample CSVs, indicating that sample extraction was not performed.
- The analysis focuses on daytime LST; nighttime LST results are not included.

---

<p align="center">Published by <a href="https://www.noraresearchlab.site">NORA Research Lab</a></p>

# urban-heat-stress-nigeria
Python workflow for assessing temperature, humidity, heat index, and heat-wave trends across Nigerian state capitals using ERA5-Land reanalysis data.
# Heat Stress Trends Across Nigerian State Capitals (1992–2025)

## Workflow

### ERA5-Land data acquisition

Downloads hourly ERA5-Land climate variables from the Copernicus Climate Data Store (CDS).

Variables:
- 2-m air temperature
- 2-m dewpoint temperature

Output:
- NetCDF files

---

### Data preprocessing

Prepares the hourly datasets for analysis.

Tasks:
- Read NetCDF files
- Convert temperature from Kelvin to °C
- Calculate relative humidity
- Aggregate hourly data
- Produce daily statistics
- Export processed datasets

Output:
- Daily temperature and relative humidity files

---

### Heat Index calculation

Calculates the daily maximum Heat Index following the NOAA/Rothfusz regression.

Output:
- Daily Heat Index
- Annual Heat Index statistics

---

### Heat-wave detection

Identifies heat-wave events using the percentile-based definition adopted in the manuscript.

Calculates:
- Heat-wave days
- Event duration
- Number of events
- Maximum duration

Output:
- Annual heat-wave metrics


###  Trend analysis

Performs statistical analyses.

Methods include:
- Mann–Kendall trend test
- Sen's slope estimator
- Linear regression

Outputs:
- Trend estimates
- p-values
- Summary statistics


###  Figures

Generates all figures presented in the manuscript, including:
- Temperature trends
- Relative humidity trends
- Heat Index trends
- Heat-wave trends
- Spatial maps
- Scatter plots
- Boxplots

---

### Summary tables

Produces the tables included in the manuscript and supplementary material.

Outputs:
- Annual statistics
- Decadal trends
- Zonal summaries

---

## Software

Python 3.x

Main packages:

- pandas
- numpy
- xarray
- scipy
- matplotlib
- geopandas
- pymannkendall
- cartopy
- rasterio

All package versions are listed in `requirements.txt`.

## Data

ERA5-Land hourly reanalysis data are available from the Copernicus Climate Data Store:

https://cds.climate.copernicus.eu/

Raw ERA5-Land files are **not included** in this repository because they are publicly available from the CDS.

This repository contains only:

- processing scripts
- analysis notebooks
- derived annual datasets
- figures
- tables

## Reproducibility

Running the notebooks in numerical order reproduces all analyses, tables, and figures reported in the manuscript.

## Citation

If you use this code, please cite the associated manuscript.

# urban-heat-stress-nigeria

Python workflow for assessing temperature, humidity, heat index, and heat-wave trends across Nigerian state capitals using ERA5-Land reanalysis data.

## Overview

This repository provides the Jupyter notebook used to process ERA5-Land hourly data, calculate heat-stress indicators, detect heat waves, perform trend analyses, and generate the figures and tables presented in the associated manuscript.

## Workflow

The notebook includes:

- **ERA5-Land data processing**
  - Acquisition of 2-m air temperature and dewpoint temperature data
  - Conversion of temperature units
  - Calculation of relative humidity
  - Aggregation from hourly to daily statistics

- **Heat stress assessment**
  - Calculation of daily maximum Heat Index using the NOAA/Rothfusz regression
  - Derivation of annual heat-index statistics

- **Heat-wave analysis**
  - Detection of heat-wave events based on the selected percentile threshold
  - Calculation of heat-wave frequency, duration, and annual metrics

- **Trend analysis**
  - Mann–Kendall trend test
  - Sen's slope estimation
  - Linear regression analysis

- **Visualization and outputs**
  - Climate trend figures
  - Heat-index and heat-wave plots
  - Spatial maps
  - Summary tables

## Data

ERA5-Land hourly reanalysis data are obtained from the Copernicus Climate Data Store:

https://cds.climate.copernicus.eu/

Raw ERA5-Land files are not included in this repository. Only the analysis workflow, derived datasets, figures, and tables are provided.

## Software

The workflow was developed in Python 3.x using:

- pandas
- numpy
- xarray
- scipy
- matplotlib
- geopandas
- pymannkendall
- cartopy
- rasterio

Required package versions are provided in `requirements.txt`.

## Reproducibility

Running the notebook sequentially reproduces the data processing, statistical analyses, and figures presented in the manuscript.

## Citation

If you use this workflow, please cite the associated manuscript.

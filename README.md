# Satellite-Based Crop Health and Wheat Yield Analysis

## Project Overview
This project explores the use of Sentinel-2 satellite imagery, vegetation indices, and weather data to analyse wheat vegetation health and compare wheat yield prediction models across districts in Haryana, India.

The main objective is to investigate whether satellite-derived vegetation information (NDVI) adds predictive value beyond conventional features such as weather conditions and previous-year crop yield.

## Objectives
- Extract vegetation information from Sentinel-2 satellite imagery using Google Earth Engine.
- Calculate NDVI (Normalized Difference Vegetation Index) for wheat-growing seasons.
- Classify district-level vegetation conditions using NDVI thresholds.
- Combine satellite data with historical wheat production and weather records.
- Compare a conventional yield model against a model that also incorporates satellite-derived NDVI.

## Data Sources
- **Satellite imagery:** Sentinel-2 Surface Reflectance Harmonized, accessed through Google Earth Engine.
- **Agricultural data:** Historical district-level crop production and yield records for Haryana.
- **Weather data:** Historical ERA5 weather data accessed through Open-Meteo.

## Methodology

### 1. Agricultural Data Preparation
Historical wheat production records were filtered for Haryana and cleaned. District-level yield, cultivated area, and previous-year yield were used to prepare the modelling dataset.

### 2. Satellite Image Processing
Sentinel-2 imagery was processed in Google Earth Engine. Cloud and shadow-affected pixels were filtered using the Scene Classification Layer (SCL).

NDVI was calculated using:

NDVI = (NIR - Red) / (NIR + Red)

For Sentinel-2, the NIR and Red bands correspond to B8 and B4 respectively.

Seasonal median NDVI composites were generated for the wheat-growing seasons, and mean NDVI was extracted for district boundaries.

### 3. Vegetation Health Classification
District-level NDVI values were grouped into broad vegetation-condition categories:

- Low: NDVI below 0.2
- Moderate: NDVI from 0.2 to below 0.4
- Healthy: NDVI from 0.4 to below 0.6
- High: NDVI of 0.6 or above

These are exploratory thresholds and are not independently validated wheat-health classifications.

### 4. Weather and Yield Features
Historical weather variables included:
- Mean temperature
- Maximum temperature
- Minimum temperature
- Total precipitation

Previous-year wheat yield and cultivated area were also included as model features.

### 5. Model Comparison
Two Ridge Regression models were compared:

**Baseline model**
- Crop year
- District
- Cultivated area
- Previous-year yield
- Weather variables

**Satellite-enhanced model**
- All baseline features
- Mean seasonal NDVI

The comparison used a chronological split:
- Training: 2017–2018
- Testing: 2019

## Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Weather + Previous Yield | 0.3660 | 0.3996 | -1.0285 |
| Weather + Previous Yield + NDVI | 0.3659 | 0.3995 | -1.0280 |

Adding NDVI produced a very small improvement in MAE and RMSE. However, both models had negative R² scores, indicating weak predictive performance on the test data.

The results do not establish that satellite imagery substantially improves wheat-yield prediction. They suggest that further data collection and model development are needed.

## Project Outputs
- Sentinel-2 NDVI map for Karnal.
- Haryana district-level vegetation health analysis.
- Vegetation health summary.
- NDVI and wheat-yield comparison.
- Actual versus predicted wheat-yield visualisation.
- Final model comparison and prediction datasets.

## Limitations
- Satellite NDVI coverage was available for only 2017–2019 in the final joined dataset.
- The final modelling dataset contained 51 district-year observations across 17 districts.
- District-level NDVI is not specific to wheat fields and may include other land-cover types.
- Weather data was obtained using representative district coordinates rather than spatial averages across each district.
- The small dataset limits the reliability and generalisability of the model results.
- The vegetation-condition thresholds are exploratory.

## Tools and Technologies
- Python
- Google Colab
- Google Earth Engine
- Sentinel-2
- Pandas and NumPy
- Scikit-learn
- Matplotlib
- Open-Meteo API

## Conclusion
This project demonstrates an exploratory geospatial machine-learning workflow combining satellite-derived vegetation indices, historical agricultural records, and weather data. Although NDVI was successfully integrated into the yield modelling pipeline, its improvement over the baseline model was negligible. The findings highlight the importance of better spatial alignment, larger datasets, and field-level crop information for more reliable agricultural predictions.

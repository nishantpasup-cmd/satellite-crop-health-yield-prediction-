# Satellite-Based Crop Health Analysis and Wheat Yield Prediction

A geospatial and machine-learning project exploring satellite-derived vegetation health and historical wheat-yield data in **Karnal, Haryana, India**.

## Project Overview

This project combines Sentinel-2 satellite imagery, NDVI analysis and historical agricultural statistics to investigate crop-health monitoring and wheat-yield prediction.

It uses Google Earth Engine for satellite image processing and Python for data analysis and machine learning.

## Objectives

- Analyse historical wheat-yield trends.
- Retrieve and process Sentinel-2 satellite imagery.
- Calculate the Normalized Difference Vegetation Index (NDVI).
- Develop machine-learning models for wheat-yield prediction.
- Evaluate model performance and identify limitations.

## Technologies Used

- Python
- Google Colab
- Google Earth Engine
- Sentinel-2
- Pandas and NumPy
- Matplotlib and Seaborn
- Rasterio
- Scikit-learn

## Data Sources

**Agricultural data:** Crop Production Statistics India dataset, obtained from Kaggle.

**Satellite data:** Sentinel-2 Surface Reflectance imagery using the COPERNICUS/S2_SR_HARMONIZED collection in Google Earth Engine.

## Methodology

### 1. Historical Agricultural Data Analysis

The agricultural dataset was cleaned and filtered to analyse wheat production in Haryana.

- Karnal dataset: 23 annual observations (1997–2019).
- Haryana dataset: 467 observations across 22 districts.
- Training period: 1997–2014.
- Testing period: 2015–2019.

### 2. Satellite Image Processing

Sentinel-2 imagery was collected for Karnal from November 2018 to April 2019.

Cloud-filtered imagery was combined into a median composite, and NDVI was calculated using:

\[
NDVI = \frac{NIR-Red}{NIR+Red}
\]

### 3. Vegetation Health Analysis

The resulting district-wide NDVI image was exported and processed in Python.

The average NDVI was approximately **0.6259**.

### 4. Machine-Learning Models

Three approaches were evaluated:

- Simple mean baseline
- Random Forest Regression
- Linear Regression

Input features included crop year, district and cultivated area. Production was excluded to avoid target leakage.

## Results

### Karnal Wheat Case Study — 2019

| Parameter | Value |
|---|---:|
| Cultivated area | 178,400 |
| Production | 864,500 |
| Wheat yield | 4.85 |
| Average district-wide NDVI | 0.6259 |

### Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Simple baseline | 0.5884 | 0.6738 | -1.6384 |
| Random Forest | 0.8508 | 0.9231 | -3.9512 |
| Linear Regression | 0.2989 | 0.3794 | 0.1635 |

Linear Regression performed best among the tested approaches, although its predictive performance remained limited.

## Visualisations

### Karnal NDVI Map (2019)

![Karnal NDVI Map](Karnal_NDVI_Map.png)

### Actual vs Predicted Wheat Yield

![Actual vs Predicted Wheat Yield](Actual_vs_Predicted_Wheat_Yield.png)

## Limitations

- The Karnal-only historical dataset is relatively small.
- The NDVI image represents district-wide vegetation, not exclusively wheat fields.
- Historical NDVI data was not available for every district and year.
- NDVI was analysed separately and was not used as a feature in the trained yield-prediction models.
- Weather and soil variables were not incorporated.
- The models require further validation and improvement.

## Future Improvements

- Incorporate multi-year satellite observations.
- Identify wheat-specific cultivated areas.
- Integrate rainfall, temperature and soil information.
- Explore additional machine-learning algorithms.
- Investigate satellite-assisted yield prediction using matched historical observations.

## Conclusion

This project demonstrates a geospatial agricultural analysis workflow combining satellite imagery, vegetation-index calculation, historical agricultural data and machine-learning evaluation.

It provides a foundation for further exploration of satellite-assisted crop monitoring and agricultural yield estimation.

---

**Project status:** Prototype completed; further model development and validation required.

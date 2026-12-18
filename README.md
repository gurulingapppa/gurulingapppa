### Hi, I'm Gurulingappa 👋

**Senior Data Scientist | Geospatial Data Scientist**

I'm a data scientist who builds end-to-end machine-learning solutions, from messy raw data to validated
models running in production. My core strengths are general data science: feature engineering,
time-series modelling, ensemble learning, model validation and robustness testing, and turning results
into clear dashboards and decisions for stakeholders.

My domain specialty is **geospatial and Earth-observation data**. I work with satellite imagery
(Sentinel-1/2, Landsat), Google Earth Engine and STAC pipelines to answer questions about forests,
agriculture and climate risk at scale, across tens of thousands of farms and whole districts.

- 🤖 **Machine learning:** classification, regression, stacking ensembles, imbalanced data, forecasting
- 📈 **Time series:** feature extraction, gap-filling, change and event detection, seasonality
- ✅ **Validation:** holdout design, accuracy assessment, sensitivity and robustness analysis
- 🛰️ **Geospatial:** remote sensing, Earth Engine, raster/vector processing, large-scale extraction
- 📊 **Delivery:** reproducible pipelines, tested code, dashboards and reports

---

## ⭐ Start here: top 4 projects

### 1. [Eucalyptus Plantation Age Estimation & Harvest Detection](https://github.com/gurulingapppa/eucalyptus-plantation-age-estimation)
Predicts plantation age (Young / Mature / Old + continuous age) and recent harvest from Sentinel-1/2 monthly time series.
- Blended stacking ensemble: **73.3 % holdout accuracy** (3-class), **82.3 %** binary (0–2 yr vs 2+ yr)
- Multi-window training so one model works for any inference month
- Production inference on **~89,000 farms** (~2 min per 14k farms)
- `Python` `LightGBM` `XGBoost` `scikit-learn` `Sentinel-1/2`

### 2. [Climate Vulnerability Index (CVI)](https://github.com/gurulingapppa/climate-vulnerability-index)
End-to-end index from Earth Engine indicators to maps, validation, forecast and dashboard.
- **30 variables** (exposure, sensitivity, adaptive capacity) over **28 districts / 28,871 villages**, 2016–2025
- Robust ranking (Spearman ρ ≥ 0.92 across weighting methods); elevated in **12 of 16** documented disaster months
- LightGBM forecast beats the persistence baseline at 1–3 months ahead
- `Google Earth Engine` `PCA` `LightGBM` `Streamlit`

### 3. [Forest Loss Detection & Driver Attribution](https://github.com/gurulingapppa/forest-loss-attribution)
Detects tree-cover loss from Sentinel-2 and labels what replaced it (agriculture / barren / seasonal herbs).
- Hysteresis rule cut false loss by **97 %** in a stable forest
- Cross-checked against Hansen Global Forest Change
- `Google Earth Engine` `Sentinel-2` `NumPy` `time-series signatures`

### 4. [NDVI Signature-Based Tree Cover Mapping](https://github.com/gurulingapppa/ndvi-signature-tree-cover)
Classifies tree cover by matching each pixel's full-year NDVI curve against k-means signature libraries (nearest centroid).
- 36 composites per year from Sentinel-2 (Earth Engine) or Landsat 8/9 (Planetary Computer)
- Head-to-head comparison with a Dynamic World method across 4 regions: wins in dry deciduous forest (κ 0.47 vs 0.24), because the full-year curve sees the leaf-off season
- Chunked matching over millions of pixels; signature transferability tested across climate zones
- `Google Earth Engine` `Landsat` `k-means` `NumPy`

---

## 📂 More projects

| Project | What it does |
|---|---|
| [sentinel2-tree-cover-mapping](https://github.com/gurulingapppa/sentinel2-tree-cover-mapping) | Label-free 10 m tree-cover mapping; 73–85 % accuracy on forest areas |
| [satellite-timeseries-extraction](https://github.com/gurulingapppa/satellite-timeseries-extraction) | Monthly NDVI/BSI/SAR per farm polygon from public STAC data; numba zonal stats, OpenEO mapping |
| [crop-harvest-date-detection](https://github.com/gurulingapppa/crop-harvest-date-detection) | Pixel-level Rabi wheat harvest dates from Sentinel-2 NDVI (Punjab, median 9–10 April) |
| [geospatial-toolkit](https://github.com/gurulingapppa/geospatial-toolkit) | `geotk` CLI: validation, area IoU, mosaicking, forest fragmentation, cloud fill, zonal stats |

---

## 🛠️ Toolbox

**Remote sensing:** Sentinel-1/2, Landsat, Dynamic World, ESA WorldCover, Hansen GFC, NDVI/BSI/SAR indices, phenology, change detection<br>
**Geo stack:** Google Earth Engine · STAC / odc-stac · rasterio · GeoPandas · GDAL · OpenEO · QGIS<br>
**ML:** scikit-learn · XGBoost · LightGBM · stacking ensembles · SMOTE · k-means signatures<br>
**Data:** Python · NumPy · pandas · numba · AWS S3 · Airflow · DuckDB<br>
**Viz:** matplotlib · Plotly · Streamlit

---

## 📫 Reach me

- LinkedIn: `<your-linkedin-url>`
- Open to Geospatial / Remote Sensing / ML roles

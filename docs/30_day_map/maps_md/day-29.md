# Day 29. The Landscape in Pixels
![Project overview image](/30_day_map/maps_png/day_29_raster.png)
## Overview

- **Theme:** Raster
- **Project type:** Multispectral Satellite Image Analysis
- **Study area:** Vaishali District, Bihar, India
- **Satellite:** Sentinel-2
- **Spatial resolution:** 10 metres
- **Software:** Google Earth Engine, ArcMap 10.4

This project explores the landscape characteristics of Vaishali district using multispectral Sentinel-2 satellite imagery and raster-based spatial analysis. Four raster visualizations were developed to examine land surface characteristics, vegetation distribution and surface water features.

The analysis demonstrates how multispectral raster data can be transformed into meaningful geographical information through band combinations and spectral indices.

## Maps & Analysis

### 1. True Colour Composite (RGB)

The True Colour Composite uses the Red (B4), Green (B3) and Blue (B2) spectral bands to represent the Earth's surface in approximately natural colours.

- **Red:** Band 3 (B4)
- **Green:** Band 2 (B3)
- **Blue:** Band 1 (B2)

This visualization provides a natural representation of agricultural fields, settlements, vegetation, water bodies and other landscape features.

### 2. False Colour Composite (FCC)

The False Colour Composite combines Near Infrared, Red and Green bands to highlight vegetation characteristics and distinguish different land surface features.

- **Red:** Band 4 (B8)
- **Green:** Band 3 (B4)
- **Blue:** Band 2 (B3)

Healthy vegetation appears in shades of red, making it useful for identifying vegetation cover, agricultural patterns and variations in vegetation conditions.

### 3. Normalized Difference Vegetation Index (NDVI)

NDVI was calculated using the Near Infrared (B8) and Red (B4) bands to assess vegetation greenness and its spatial distribution.

**Formula:**

NDVI = (B8 - B4) / (B8 + B4)

The resulting index represents variations in vegetation response, ranging from negative values associated with water and other non-vegetated surfaces to positive values indicating vegetation.

### 4. Normalized Difference Water Index (NDWI)

NDWI was calculated using the Green (B3) and Near Infrared (B8) bands to identify and examine open-water features.

**Formula:**

NDWI = (B3 - B8) / (B3 + B8)

Positive NDWI values can help identify potential open-water surfaces, while negative values generally represent non-water features.

## Data Sources

- [Copernicus Sentinel-2 Mission](https://dataspace.copernicus.eu/)
- [Google Earth Engine](https://earthengine.google.com/)
- District boundary dataset used to define the Vaishali study area.

## Processing Workflow

1. Defined the Vaishali district boundary as the study area.
2. Retrieved Sentinel-2 Level-2A Surface Reflectance imagery.
3. Applied cloud masking and generated a median composite.
4. Exported four 10-metre spectral bands (B2, B3, B4 and B8).
5. Developed True Colour and False Colour composites in ArcMap 10.4.
6. Calculated NDVI and NDWI using Raster Calculator.
7. Applied suitable colour ramps and cartographic styling to prepare the final maps.

## Key Observations

The four raster visualizations provide complementary perspectives of the Vaishali landscape:

- **True Colour:** Represents the landscape in natural-looking colours.
- **FCC:** Highlights vegetation and helps distinguish land surface features.
- **NDVI:** Illustrates spatial variations in vegetation greenness.
- **NDWI:** Highlights potential surface-water features.

Together, these visualizations demonstrate the analytical value of multispectral satellite imagery for agricultural landscape assessment and environmental monitoring.

## Tools & Technologies

- Google Earth Engine
- ArcMap 10.4
- Sentinel-2 Multispectral Imagery
- Raster Calculator
- Multispectral Image Processing
- NDVI and NDWI Analysis

---

# HSF-JX Dataset

HSF-JX is a benchmark dataset for spatiotemporal fusion (STF) of agricultural remote-sensing imagery in high-standard farmland (HSF) scenarios. It was constructed from Sentinel-2 MSI and Sentinel-3 OLCI imagery acquired over Jingxian County, Hebei Province, China.

## Dataset overview

![HSF-JX study area and temporal image overview](figures/HSF-JX_overview.png)

The figure shows the study area in Jingxian County and representative coarse and fine images across the acquisition period.

## Overview

- **Study area:** Southern Jingxian County, Hebei Province, China
- **Approximate coverage:** 24 km × 20 km
- **Acquisition period:** 2023-07-16 to 2024-08-29
- **Number of dates:** 14 dates, approximately one pair per month
- **Image pair:** One Sentinel-2 image (`s2`) and one Sentinel-3 image (`s3`) for each date
- **Image shape:** 1000 × 1200 × 4 (height × width × bands)
- **File format:** GeoTIFF (`.tif`)
- **Coordinate reference system:** WGS 84 / UTM zone 50N (EPSG:32650)

The dataset covers typical crop phenological changes, including maize and winter wheat growth stages, harvesting, and crop rotation.

## File description

- `Sentinel-2/s2_YYMMDD.tif`: Sentinel-2 MSI image with relatively high spatial resolution
- `Sentinel-3/s3_YYMMDD.tif`: Sentinel-3 OLCI image with relatively coarse spatial resolution
- `YYMMDD`: Acquisition date; for example, `230716` represents 2023-07-16
- Each date contains one `s2` file and one `s3` file with the same date code

The preprocessing described in the accompanying paper includes radiometric calibration, atmospheric correction, geometric correction, band selection, spatial-resolution harmonization, and cross-sensor radiometric normalization. Sentinel-2 uses four bands: B02 (blue), B03 (green), B04 (red), and B8A (near-infrared). Four spectral bands are selected from Sentinel-3 OLCI. Please refer to the georeferencing information and pixel values stored in each GeoTIFF file.

## File naming and dates

| Date | Crop / phenological stage |
|---|---|
| 2023-07-16 | Maize, reproductive growth |
| 2023-08-10 | Maize, reproductive growth |
| 2023-09-16 | Maize, reproductive maturity |
| 2023-10-16 | Maize harvested; wheat sown |
| 2023-11-18 | Wheat, germination growth |
| 2023-12-03 | Wheat, germination growth |
| 2024-01-22 | Wheat, germination growth |
| 2024-02-16 | Wheat, germination growth |
| 2024-03-09 | Wheat, germination growth |
| 2024-04-18 | Wheat, reproductive growth |
| 2024-05-13 | Wheat, maturity |
| 2024-06-20 | Wheat harvested; maize sown |
| 2024-08-11 | Maize, reproductive growth |
| 2024-08-29 | Maize, reproductive growth |


## Example

```python
import rasterio

with rasterio.open("Sentinel-2/s2_230716.tif") as src:
    image = src.read()       # shape: (4, 1000, 1200)
    profile = src.profile    # CRS, transform, dtype, etc.
```

## Data access and attribution

The imagery originates from the Copernicus Sentinel missions. Please comply with the applicable Copernicus Sentinel data terms when redistributing or using the source data.

If you use HSF-JX, please cite the accompanying WIDENet paper:

> Wang, M., Shang, B., Yao, J., Zhao, X., and Vivone, G. *Wavelet-Integrated Dual-Information-Enhancement Network for Spatiotemporal Fusion of Agricultural Remote Sensing Imagery*. 2025.


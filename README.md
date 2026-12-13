# Sentinel1_Kyushu_Galibert
Sentinel-1 SAR flood mapping of the July 2017 Northern Kyushu heavy rainfall event.

# Sentinel-1 SAR Flood Mapping — Northern Kyushu, Japan (2017)

## Project overview

This project investigates the potential and limitations of Sentinel-1 Synthetic Aperture Radar (SAR) imagery for flood extent mapping following the July 2017 Northern Kyushu heavy rainfall event.

The study focuses on Asakura City and its surrounding areas, using a change detection methodology implemented in Python and Google Earth Engine.

## Methodology

- Selection of comparable pre-event and post-event Sentinel-1 acquisitions.
- Exploratory VV and VH backscatter analysis.
- Radiometric conversion and speckle filtering.
- Topographical and permanent-water masking.
- Backscatter ratio classification.
- Connected-pixel filtering.
- Area calculation and threshold sensitivity analysis.

## Main results

The reference classification identified 8.45 km² of potential inundation, corresponding to 1.42% of the study area.

Sensitivity analysis produced candidate inundation areas ranging from 4.30 to 16.54 km².

These results represent potential residual inundation and have not been independently validated.

## Reproducing the analysis

1. Download the Jupyter notebook or open it in Google Colab.
2. Ensure that you have access to Google Earth Engine.
3. Replace the Google Cloud project ID with your own Earth Engine-enabled project ID.
4. Authenticate your Google account.
5. Execute the notebook sequentially.

The required Python libraries are imported within the notebook. All geographical datasets are accessed through Google Earth Engine.

## Data sources

- Copernicus Sentinel-1 GRD
- NASA SRTM Digital Elevation Model
- JRC Global Surface Water

## Limitations

The methodology is exploratory and is affected by satellite acquisition timing, topography, spatial resolution, surface conditions and threshold selection.

The resulting maps should not be used as validated operational flood extent products.

## Author

Félix Galibert

MSc Environmental Hazards and Risks Management — M1

Université Côte d'Azur, 2026–2027

GIS Programming Project

## AI disclosure

OpenAI ChatGPT was used to assist with programming, methodological explanations, as well as debugging. Further details are provided in the notebook.

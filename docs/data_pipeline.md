# Data Pipeline

This section outlines the data pipeline for the ML project, detailing the steps from raw data acquisition to model-ready input.

## Overview
The data pipeline processes (e.g., raw image data) to produce clean, formatted inputs for the CNN model. It includes data collection, preprocessing, feature engineering, and splitting.

## Pipeline Flowchart
Below is a flowchart of the data pipeline:

```mermaid
graph LR
    A["Raw Data\n(e.g., Images)"] --> B["Data Collection\nDownload/Scrape"]
    B --> C["Preprocessing\nResize, Normalize"]
    C --> D["Feature Engineering\nAugmentation"]
    D --> E["Train-Test Split\n80-20"]
    E --> F["Model Input"]
```
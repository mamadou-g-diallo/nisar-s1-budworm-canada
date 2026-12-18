# Sentinel-1 and spruce budworm defoliation in Quebec

![Python](https://img.shields.io/badge/python-3.11-blue)
![License](https://img.shields.io/badge/code%20license-Apache--2.0-blue)
![Data](https://img.shields.io/badge/data%20license-CC--BY%204.0-lightgrey)

[Methods and detailed results](doc/results.md) · [Poster (French)](poster/poster_tbe_fr.pdf) ·
[Quick look](#quick-look) · [Contributing](CONTRIBUTING.md)

This repository tests whether Sentinel-1 C-band backscatter carries a usable signal of spruce budworm
(*Choristoneura fumiferana*) defoliation severity in the boreal forest of Saguenay–Lac-Saint-Jean,
Quebec. The reference is the Quebec government's own aerial-survey defoliation map (MRNF, 1967 to
today), and every input is open data: Sentinel-1 RTC from the Microsoft Planetary Computer, the MRNF
polygons from Données Québec, and tree-ring chronologies from the NOAA ITRDB.

Over five summers (2017–2025) and 1,329 polygons, simple radar descriptors (VV, VH, RVI) separate
defoliated from non-defoliated stands, but part of that separation is a spatial confound, and they do
not grade severity (Random Forest 38 % against a 57 % majority-class baseline; F1 0.55 / 0.27 / 0.10
for light / moderate / severe). Correcting for incidence angle, adding GLCM texture or fitting a Water
Cloud Model does not change this. A frozen self-supervised SAR model (SSL4EO-S12 embeddings with a
Random Forest) reaches 64 % and F1 0.72 / 0.58 / 0.39, a first result that still needs a spatial or
temporal hold-out. The nearest open tree-ring chronologies end in 1993–1995 and cannot validate the
radar index. Each test, including the negative ones, is described in [doc/results.md](doc/results.md).

Quick look
----------

The sample table produced by the pipeline is committed, so the main pattern can be checked without
downloading anything (severity 0 = not affected, 1 = light, 2 = moderate, 3 = severe):

```python
>>> import pandas as pd
>>> d = pd.read_csv("results/saguenay_lsj/sar_defoliation_samples.csv")
>>> d.groupby("severity").agg(n=("rvi_mean", "size"), rvi_median=("rvi_mean", "median"),
...                           vh_db_median=("vh_db_mean", "median")).round(2)
            n  rvi_median  vh_db_median
severity
0          37        0.82        -13.69
1         753        0.88        -15.78
2         448        0.87        -15.66
3          91        0.87        -15.42
```

Non-affected stands differ from defoliated ones; the three severity classes hardly differ from each
other.

Architecture
------------

```mermaid
flowchart TD
    subgraph Sources["External data sources (open, no account needed)"]
        S1[("Sentinel-1 RTC<br/>Microsoft Planetary Computer STAC")]
        TBE[("MRNF spruce budworm defoliation polygons<br/>Donnees Quebec, CC-BY 4.0")]
    end

    subgraph Pipeline["Pipeline (this repo)"]
        A["os1_download_data.py<br/>same relative orbit across years<br/>median summer composite (nisar_s1)"]
        B["os1_feature_extraction.py<br/>VV/VH to dB, RVI (nisar_s1)"]
        C["os1_join_defoliation.py<br/>zonal stats on TBE polygons<br/>plus negative sampling"]
        D["os1_exploratory_analysis.py<br/>Random Forest, 5-fold CV, SHAP"]
    end

    subgraph Outputs["Outputs"]
        R1[["sar_defoliation_samples.csv"]]
        R2[["rvi_by_severity.png"]]
        R3[["shap_summary.png"]]
    end

    S1 --> A --> B --> C
    TBE --> C
    C --> R1 --> D --> R2
    D --> R3

    classDef sourceStyle fill:#dbe9f7,stroke:#3a6ea5,stroke-width:1.5px,color:#000
    classDef pipelineStyle fill:#fdf0d5,stroke:#b8860b,stroke-width:1.5px,color:#000
    classDef outputStyle fill:#dff2df,stroke:#3c8c3c,stroke-width:1.5px,color:#000
    class S1,TBE sourceStyle
    class A,B,C,D pipelineStyle
    class R1,R2,R3 outputStyle
```

Every stage is a standalone script in `scripts/` driven by `scripts/config.py`, which centralizes the study area, the year
list, and the seasonal window — swapping the AOI is a matter of dropping a new shapefile in `data/shp/`
and setting one environment variable (`TBE_AOI`).

Shared processing package
-------------------------

The Sentinel-1 steps use [`nisar_s1`](https://github.com/mamadou-g-diallo/nisar-s1) (pinned release v0.5.0
in `requirements.txt`): scene search on Planetary Computer, choice of the common relative orbit, per-pixel
median composite (`nisar_s1.cband`), dB conversion and RVI (`nisar_s1.raster`, `nisar_s1.polarimetry`).
The same package runs two sister studies, so the three are reproducible with the same code:
[nisar-s1-forest-france](https://github.com/mamadou-g-diallo/nisar-s1-forest-france) (clear-cuts and a forested landslide in France) and
[nisar-s1-mangroves-senegal](https://github.com/mamadou-g-diallo/nisar-s1-mangroves-senegal) (mangroves of the Saloum delta, Senegal). Re-running the download with the package gives yearly composites identical bit for bit to those
behind the published results. Sentinel-1 InSAR coherence, the next descriptor to test, is available in
`nisar_s1.snap` (ESA SNAP graphs, including a two-step version for machines with little memory).

Repository structure
--------------------

```
.
├── scripts/
│   ├── config.py                     # AOI, years, season window, field names, paths
│   ├── os1_download_data.py          # Sentinel-1 RTC yearly composites, same orbit (nisar_s1)
│   ├── os1_feature_extraction.py     # VV_dB, VH_dB, RVI rasters and per-pixel anomalies
│   ├── os1_join_defoliation.py       # zonal stats × TBE polygons + negative sampling → CSV
│   ├── os1_exploratory_analysis.py   # Random Forest + SHAP, figures
│   ├── os1_severity_map.py           # TBE severity polygons over the Sentinel-1 composite
│   ├── os1_sar_variables_map.py      # VV/VH/RVI side-by-side maps
│   ├── os2_water_cloud_model.py      # single-angle Water Cloud Model calibration
│   ├── os2_join_defoliation_anomaly.py, os2_anomaly_correction.py   # per-pixel anomaly test
│   ├── os2_texture_glcm.py, os2_combined_features.py               # GLCM texture, matched comparison
│   ├── os2_pinn_illustration.py      # physics-informed network, synthetic data only
│   ├── os3_dendro_check.py, os3_dendro_sites_map.py                 # open ITRDB chronologies
│   └── os4_foundation_model_probe.py, os4_finetune.py               # SSL4EO-S12 probing, fine-tuning
├── data/
│   ├── shp/                # AOI definition (saguenay_lsj.shp), versioned
│   ├── dendro/             # ITRDB chronologies (.crn), versioned
│   ├── tbe_raw/            # MRNF archive, not versioned (download separately, see below)
│   └── saguenay_lsj/       # raw/ and processed/ rasters, not versioned (regenerated by the scripts)
├── results/
│   └── saguenay_lsj/       # CSV tables and figures, versioned
├── doc/results.md          # methods and detailed results of every step
├── poster/                 # poster (French)
└── requirements.txt
```

Getting started
---------------

```bash
git clone https://github.com/mamadou-g-diallo/nisar-s1-budworm-canada.git
cd nisar-s1-budworm-canada
pip install -r requirements.txt          # includes nisar_s1 v0.5.0

export TBE_AOI=saguenay_lsj

python3 scripts/os1_download_data.py        # Sentinel-1 RTC → data/<aoi>/raw/
python3 scripts/os1_feature_extraction.py   # VV_dB, VH_dB, RVI → data/<aoi>/processed/

# Download the MRNF archive manually (too large to version, see the Data sources section of doc/results.md),
# extract it under data/tbe_raw/, then:
python3 scripts/os1_join_defoliation.py     # → results/<aoi>/sar_defoliation_samples.csv
python3 scripts/os1_exploratory_analysis.py # → figures in results/<aoi>/
```

To run this on a different region: drop a new AOI polygon shapefile in `data/shp/`, set
`TBE_AOI=<name>`, and re-run the pipeline — no code changes required.

Citation
--------

See [CITATION.cff](CITATION.cff). Changes are listed in [ChangeLog](ChangeLog).

Acknowledgements
----------------

Defoliation data: © Ministère des Ressources naturelles et des Forêts du Québec, via
[Données Québec](https://www.donneesquebec.ca/recherche/fr/dataset/donnees-sur-les-perturbations-naturelles-insecte-tordeuse-des-bourgeons-de-lepinette),
licensed [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). Sentinel-1 data: © Copernicus
Sentinel data, processed by Microsoft Planetary Computer. Tree-ring chronologies: Krause & Morin, NOAA
NCEI ITRDB. The SSL4EO-S12 weights are those distributed with TorchGeo. Code development was assisted
by an AI coding tool; the study design, the tests run and the interpretation of the results are the
author's.

License
-------

The code is released under the [Apache License 2.0](LICENSE) (see also [NOTICE](NOTICE)). The data
keep the licences of their providers.

Author
------

Mamadou Galy Diallo, [galy.quantum@gmail.com](mailto:galy.quantum@gmail.com),
[github.com/mamadou-g-diallo](https://github.com/mamadou-g-diallo).

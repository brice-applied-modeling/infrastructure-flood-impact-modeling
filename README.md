# Infrastructure Flood Impact Modeling

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9?style=flat-square&logo=uv&logoColor=white)](https://docs.astral.sh/uv/)
[![Spyder](https://img.shields.io/badge/IDE-Spyder-FF0000?style=flat-square&logo=spyderide&logoColor=white)](https://www.spyder-ide.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[![USGS](https://img.shields.io/badge/Data-USGS-006B54?style=flat-square)](https://waterdata.usgs.gov/)
[![NOAA](https://img.shields.io/badge/Data-NOAA-003087?style=flat-square)](https://www.noaa.gov/)
![Research](https://img.shields.io/badge/Research-Computational%20Hydrology-0077B6?style=flat-square)
![Status](https://img.shields.io/badge/Status-Proposed%20Research-orange?style=flat-square)
![Phase](https://img.shields.io/badge/Phase%200-Data%20Feasibility-yellow?style=flat-square)

An independent computational research project investigating the relationship between hydrological conditions, surveyed infrastructure elevations, and potential flood exposure using publicly available government monitoring data.

## Project Overview

This project explores how changes in stream water levels affect infrastructure such as roads, bridges, embankments, pedestrian paths, and buildings. It combines civil engineering, computational hydrology, numerical methods, geospatial analysis, statistics, and machine learning.

The research uses the USGS Real-Time Flood Impact API to identify surveyed infrastructure reference points associated with streamgages. Historical hydrological observations will be investigated to determine whether infrastructure elevation exceedances can be reconstructed and forecast.

**Project status:** Proposed research; data feasibility investigation pending.

## Research Objectives

- Characterize surveyed infrastructure flood impact locations and associated streamgages.
- Investigate historical water level fluctuations and critical elevation exceedances.
- Apply numerical differentiation to estimate water level rates of rise.
- Analyze flood event frequency, magnitude, and duration.
- Investigate relationships between precipitation and hydrological response.
- Compare statistical and machine learning forecasting methods against simple baselines.
- Quantify uncertainty in estimated flood exposure and threshold forecasts.
- Document reproducible scientific methods, assumptions, and limitations.

## Mathematical Foundation

Infrastructure flood clearance is represented conceptually as:

$$
C(t) = z_c - h(t)
$$

where $C(t)$ is the remaining vertical clearance, $z_c$ is the critical infrastructure elevation, and $h(t)$ is the estimated water surface elevation at the infrastructure location. Elevations must use a compatible vertical datum.

The water level rate of rise can be approximated using a backward finite difference:

$$
r(t) \approx \frac{h(t)-h(t-\Delta t)}{\Delta t}
$$

These relationships provide a starting point for historical threshold analysis and predictive modeling. Streamgage observations cannot be assumed to represent water elevations at infrastructure locations without verification.

## Research Roadmap

| Phase | Focus | Investigations |
| --- | --- | --- |
| 0 | Data feasibility and verification | API access, coverage, historical observations, elevation compatibility |
| I | Infrastructure characterization | FI-001–FI-004 |
| II | Applied hydrological analysis | FI-005–FI-008 |
| III | Predictive modeling | FI-009–FI-010 |
| IV | Advanced computational research | FI-011–FI-015 |

Advanced investigations are conditional on the availability and suitability of the underlying observations.

## Data Sources

| Source | Intended application |
| --- | --- |
| USGS Real-Time Flood Impact API | Surveyed infrastructure reference points and streamgage associations |
| [USGS Water Data for the Nation](https://waterdata.usgs.gov/) | Historical and current hydrological observations |
| [USGS Water Data APIs](https://api.waterdata.usgs.gov/) | Programmatic hydrological data acquisition |
| [NOAA National Centers for Environmental Information](https://www.ncei.noaa.gov/) | Historical precipitation and meteorological observations |
| [National Weather Service](https://www.weather.gov/) | Hydrological forecasts, where available |

The proposed initial study region is Florida, subject to monitoring coverage and data availability. Original data units, observation quality flags, station identifiers, retrieval dates, and source metadata will be preserved. Engineering calculations will generally use US customary units.

## Computational Environment

| Technology | Application |
| --- | --- |
| Python 3.12 | Scientific computing |
| uv | Environment and dependency management |
| Spyder | Exploratory analysis and numerical modeling |
| requests | API data acquisition |
| NumPy and pandas | Numerical calculations and data processing |
| SciPy and SymPy | Scientific analysis and mathematical verification |
| Matplotlib | Scientific visualization |
| GeoPandas, Shapely, and Folium | Geospatial analysis and mapping |
| statsmodels and scikit-learn | Statistical and machine learning modeling |
| pytest | Computational verification |

## Getting Started

Once the repository environment has been initialized, install its declared dependencies using:

```bash
uv sync
```

The first research milestone is to retrieve and inspect flood impact reference points, identify associated streamgages, and verify whether historical threshold exceedances can be reconstructed reliably. Predictive modeling will follow only after data feasibility has been established.

## Research Documentation

- [Project Overview](docs/01_project_overview.md): Detailed research objectives, mathematical foundations, investigation roadmap, verification methodology, and Phase 0 feasibility checklist.

Research findings, figures, computational experiments, and scientific articles will be documented as investigations progress.

## Verification and Reproducibility

The research will emphasize documented data provenance, explicit units and elevation datums, mathematical verification, chronological validation of forecasting models, comparison against baseline methods, and transparent reporting of uncertainty and limitations.

## Engineering Applications

Potential applications include municipal infrastructure planning, transportation resilience, stormwater management, infrastructure asset management, flood mitigation planning, and capital improvement prioritization.

## Limitations and Disclaimer

This repository is intended for independent scientific research and educational purposes. It is not an operational flood warning system or a substitute for site-specific hydraulic analysis, professional engineering judgment, or official emergency guidance.

USGS observations may be provisional and subject to revision. Historical flood impacts may not be directly available through the Real-Time Flood Impact API. Critical elevation exceedance indicates potential exposure and does not independently establish infrastructure damage, structural failure, or quantified risk.

## License

The intended license for original source code is the MIT License. Third-party data and resources remain subject to their respective terms and attribution requirements.

## Acknowledgements

This research is made possible by publicly available hydrological and meteorological monitoring resources maintained by the U.S. Geological Survey, NOAA, and the National Weather Service. Specific datasets and scientific references will be cited in the associated research documentation.

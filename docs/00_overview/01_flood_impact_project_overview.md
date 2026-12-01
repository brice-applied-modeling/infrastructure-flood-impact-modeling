# Infrastructure Flood Impact Modeling and Risk Analytics

## 1. Project Overview

This independent computational research project investigates relationships between hydrological conditions, surveyed infrastructure elevations, and potential flood impacts using publicly available USGS observations, numerical methods, statistical analysis, geospatial analytics, and machine learning.

The primary objective is to characterize infrastructure flood exposure and evaluate methods for forecasting critical water elevation exceedances. The initial geographic focus is Florida, subject to monitoring coverage and data feasibility.

**Repository:** `infrastructure-flood-impact-modeling`  
**Status:** Proposed — data feasibility pending  
**Research discipline:** Computational hydrology and civil infrastructure engineering

## 2. Research Objectives

- Acquire and characterize surveyed flood impact reference points and associated streamgage observations.
- Establish compatible elevation datums and relationships between gage readings and infrastructure elevations.
- Reconstruct historical threshold exceedances where supported by observations.
- Quantify flood frequency, duration, magnitude, and water level rates of rise.
- Investigate rainfall and hydrological response relationships.
- Develop and compare statistical, numerical, and machine learning forecasting methods.
- Quantify predictive uncertainty and investigate regional infrastructure exposure.
- Document reproducible methods, assumptions, and limitations.

## 3. Data Sources

### 3.1 USGS Real-Time Flood Impact API

The API exposes surveyed locations associated with nearby real-time streamgages, including roads, bridges, embankments, pedestrian paths, and buildings. The supplied documentation identifies API version 1.12.0 and the relative production path `/rtfi-api`. Confirm the host and response schemas before implementation.  The api can be found at the following url: <https://api.waterdata.usgs.gov/rtfi-api/docs>

| Endpoint | Research application |
| --- | --- |
| `/referencepoints` | Reference point inventory |
| `/referencepoints/flooding` | Current flooding status |
| `/referencepoints/inactive` | Inactive locations |
| `/referencepoints/geojson` | Geospatial inventory |
| `/referencepoints/flooding/geojson` | Current flood impact mapping |
| `/referencepoints/{id}` | Individual reference point metadata |
| `/referencepoints/state/{state_id}` | State-level inventory |
| `/referencepoints/nwis/{nwis_id}` | USGS streamgage associations |
| `/referencepoints/nws/{nws_id}` | NWS site associations |
| `/states` | State identifiers |
| `/counties/state/{state_id}` | County metadata |
| `/nws_usgs` | NWS–USGS crosswalk |
| `/referencepoints/count/totals-by-state` | Monitoring coverage |

### 3.2 Supporting data

| Source | Application |
| --- | --- |
| [USGS Water Data APIs](https://api.waterdata.usgs.gov/) | Historical and continuous streamgage observations and metadata |
| [USGS Water Data for the Nation](https://waterdata.usgs.gov/) | Station discovery and observation review |
| [NOAA Climate Data](https://www.ncei.noaa.gov/cdo-web/) | Historical precipitation and meteorological observations |
| [National Water Prediction Service](https://water.noaa.gov/) | Hydrological forecasts where available |
| [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) | Optional terrain information for advanced investigations |

Use modern USGS Water Data APIs rather than legacy WaterServices scheduled for retirement in February 2027, according to the supplied USGS documentation. Historical forecast archives, terrain coverage, and all endpoint capabilities require verification.

### 3.3 Data management

Preserve raw responses, retrieval timestamps, query parameters, station identifiers, observation qualifiers, original units, vertical datum information, and source citations. Maintain processed datasets separately. Use US customary units for analysis and document conversions. Preserve timestamps with explicit time zones, preferably UTC internally.

## 4. Mathematical Foundation

### 4.1 Infrastructure flood clearance

$$
C(t)=z_c-h(t)
$$

| Variable | Definition | Units |
| --- | --- | --- |
| $C(t)$ | Vertical clearance relative to critical elevation | ft |
| $z_c$ | Surveyed critical infrastructure elevation | ft |
| $h(t)$ | Estimated water surface elevation at the reference location | ft |
| $t$ | Time | hr |

Positive clearance indicates water below the threshold; zero indicates the threshold is reached; negative clearance indicates exceedance. This does not establish structural failure, damage, or road passability.

If the API provides a validated threshold expressed directly in associated gage-height units, use that threshold with the corresponding gage observations. Otherwise, establish a defensible datum conversion and spatial relationship before comparing elevations. Raw gage height is not necessarily absolute water surface elevation.

### 4.2 Threshold exceedance magnitude

$$
D(t)=\max(0,h(t)-z_c)
$$

Here $D(t)$ is the exceedance magnitude in ft, not necessarily local inundation depth.

### 4.3 Numerical differentiation

$$
r(t)=\frac{dh}{dt}
$$

A backward difference suitable for a real-time baseline is:

$$
r_n\approx\frac{h_n-h_{n-1}}{t_n-t_{n-1}}
$$

The rate $r_n$ is in ft/hr. Compare finite difference methods and investigate measurement noise, irregular sampling, and smoothing. Do not use future observations to calculate operational forecast features.

### 4.4 Time to threshold

For positive clearance and a constant positive rate of rise:

$$
\tau_c=\frac{C(t)}{r(t)}
$$

The estimated time $\tau_c$ is in hours. If clearance is nonpositive, the threshold is already reached or exceeded. If the rate is nonpositive, this baseline does not predict a future crossing. The constant-rate assumption limits forecast validity.

### 4.5 Exceedance duration and frequency

Define an indicator $I(t)=1$ when $h(t)\geq z_c$ and zero otherwise. Approximate duration by integrating the indicator over valid observation intervals. Estimate empirical exceedance frequency as observed exceedance duration divided by valid monitored duration. Treat missing intervals as unknown rather than non-flooding; document interpolation and event separation rules. Empirical time exceedance is not equivalent to annual flood probability.

### 4.6 Worked verification example

For hypothetical compatible elevations of 20 ft (threshold) and 15 ft (water), with a rise rate of 0.5 ft/hr, clearance is 5 ft and the constant-rate time to threshold is 10 hr. These values are synthetic verification inputs, not observed USGS data or safety guidance.

## 5. Research Investigations

| ID | Investigation | Primary methods | Difficulty |
| --- | --- | --- | --- |
| FI-001 | Flood impact location characterization | API acquisition, descriptive statistics | Beginner |
| FI-002 | Geospatial infrastructure mapping | GIS, GeoPandas | Beginner |
| FI-003 | Historical streamgage characterization | Time series analysis | Beginner |
| FI-004 | Infrastructure elevation exceedance analysis | Numerical calculations | Beginner |
| FI-005 | Flood event identification | Threshold detection | Intermediate |
| FI-006 | Water level rate-of-rise analysis | Numerical differentiation | Intermediate |
| FI-007 | Flood duration and recurrence analysis | Statistical distributions | Intermediate |
| FI-008 | Rainfall and flood response relationships | Regression, lag analysis | Intermediate |
| FI-009 | Infrastructure flood threshold forecasting | Time series forecasting | Intermediate |
| FI-010 | Machine learning flood impact prediction | Classification, regression | Intermediate |
| FI-011 | Extreme flood event characterization | Extreme value statistics | Advanced |
| FI-012 | Infrastructure exposure probability | Probabilistic modeling | Advanced |
| FI-013 | Flood forecast uncertainty | Monte Carlo simulation | Advanced |
| FI-014 | Regional infrastructure vulnerability analysis | Spatial statistics | Advanced |
| FI-015 | Hybrid hydraulic and ML flood modeling | Numerical simulation, machine learning | Advanced |

## 6. Research Development Phases

| Phase | Focus | Investigations | Deliverable |
| --- | --- | --- | --- |
| 0 | Data feasibility | Preliminary investigation | Verified pilot dataset and feasibility report |
| I | Infrastructure characterization | FI-001–004 | Inventory, maps, historical hydrographs and threshold analysis |
| II | Applied hydrological analysis | FI-005–008 | Event catalog, rate-of-rise and rainfall response studies |
| III | Predictive modeling | FI-009–010 | Baseline and ML forecast comparison |
| IV | Advanced computational research | FI-011–015 | Extreme events, exposure probability, uncertainty and hybrid modeling studies |

Each investigation is independently scoped. Advanced phases are conditional on data availability and scientific feasibility.

## 7. Predictive Modeling Methodology

Begin with persistence, seasonal-naive where appropriate, and constant-rate extrapolation baselines. Compare linear regression, autoregressive models, random forests, and gradient boosting as warranted by data quality. Candidate targets include future water elevation, threshold exceedance within a specified horizon, and time to crossing. Select forecast horizons after reviewing sampling frequency and event behavior.

Potential features include lagged water levels, rate of rise, antecedent precipitation, seasonality, and available upstream observations. Use only information available at forecast issuance. Observed future rainfall is not a valid forecast input; archived forecasts may be used if available.

Use chronological training, validation, and testing periods, rolling-origin evaluation, and event-level separation to reduce leakage. For geographic transferability, hold out entire streamgages or regions; multiple reference points sharing a gage are not independent observations.

## 8. Verification and Validation

- Verify numerical calculations using synthetic examples and analytical solutions where available.
- Test irregular timestamps, missing data, zero rates of rise, threshold equality, and datum incompatibility.
- Compare reconstructed exceedances with independently documented events where available.
- Evaluate continuous forecasts using MAE, RMSE, and bias in ft.
- Evaluate threshold forecasts using precision, recall, false alarm rate, missed events, and lead time; use precision-recall curves for rare events.
- Evaluate probabilistic forecasts using calibration, Brier score, and prediction interval coverage as appropriate.
- Compare models against simple baselines on the same held-out periods.
- Document sensitivity to threshold uncertainty, measurement noise, event definitions, and model parameters.

Extreme value analysis requires adequate record length, defensible event independence assumptions, and uncertainty estimates. Avoid interpreting reconstructed threshold events as independently verified damage records.

## 9. Computational Environment

Python 3.12, uv, and Spyder will form the initial scientific computing environment.

| Library | Application |
| --- | --- |
| requests | API acquisition |
| pandas | Time series and data preparation |
| NumPy | Numerical calculations |
| SciPy | Statistics, numerical methods and optimization |
| Matplotlib | Scientific visualization |
| GeoPandas | Geospatial analysis |
| Shapely | Spatial geometry |
| Folium | Optional interactive research maps |
| statsmodels | Statistical forecasting |
| scikit-learn | Machine learning |
| SymPy | Mathematical verification |
| pytest | Computational verification |

Install dependencies progressively as investigations require them. Initial work should remain focused on scientific scripts rather than production API or frontend development.

## 10. Research Deliverables

- Data feasibility report and data dictionary.
- Reproducible data acquisition and processing scripts.
- Reference point inventory and geospatial maps.
- Historical hydrographs and threshold exceedance event catalog.
- Mathematical model documentation and verification results.
- Forecast comparisons and uncertainty assessments.
- Scientific figures, research logs, and independent technical articles.

## 11. Potential Scientific Articles

| ID | Proposed article |
| --- | --- |
| 01 | Geospatial Characterization of Infrastructure Flood Impact Locations |
| 02 | Historical Analysis of Infrastructure Flood Elevation Exceedances |
| 03 | Numerical Analysis of Stream Water Level Rates of Rise |
| 04 | Statistical Characterization of Infrastructure Flood Duration and Frequency |
| 05 | Predictive Modeling of Infrastructure Flood Threshold Exceedance |
| 06 | Machine Learning Applications in Infrastructure Flood Impact Forecasting |
| 07 | Probabilistic Assessment of Infrastructure Flood Exposure |
| 08 | Uncertainty Quantification in Hydrological Infrastructure Risk Models |
| 09 | Regional Analysis of Infrastructure Vulnerability to Flooding |
| 10 | Hybrid Physics-Based and Machine Learning Flood Impact Models |

## 12. Practical Engineering Applications

Potential applications include municipal infrastructure planning, roadway and bridge exposure assessment, stormwater management, transportation resilience, capital improvement planning, infrastructure asset management, and flood mitigation research. Operational decisions require independent validation and appropriate engineering review.

## 13. Research Limitations

- Actual API responses, geographic coverage, observation availability, and response schemas have not yet been examined.
- The supplied API documentation establishes current flood status endpoints, not a historical flood impact archive.
- Historical reconstruction requires compatible gage observations and validated threshold relationships, including historical applicability of surveyed elevations and gage datums.
- Gage observations may not represent local water levels at infrastructure locations because of hydraulic gradients, backwater, or other conditions.
- Provisional USGS observations may be revised; retain quality qualifiers and distinguish approved from provisional data.
- Monitoring locations are not necessarily representative of all regional infrastructure.
- Exposure is not equivalent to vulnerability, damage, or risk. Full risk assessment requires consequence and asset susceptibility information.
- Detailed hydraulic modeling requires additional channel geometry, terrain, roughness, boundary conditions, and calibration observations.
- Verify source-specific data usage and redistribution terms before publication.

This project is for scientific research and education, not operational flood warnings, emergency decisions, or public safety guidance.

## 14. Phase 0 — Initial Data Feasibility Checklist

- [ ] Locate the official API host and OpenAPI schema.
- [ ] Test the `/states` endpoint and identify Florida's state identifier.
- [ ] Retrieve Florida reference point counts and records.
- [ ] Examine reference point schema, units, status, and survey metadata.
- [ ] Identify associated streamgages and select one pilot location.
- [ ] Determine whether the reference point provides a gage-relative threshold or absolute elevation.
- [ ] Verify vertical datum compatibility and threshold applicability to historical observations.
- [ ] Retrieve historical continuous water level observations from the modern USGS Water Data API.
- [ ] Examine sampling frequency, gaps, quality flags, and record length.
- [ ] Determine whether threshold exceedances can be defensibly reconstructed.
- [ ] Produce an initial water level versus threshold plot, if compatible data exist.
- [ ] Document data provenance, limitations, and a go/no-go decision for Phase I.

**Phase 0 acceptance criterion:** At least one reference point has a defensible threshold-to-gage relationship and sufficient historical observations for a pilot exceedance investigation. If this cannot be established, revise the scope to inventory and geospatial characterization or select another location before proceeding.

## 15. Sources and Acknowledgements

- U.S. Geological Survey, Real-Time Flood Impact API, version 1.12.0, supplied OpenAPI documentation excerpt. Confirm canonical URL and access date during Phase 0.
- [USGS Water Data for the Nation](https://waterdata.usgs.gov/).
- [USGS Water Data APIs](https://api.waterdata.usgs.gov/).
- [NOAA National Centers for Environmental Information](https://www.ncei.noaa.gov/).
- [National Water Prediction Service](https://water.noaa.gov/).

Record dataset-specific citations and retrieval dates as data are acquired. Supporting sources listed above are proposed resources, not datasets already acquired or verified for this project.

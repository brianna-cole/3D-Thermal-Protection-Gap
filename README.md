# 3D Thermal Protection Gap: A Shade-Equity Audit (3D-Thermal-Protection-Gap)

A spatial equity analysis of urban shade coverage in Amsterdam using 3D BAG data and UMEP modeling to identify thermal protection gaps.

## Case Study: Amsterdam, Netherlands
> **Work in Progress:** This repository represents an initial design and scoping phase of the project. MVP implementation is ongoing.

---

## Executive Summary

Extreme urban heat events disproportionately impact vulnerable populations in dense city environments. While the built environment provides thermal protection for some areas, other neighborhoods are left exposed, contributing to health inequities such as heat stress and exacerbated respiratory illnesses.  

This project develops a reproducible spatial workflow to assess the distribution of shade in public spaces across Amsterdam and identify areas with insufficient thermal protection (“shade gaps”). The analysis supports equitable urban planning, climate adaptation, and decision-making for engineered shade interventions.

---

## Policy & Strategic Relevance

This work aligns with international and Dutch policy priorities:

- **SDG 11.7** — Universal access to safe, inclusive, and accessible green and public spaces  
- **SDG 3.d** — Reducing health risks from environmental exposures  
- **EU Urban Adaptation Strategy** — Enhancing urban resilience to extreme heat  
- **Dutch National Climate Adaptation Strategy** — Targeted interventions for heat-vulnerable populations  

---

## Case Study: Why Amsterdam?

Amsterdam provides a relevant test environment due to:

- Dense urban fabric with high impervious surface cover  
- Mixed-income neighborhoods with varying access to green infrastructure  
- Availability of detailed 3D building and land use data (3D BAG)  
- Public health datasets for respiratory illnesses and demographic distribution  
- Diverse public spaces, including parks, squares, and streetscapes  

### Local Climate Risks

- Extreme summer heat waves (urban heat island effect)  
- Limited shade coverage in highly built-up areas  
- Vulnerable populations (elderly, children, low-income residents) exposed to thermal stress  

---

## Project Objectives

- Quantify shade availability across public spaces in Amsterdam  
- Identify thermal protection gaps in vulnerable neighborhoods  
- Assess inequities using socio-demographic and health indicators  
- Produce decision-ready maps, metrics, and a 3D “Shadow Audit” report for urban planners  

---

## Methodological Overview

This project applies geospatial and 3D urban analysis to evaluate thermal protection in the built environment.

**Analytical Components:**

1. 3D urban model import (3D BAG)  
2. Shadow and solar exposure analysis (UMEP plugin in QGIS)  
3. Public space coverage calculations  
4. Socio-demographic and health overlay (SDOH)  
5. Equity-focused “shade gap” identification  

---

## Technical Architecture

### Core Tools & Packages

| Tool / Package | Purpose |
|----------------|--------|
| **QGIS** | GIS platform for spatial analysis |
| **UMEP plugin** | Urban Microclimate modeling, shadow pattern analysis |
| **3D BAG (Kadaster)** | High-resolution building footprints and heights |
| **R / sf / tidyverse** | Data cleaning, spatial joins, metric calculations |
| **ggplot2 / tmap** | Visualization of 2D maps and metrics |
| **leaflet / plotly** | Optional interactive visualizations |
| **Excel / Quarto** | Reporting and policy briefs |

### Optional Extensions

- **Shiny dashboard** — real-time shade assessment  
- **Machine learning** — predictive modeling for heat vulnerability  
- **Monte Carlo simulations** — probabilistic sun/shade scenarios  

---

## Project Structure

```
Shade-Equity-Audit-Amsterdam/
├── R/
│ ├── utils.R # CRS handling & helper functions
│ ├── shadow_analysis.R # Shadow pattern & sun exposure calculations
│ ├── exposure_metrics.R # Percentage of shaded public space per neighborhood
│ ├── equity_overlay.R # SDOH overlay & correlation analysis
│ └── plotting.R # Map and report visualizations
├── data/
│ ├── raw/ # Source datasets (read-only)
│ │ ├── 3D_BAG/ # 3D building footprints
│ │ ├── public_spaces/ # Parks, squares, streets
│ │ └── socio_demo/ # Income, health, demographic data
│ └── processed/ # Cleaned datasets (.rds or shapefiles)
├── output/
│ ├── maps/ # High-resolution 2D map exports
│ ├── 3D_visuals/ # Shadow audits and 3D renders
│ └── report.qmd # Quarto policy brief
├── renv.lock # Dependency lockfile
└── README.md # Project documentation
```





---

## Data Sources

### Urban & Geographic

- **3D BAG (Kadaster NL)** — building heights, roof geometries  
- **Public space polygons** — streets, squares, parks (CBS or Amsterdam Open Data)  

### Climate & Microclimate

- **Solar position** — standard ephemeris for July 15th, 1:00 PM  
- **Shadow patterns** — UMEP solar radiation and shade calculations  

### Socio-Demographic & Health

- **CBS Netherlands** — income, population, age distribution  
- **Municipal health service** — chronic respiratory illness rates  
- **Eurostat** — cross-validation of income & deprivation indices  

---

## Modeling Workflow

1. **3D Urban Model Import**  
   - Import building footprints and heights into QGIS  
   - Preprocess to remove small structures (<1m height)  

2. **Shadow Pattern Analysis**  
   - UMEP plugin: calculate shadows for July 15th at 1:00 PM  
   - Rasterize shaded vs. unshaded areas  

3. **Exposure Metrics**  
   - Calculate percentage of shaded public space per neighborhood  
   - Identify areas with <30% shade coverage  

4. **SDOH & Vulnerability Overlay**  
   - Correlate shade availability with income and chronic illness prevalence  
   - Produce equity-adjusted shade gap metrics  

5. **Reporting & Visualization**  
   - Generate 2D heatmaps of shade coverage  
   - Render 3D “Shadow Audit” maps for key streets and squares  
   - Compile Quarto report summarizing methodology and findings  

---

## Key Indicators

**Shade Metrics**

- % shaded public space per neighborhood  
- Total unshaded area per square km  

**Equity Metrics**

- Shade coverage vs. income decile  
- Shade coverage vs. respiratory illness prevalence  
- Identification of highest-risk blocks  

**Portfolio Deliverables**

- 3D Shadow Audit map  
- 2D equity heatmaps  
- Quarto policy brief  

---

## Reproducibility & Engineering Practices

- Modular function design in R  
- Data preprocessing documented in scripts  
- Versioning via `renv`  
- Quarto-based reproducible reporting  
- Optionally integrate CI via GitHub Actions  

---

## MVP Scope (Minimum Viable Product)

To ensure timely completion:

**Geographic Scope:** Amsterdam municipal boundary only  
**Hazard Scenario:** Single “hottest day” (July 15th, 1:00 PM)  
**Network:** Public spaces only (streets, parks, squares)  
**Analysis:** Shade coverage percentage per neighborhood  
**Outputs:**  
- 1 baseline 2D shade map  
- 1 3D Shadow Audit render  
- Quarto summary report  
**Success Criteria:**  
- Fully reproducible workflow runs end-to-end  
- Clear demonstration of inequitable shade distribution  
- Maps and outputs suitable for portfolio & LinkedIn  

---

## Known Limitations

- 3D BAG resolution may omit minor structures  
- Sun position assumptions (single timepoint)  
- Limited socio-demographic granularity at neighborhood level  
- Static shade calculation (no dynamic sun movement)  

---

## Future Enhancements

**Advanced Modeling**  
- Monte Carlo solar simulations (different times/days)  
- Multi-scenario heat exposure (e.g., climate change projections)  
- Inclusion of tree canopy growth and seasonal variation  

**Netherlands-Specific Extensions**  
- Integration with municipal urban greening plans  
- Bus shelter, awning, and engineered shade suitability modeling  
- Correlation with urban heat island intensity data  

---

## Project Status

**Stage:** Design & scoping  
**Next Steps:**  
- Acquire full 3D BAG and public space datasets  
- Conduct initial shadow analysis for Amsterdam neighborhoods  
- Generate first 3D Shadow Audit render  
- Prepare Quarto policy brief  

---

## Portfolio Purpose

This repository demonstrates the ability to:  

- Analyze the built environment for climate-related equity gaps  
- Build reproducible workflows for urban microclimate analysis  
- Integrate spatial, 3D, and socio-demographic data  
- Produce decision-support maps and reports for urban planning  

---

## License

To be determined.

---

## Author

Brianna Cole  
Spatial Analytics | Climate Resilience | Urban Equity  

---

## Suggested Citation (Future)

Cole, B. (2026). 3D Thermal Protection Gap: A Shade-Equity Audit, Amsterdam. GitHub repository.

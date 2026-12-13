
# Healthcare Systems Analysis

## Project Overview

This project investigates healthcare accessibility, resource availability, hospital utilization, and geographic disparities across the United States. By integrating five publicly available healthcare datasets, the analysis explores relationships between healthcare infrastructure, socioeconomic conditions, provider availability, and healthcare system demand.

Two interactive Tableau dashboards were developed to identify underserved communities, investigate healthcare capacity constraints, and communicate findings that could support healthcare planning and resource allocation.

## Project Objectives

- Identify geographic disparities in healthcare accessibility and resource availability.
- Investigate relationships between physician supply and hospital utilization.
- Evaluate differences in healthcare access across rural and urban communities.
- Examine relationships between socioeconomic conditions and healthcare system demand.
- Identify localized patterns that may be obscured by aggregated state-level statistics.
- Communicate complex healthcare data through interactive visualizations.

## Technologies Used

| Technology | Application |
|---|---|
| Tableau | Interactive dashboards and data visualization |
| Public Healthcare Datasets | Healthcare resource and utilization analysis |
| Geographic Data | State- and county-level analysis |
| Exploratory Data Analysis | Identifying patterns and relationships |
| Business Intelligence | Communicating findings and supporting decision-making |
| Statistical Analysis | Correlation and trend analysis |

## Data Sources

The project integrates five publicly available datasets covering multiple dimensions of the United States healthcare system.

The datasets contain information related to:

- Population and demographics
- Poverty and socioeconomic conditions
- Rural and urban classifications
- Health Professional Shortage Areas (HPSAs)
- Physician availability and staffing
- Hospital bed occupancy
- Intensive care unit (ICU) bed availability
- Emergency department strain

Additional information regarding the datasets and analytical methodology is available in the included project report.

## Methodology

### 1. Data Preparation and Integration

Multiple publicly available datasets were combined to support healthcare analysis across geographic and socioeconomic dimensions.

Data preparation focused on establishing relationships between healthcare resource availability, population characteristics, provider shortages, and hospital utilization.

### 2. Exploratory Data Analysis

Healthcare indicators were examined to identify patterns, geographic disparities, and relationships between variables.

The analysis considered whether population size, physician availability, poverty rates, and geographic classifications could help explain differences in healthcare accessibility and utilization.

### 3. Dashboard Development

Two interactive Tableau dashboards were developed to communicate analytical findings and support geographic exploration.

The original dashboards incorporated:

- Interactive filtering
- State-to-county drill-downs
- Geographic visualizations
- Customized tooltips
- Scatter plots and trend lines
- Comparative bar charts
- Cross-filtering between visualizations

### 4. Interpretation and Recommendations

Analytical findings were evaluated to identify potential healthcare accessibility concerns and resource allocation considerations.

Particular attention was given to differences between aggregated statewide statistics and localized healthcare conditions.

## Tableau Dashboards

### Dashboard 1: Healthcare Deserts

![Healthcare Deserts Dashboard](screenshots/healthcare_deserts.png)

The Healthcare Deserts Dashboard investigates geographic disparities in healthcare accessibility, resource availability, and population vulnerability.

#### Key Visualizations

| Visualization | Analytical Purpose |
|---|---|
| Regional Vulnerability: Underserved Population Drill-Down | Identifies states and counties with substantial underserved populations |
| Correlation Between State Poverty Levels and ICU Bed Availability | Examines relationships between socioeconomic conditions and ICU capacity |
| Correlation Between State Population and Hospital Bed Occupancy | Evaluates relationships between population size and hospital utilization |
| Geographic Distribution of Emergency Department Strain | Visualizes geographic differences in emergency department strain |

#### Interactive Drill-Down: Florida

![Florida County-Level Drill-Down](screenshots/healthcare_deserts_florida_drilldown.png)

The original dashboard supports state-to-county drill-downs, interactive filtering, and detailed tooltips to investigate localized healthcare accessibility challenges.

The screenshot above demonstrates how selecting Florida filters the corresponding visualizations and allows users to investigate underserved populations at the county level.

This functionality helps identify localized healthcare resource shortages that may be obscured by statewide statistics.

### Dashboard 2: Provider Shortages and ICU Use

![Provider Shortages and ICU Use Dashboard](screenshots/provider_shortages_icu_use.png)

The Provider Shortages and ICU Use Dashboard examines relationships between healthcare provider availability, healthcare accessibility, and hospital utilization.

#### Key Visualizations

| Visualization | Analytical Purpose |
|---|---|
| Physician Density Analysis: Local Workforce Gaps Drill-Down | Compares physician availability with healthcare professional shortage severity |
| Impact of Physician Staffing on Hospital System Stress | Examines relationships between physician density and hospital bed occupancy |
| Comparing System Stress and Access Gaps in Rural vs. Urban Regions | Evaluates healthcare access and utilization across geographic classifications |
| Mapping Localized Healthcare Access Disparities | Identifies county-level geographic differences in healthcare accessibility |

#### Localized Healthcare Access: Pinellas County, Florida

![Pinellas County Healthcare Access](screenshots/healthcare_access_disparities_pinellas_county.png)

Interactive geographic visualizations allow users to examine county-level healthcare accessibility metrics and investigate localized disparities.

The screenshot above demonstrates the map's geographic exploration and customized tooltip functionality, displaying a healthcare score of 92.8 for Pinellas County, Florida.

This level of geographic granularity provides additional context that may be overlooked when examining aggregated statewide healthcare indicators.

## Key Findings

- State-level healthcare statistics can obscure substantial county-level disparities.
- Healthcare accessibility challenges are not exclusively limited to rural communities.
- State population size alone does not fully explain differences in hospital bed occupancy.
- Physician density does not exhibit a substantial linear relationship with hospital bed occupancy in the displayed analysis.
- Healthcare resource allocation requires consideration of multiple geographic, demographic, and socioeconomic factors.
- Interactive geographic visualizations provide valuable context that aggregated statistics may overlook.
- County-level analysis can help identify localized healthcare accessibility concerns and potential areas for further investigation.

## Practical Applications

The analytical approach demonstrated in this project could support:

- Healthcare resource allocation
- Healthcare accessibility assessments
- Hospital capacity planning
- Healthcare workforce planning
- Public health research
- Healthcare policy analysis
- Geographic disparity identification
- Healthcare business intelligence
- Evidence-based decision-making

## Limitations

This project is exploratory and observational. Relationships identified through the dashboards should not be interpreted as evidence of causation.

Differences in reporting practices, geographic aggregation, data collection periods, and dataset completeness may influence the interpretation of results.

The analysis reflects the conditions represented in the original datasets and should not necessarily be interpreted as an assessment of current healthcare conditions.

## Data Availability

This project was developed using five publicly available healthcare datasets. The original and processed datasets are no longer accessible to the author and are therefore not included in this repository.

The available project deliverables are provided to demonstrate the analytical methodology, visualization techniques, dashboard functionality, and findings.

The dashboard screenshots document the original interactive functionality but are static images. Full reproduction of the analysis or restoration of dashboard interactivity would require obtaining and preparing the original source datasets independently.

## Repository Structure

    Healthcare-Systems-Analysis/
    |
    |-- screenshots/
    |   |-- healthcare_deserts.png
    |   |-- healthcare_deserts_florida_drilldown.png
    |   |-- provider_shortages_icu_use.png
    |   |-- healthcare_access_disparities_pinellas_county.png
    |
    |-- README.md
    |-- Project report

## Viewing the Project

No additional software or installation is required to review the available project deliverables.

The dashboard screenshots are embedded directly in this README for convenient viewing. The included project report provides additional information regarding the original analysis, methodology, visualizations, findings, and conclusions.

The complete repository can also be downloaded or cloned using:

    git clone https://github.com/williamfmurphyiii/Healthcare-Systems-Analysis.git

## Skills Demonstrated

### Data Analytics

- Exploratory Data Analysis
- Statistical Analysis
- Correlation Analysis
- Data Integration
- Geographic Analysis
- Socioeconomic Analysis
- Healthcare Analytics

### Business Intelligence

- Tableau
- Data Visualization
- Dashboard Development
- Interactive Filtering
- Geographic Mapping
- Hierarchical Drill-Downs
- Customized Tooltips
- Performance Analysis

### Professional Skills

- Analytical Reasoning
- Problem-Solving
- Data Storytelling
- Technical Documentation
- Technical Communication
- Team Collaboration
- Evidence-Based Decision-Making

## Academic Context

This project was completed as a collaborative academic project during the Artificial Intelligence and Business Analytics undergraduate program at the University of South Florida.

The project demonstrates the application of data visualization, business intelligence, and analytical reasoning to complex healthcare system challenges using publicly available information.

## Author

**William Murphy**

B.S. Artificial Intelligence and Business Analytics  
University of South Florida

- [LinkedIn](https://www.linkedin.com/in/william-murphy-7a521132a/)
- [GitHub](https://github.com/williamfmurphyiii)

---

*This project was developed for educational and analytical purposes and is not intended to provide clinical or medical recommendations.*

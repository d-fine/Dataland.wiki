# Overview

This page describes the mapping to the **EU Taxonomy Financials (2026/73)** framework on Dataland for companies that report EU Taxonomy data using the old templates.

If a company explicitly discloses KPIs that are part of the **EU Taxonomy Financials (2026/73)** framework, the disclosed values are reported on Dataland. In this case, the explicitly disclosed values take precedence over any shared or calculated values derived from the **EU Taxonomy Financials (2020/852)** framework.

The data points in the **EU Taxonomy Financials (2026/73)** framework are grouped into five categories based on how they relate to the **EU Taxonomy Financials (2020/852)** framework.

General information on the mapping between EU Taxonomy frameworks on Dataland is available here: [Mapping between EU‐Taxonomy Frameworks on Dataland
](https://github.com/d-fine/Dataland/wiki/Mapping-between-EU%E2%80%90Taxonomy-Frameworks-on-Dataland)

## 1. Shared Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points

These data points do not exist directly in the **EU Taxonomy Financials (2020/852)** framework but can be calculated from data points available in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of Data Points in EU Taxonomy Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282026-73%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-202673).

## 3. Updated Data Points

These data points already existed in the **EU Taxonomy Financials (2020/852)** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Financials (2020/852)** framework is provided in the [List of Data Points in EU Taxonomy Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282026-73%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-202673).

## 4. New Data Points Related to Nuclear and Gas Activities (N&G)

These data points do not exist in the **EU Taxonomy Financials (2020/852)** framework or in the **EU Taxonomy Nuclear and Gas** framework as standalone fields. However, they are related to data points in the **EU Taxonomy Nuclear and Gas** framework.

## 5. New Data Points

These data points were newly introduced in the **EU Taxonomy Financials (2026/73)** framework and do not exist in the **EU Taxonomy Financials (2020/852)** framework.

# List of Data Points in EU Taxonomy Financials (2026/73)

## General

### General

* Fiscal Year Deviation:	shared data point
* Fiscal Year End:	shared data point
* Are all Group Entities covered?:	shared data point
* Number of Employees:	shared data point
* Is EU Taxonomy data reported on a mandatory basis?:	updated data point
```math
\begin{aligned}
\text{Is NFRD mandatory?}
\end{aligned}
```
* Assurance:	shared data point
* Reports in accordance with Article 7(9) of Regulation (EU) 2026/73:	new data point

## Credit Institution

### Turnover-based Assets for Calculation of Green Asset Ratio

* Turnover-based Total (gross) Carrying Amount:	shared data point
* Turnover-based Total Amount of Non-Assessed Exposures:	new data point
* Turnover-based Total Amount Of Non-Assessed Exposures - Of which Financing Non-Material Activities of Counterparties:	new data point
* Turnover-based Total Amount Of Non-Assessed Exposures - Of which Exposures Financing Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* Turnover-based Total Amount Of Non-Assessed Exposures - Of which Not Assessed Considered Non-Material by the Credit Institution:	new data point

### CapEx-based Assets for Calculation of Green Asset Ratio *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: 03.07.2026)*

* CapEx-based Total (gross) Carrying Amount:	new data point
* CapEx-based Total Amount of Non-Assessed Exposures:	new data point
* CapEx-based Total Amount Of Non-Assessed Exposures - Of which Financing Non-Material Activities of Counterparties:	new data point
* CapEx-based Total Amount Of Non-Assessed Exposures - Of which Exposures Financing Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* CapEx-based Total Amount Of Non-Assessed Exposures - Of which Not Assessed Considered Non-Material by the Credit Institution:	new data point

### Turnover-based Green Asset Ratio Sector Information

* Turnover-based Total Amount of Assets Exposed towards Nuclear Activities:	new data point (N&G)
* Turnover-based Total Amount of Assets Exposed towards Nuclear Activities (Taxonomy-eligible):	new data point (N&G)
* Turnover-based Total Amount of Assets Exposed towards Nuclear Activities (Taxonomy-aligned):	new data point (N&G)
* Turnover-based Total Amount of Assets Exposed towards Fossil Gas Activities:	new data point (N&G)
* Turnover-based Total Amount of Assets Exposed towards Fossil Gas Activities (Taxonomy-eligible):	new data point (N&G)
* Turnover-based Total Amount of Assets Exposed towards Fossil Gas Activities (Taxonomy-aligned):	new data point (N&G)

### CapEx-based Green Asset Ratio Sector Information

* CapEx-based Total Amount of Assets Exposed towards Nuclear Activities:	new data point (N&G)
* CapEx-based Total Amount of Assets Exposed towards Nuclear Activities (Taxonomy-eligible):	new data point (N&G)
* CapEx-based Total Amount of Assets Exposed towards Nuclear Activities (Taxonomy-aligned):	new data point (N&G)
* CapEx-based Total Amount of Assets Exposed towards Fossil Gas Activities:	new data point (N&G)
* CapEx-based Total Amount of Assets Exposed towards Fossil Gas Activities (Taxonomy-eligible):	new data point (N&G)
* CapEx-based Total Amount of Assets Exposed towards Fossil Gas Activities (Taxonomy-aligned):	new data point (N&G)

### Turnover-based Green Asset Ratio (stock)

* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	shared data point
* Turnover-based Non-Assessed Exposures:	new data point

### CapEx-based Green Asset Ratio (stock)

* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	shared data point
* CapEx-based Non-Assessed Exposures:	new data point

## Asset Management

### Asset under Management

* Total Asset under Management - monetary amount:	new data point
* Assets covered by the KPI - in Percent:	new data point
* Assets covered by the KPI - monetary amount:	calculated data point
```math
\begin{aligned}
\dfrac{\text{Weighted Average Value of all Investments - Turnover-based monetary amount}}{\text{Weighted Average Value of all Investments - Turnover-based in Percent}}
\end{aligned}
```

### Breakdown of the Numerator of the KPI - Turnover-based

* Share of Turnover-based KPI in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI in Percent - Aligned:	updated data point
```math
\begin{aligned}
\text{Weighted Average Value of all Investments - Turnover-based in Percent}
\end{aligned}
```
* Share of Turnover-based KPI in Percent - Of which Transitional:	updated data point
```math
\begin{aligned}
\text{Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional}
\end{aligned}
```
* Share of Turnover-based KPI in Percent - Of which Enabling:	calculated data point
```math
\begin{aligned}
& \text{Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling}
\end{aligned}
```
* Share of Turnover-based KPI Exposed towards Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Fossil Gas Activities in Percent - Aligned:	new data point (N&G)

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based

* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point

### Breakdown of the Numerator of the KPI for Non‑Assessed Exposures - Turnover-based

* Turnover-based Non-Assessed Exposures:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* Turnover-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures to Counterparties Reporting no Taxonomy-eligible Activities:	new data point

### Breakdown of the Numerator of the KPI - CapEx-based

* Share of CapEx-based KPI in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI in Percent - Aligned:	updated data point
```math
\begin{aligned}
\text{Weighted Average Value of all Investments - CapEx-based in Percent}
\end{aligned}
```
* Share of CapEx-based KPI in Percent - Of which Transitional:	updated data point
```math
\begin{aligned}
\text{Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional}
\end{aligned}
```
* Share of CapEx-based KPI in Percent - Of which Enabling:	calculated data point
```math
\begin{aligned}
& \text{CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling}
\end{aligned}
```
* Share of CapEx-based KPI Exposed towards Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Fossil Gas Activities in Percent - Aligned:	new data point (N&G)

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based

* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point

### Breakdown of the Numerator of the KPI for Non‑Assessed Exposures - CapEx-based

* CapEx-based Non-Assessed Exposures:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* CapEx-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures to Counterparties Reporting no Taxonomy-eligible Activities:	new data point

## Insurance/Reinsurance

### Underwriting KPI

* Total of Absolute Premiums of Taxonomy-aligned Activities:	shared data point
* Proportion of Absolute Premiums of Taxonomy-aligned Activities:	shared data point
* Proportion of Absolute Premiums of Taxonomy-aligned Nuclear Activities:	new data point (N&G)
* Proportion of Absolute Premiums of Taxonomy-aligned Fossil Gas Activities:	new data point (N&G)
* Total of Absolute Premiums of Taxonomy-eligible Activities:	calculated data point
```math
\begin{aligned}
& \text{Total of Absolute Premiums of Taxonomy-aligned Activities} \\
+ & \text{Total of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities}
\end{aligned}
```
* Proportion of Absolute Premiums of Taxonomy-eligible Activities:	calculated data point
```math
\begin{aligned}
& \text{Proportion of Absolute Premiums of Taxonomy-aligned Activities} \\
+ & \text{Proportion of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities}
\end{aligned}
```
* Proportion of Absolute Premiums of Taxonomy-eligible Nuclear Activities:	new data point (N&G)
* Proportion of Absolute Premiums of Taxonomy-eligible Fossil Gas Activities:	new data point (N&G)
* Total Of Absolute Premiums Of Non-Assessed Activities Considered Non-Material:	new data point
* Proportion Of Absolute Premiums Of  Non-Assessed Activities Considered Non-Material:	new data point
* Total of Absolute Premiums:	calculated data point
```math
\begin{aligned}
& \text{Total of Absolute Premiums of Taxonomy-aligned Activities} \\
+ & \text{Total of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities} \\
+ & \text{Total of Absolute Premiums of Taxonomy-non-eligible Activities} \\
\end{aligned}
```

### Asset under Management

* Total Asset under Management - monetary amount:	new data point
* Assets covered by the KPI - in Percent:	new data point
* Assets covered by the KPI - monetary amount:	calculated data point
```math
\begin{aligned}
\dfrac{\text{Weighted Average Value of all Investments - Turnover-based monetary amount}}{\text{Weighted Average Value of all Investments - Turnover-based in Percent}}
\end{aligned}
```

### Breakdown of the Numerator of the KPI - Turnover-based

* Share of Turnover-based KPI in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Share of Turnover-based KPI in Percent - Aligned:	updated data point
```math
\begin{aligned}
\text{Weighted Average Value of all Investments - Turnover-based in Percent}
\end{aligned}
```
* Share of Turnover-based KPI in Percent - Of which Transitional:	updated data point
```math
\begin{aligned}
\text{Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional}
\end{aligned}
```
* Share of Turnover-based KPI in Percent - Of which Enabling:	calculated data point
```math
\begin{aligned}
& \text{Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling} \\
+ & \text{Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling}
\end{aligned}
```
* Share of Turnover-based KPI Exposed towards Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Share of Turnover-based KPI Exposed towards Fossil Gas Activities in Percent - Aligned:	new data point (N&G)

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based

* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point

### Breakdown of the Numerator of the KPI for Non‑Assessed Exposures - Turnover-based

* Turnover-based Non-Assessed Exposures:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures Financing Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* Turnover-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point

### Breakdown of the Numerator of the KPI - CapEx-based

* Share of CapEx-based KPI in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Share of CapEx-based KPI in Percent - Aligned:	updated data point
```math
\begin{aligned}
\text{Weighted Average Value of all Investments - CapEx-based in Percent}
\end{aligned}
```
* Share of CapEx-based KPI in Percent - Of which Transitional:	updated data point
```math
\begin{aligned}
\text{Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional}
\end{aligned}
```
* Share of CapEx-based KPI in Percent - Of which Enabling:	calculated data point
```math
\begin{aligned}
& \text{CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling} \\
+ & \text{CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling}
\end{aligned}
```
* Share of CapEx-based KPI Exposed towards Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Share of CapEx-based KPI Exposed towards Fossil Gas Activities in Percent - Aligned:	new data point (N&G)

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based

* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point

### Breakdown of the Numerator of the KPI for Non‑Assessed Exposures - CapEx-based

* CapEx-based Non-Assessed Exposures:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures to Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* CapEx-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point

## Investment firms

### Dealing on own Account Services - Turnover-based

* Turnover-based Total Assets invested under Investment Firm's Activities dealing on own Account:	shared data point
* Turnover-based Total Assets invested under Investment Firm's Activities dealing on own Account of which covered by the Turnover:	new data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point
* Turnover-based Non-Assessed Exposures:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* Turnover-based Non-Assessed Exposures - Of which Exposures Financing Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* Turnover-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point
* Turnover-based Proportion of Assets Exposed towards Nuclear Activities - Eligible:	new data point (N&G)
* Turnover-based Proportion of Assets Exposed towards Nuclear Activities - Aligned:	new data point (N&G)
* Turnover-based Proportion of Assets Exposed towards Fossil Gas Activities - Eligible:	new data point (N&G)
* Turnover-based Proportion of Assets Exposed towards Fossil Gas Activities - Aligned:	new data point (N&G)

### Dealing on own Account Services - CapEx-based

* CapEx-based Total Assets invested under Investment Firm's Activities dealing on own Account:	shared data point
* CapEx-based Total Assets invested under Investment Firm's Activities dealing on own Account of which covered by the CapEx:	new data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point
* CapEx-based Non-Assessed Exposures:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures Financing Non-Assessed Non-Material Activities of Counterparties:	new data point
* CapEx-based Non-Assessed Exposures - Of which Exposures Financing Counterparties Reporting no Taxonomy-eligible Activities:	new data point
* CapEx-based Non-Assessed Exposures - Of which Non-Assessed Exposures Considered Non-Material by the Reporting Entity:	new data point
* CapEx-based Proportion of Assets Exposed towards Nuclear Activities - Eligible:	new data point (N&G)
* CapEx-based Proportion of Assets Exposed towards Nuclear Activities - Aligned:	new data point (N&G)
* CapEx-based Proportion of Assets Exposed towards Fossil Gas Activities - Eligible:	new data point (N&G)
* CapEx-based Proportion of Assets Exposed towards Fossil Gas Activities - Aligned:	new data point (N&G)

### Other Services - Turnover-based

* Turnover-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	shared data point
* Turnover-based Total Revenue from Investments and Services and Activities other than Dealing on own Account of which covered by the Turnover:	new data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point
* Turnover-based Non-Assessed Exposures:	new data point
* Turnover-based Proportion of Revenue from Operation of an OTF of which Nuclear Activities - Eligible:	new data point (N&G)
* Turnover-based Proportion of Revenue from Operation of an OTF of which Nuclear Activities - Aligned:	new data point (N&G)
* Turnover-based Proportion of Revenue from Operation of an OTF of which Fossil Gas Activities - Eligible:	new data point (N&G)
* Turnover-based Proportion of Revenue from Operation of an OTF of which Fossil Gas Activities - Aligned:	new data point (N&G)
* CapEx-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	shared data point
* CapEx-based Total Revenue from Investments and Services and Activities other than Dealing on own Account of which covered by the CapEx:	new data point

### Other Services - CapEx-based

* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point
* CapEx-based Non-Assessed Exposures:	new data point
* CapEx-based Proportion of Revenue from Operation of an OTF of which Nuclear Activities - Eligible:	new data point (N&G)
* CapEx-based Proportion of Revenue from Operation of an OTF of which Nuclear Activities - Aligned:	new data point (N&G)
* CapEx-based Proportion of Revenue from Operation of an OTF of which Fossil Gas Activities - Eligible:	new data point (N&G)
* CapEx-based Proportion of Revenue from Operation of an OTF of which Fossil Gas Activities - Aligned:	new data point (N&G)
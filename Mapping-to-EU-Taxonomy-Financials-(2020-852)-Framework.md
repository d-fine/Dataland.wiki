# Overview

This page describes the mapping to the **EU Taxonomy Financials (2020/852)** framework on Dataland for companies that report EU Taxonomy data using the new templates from **Regulation (EU) 2026/73**.

If a company explicitly discloses KPIs that are part of the **EU Taxonomy Financials (2020/852)** framework, the disclosed values are reported on Dataland. In this case, the explicitly disclosed values take precedence over any shared or calculated values derived from the **EU Taxonomy Financials (2026/73)** framework.

The data points in the **EU Taxonomy Financials (2020/852)** framework are grouped into four categories based on how they relate to the **EU Taxonomy Financials (2026/73)** framework.

General information on the mapping between EU Taxonomy frameworks on Dataland is available here: [Mapping between EU‐Taxonomy Frameworks on Dataland
](https://github.com/d-fine/Dataland/wiki/Mapping-between-EU%E2%80%90Taxonomy-Frameworks-on-Dataland)

## 1. Shared Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for EU Taxonomy Financials (2020/852) - Expected implementation date: mid-August)*

These data points do not exist directly in the **EU Taxonomy Financials (2026/73)** framework but can be calculated from data points available in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of Data Points in EU Taxonomy Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-2020852).

## 3. Updated Data Points

These data points already existed in the **EU Taxonomy Financials (2020/852)** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Financials (2026/73)** framework is provided in the [List of Data Points in EU Taxonomy Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-2020852).

## 4. Legacy Data Points Exclusive to EU Taxonomy Financials (2020/852)

These data points do not exist in the **EU Taxonomy Financials (2026/73)** framework. They are only provided if the company reports EU Taxonomy data using the old templates.

# List of Data Points in EU Taxonomy Financials (2020/852)

## General ##
### General ###

* Fiscal Year Deviation:	shared data point
* Fiscal Year End:	shared data point
* Referenced Reports:	shared data point
* Are all Group Entities covered?:	shared data point
* Number of Employees:	shared data point
* Is NFRD mandatory?:	updated data point
```math
\begin{aligned}
\text{Is EU Taxonomy data reported on a mandatory basis?}
\end{aligned}
```
* Assurance:	shared data point

## Credit Institution

### Assets for Calculation of Green Asset Ratio

* Total (gross) Carrying Amount:	shared data point
* Total Amount of Assets towards Taxonomy-relevant Sectors (Taxonomy-eligible):	calculated data point
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible}
\end{aligned}
```

* Total Amount of Assets which are Environmentally Sustainable (Taxonomy-aligned):	calculated data point
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Use of Proceeds:	calculated data point
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Transitional:	calculated data point
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Enabling:	calculated data point
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling}
\end{aligned}
```

### Turnover-based Green Asset Ratio (stock)

* Substantial Contribution to Climate Change Mitigation in Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Adapting:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Eligible:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Eligible:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Eligible:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Eligible:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	shared data point

### CapEx-based Green Asset Ratio (stock)
* Substantial Contribution to Climate Change Mitigation in Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Adapting:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Eligible:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Eligible:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Eligible:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Eligible:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Use of Proceeds:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	shared data point
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	shared data point

## Asset Management
### Average Value of Taxonomy-aligned Undertakings
* Weighted Average Value of all Investments - Turnover-based in Percent:	updated data point
```math
\begin{aligned}
\text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based in Percent:	updated data point
```math
\begin{aligned}
\text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - Turnover-based monetary amount:	calculated data point
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based monetary amount:	calculated data point
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point

## Insurance/Reinsurance

### Underwriting KPI

* Total of Absolute Premiums of Taxonomy-aligned Activities:	shared data point
* Total of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Total of Absolute Premiums of Taxonomy-eligible Activities} - \text{Total of Absolute Premiums of Taxonomy-aligned Activities}
\end{aligned}
```

* Total of Absolute Premiums of Taxonomy-non-eligible Activities:	calculated data point
```math
\begin{aligned}
 \text{Total of Absolute Premiums} - \text{Total of Absolute Premiums of Taxonomy-eligible Activities} 
\end{aligned}
```

* Proportion of Absolute Premiums of Taxonomy-aligned Activities:	shared data point
* Proportion of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Proportion of Absolute Premiums of Taxonomy-eligible Activities} - \text{Proportion of Absolute Premiums of Taxonomy-aligned Activities} 
\end{aligned}
```

* Proportion of Absolute Premiums of Taxonomy-non-eligible Activities:	calculated data point
```math
\begin{aligned}
\text{100\%} - \text{Proportion of Absolute Premiums of Taxonomy-eligible Activities} 
\end{aligned}
```

### Average Value of Taxonomy-aligned Undertakings
* Weighted Average Value of all Investments - Turnover-based in Percent:	updated data point
```math
\begin{aligned}
\text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based in Percent:	updated data point
```math
\begin{aligned}
\text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - Turnover-based monetary amount:	calculated data point
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based monetary amount:	calculated data point
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	legacy data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	legacy data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	shared data point
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	legacy data point

## Investment firms
### Dealing on own Account Services - Turnover-based
* Turnover-based Total Assets invested under Investment Firm's Activities dealing on own Account:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Transitional:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	legacy data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point

### Dealing on own Account Services - CapEx-based

* CapEx-based Total Assets invested under Investment Firm's Activities dealing on own Account:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Transitional:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	legacy data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point

### Other Services - Turnover-based

* Turnover-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Transitional:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	legacy data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point

### Other Services - CapEx-based

* CapEx-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Transitional:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	legacy data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	shared data point
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	shared data point

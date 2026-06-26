# Overview

This page describes the mapping from the new EU Taxonomy Financials template introduced by Regulation (EU) 2026/73 to Dataland’s old EU Taxonomy Financials framework based on Regulation (EU) 2020/852.

The data points in the **EU Taxonomy Financials** framework are grouped into four categories based on how they relate to the **EU Taxonomy Financials (2026/73)** framework:
1. Unchanged Data Points
2. Calculated Data Points
3. Data Points with minor changes
4. Legacy Data Points Exclusive to EU Taxonomy Financials

General information on the mapping between old and new EU Taxonomy templates on Dataland is available here: [Mapping between old and new EU Taxonomy templates on Dataland](https://github.com/d-fine/Dataland/wiki/Mapping-between-old-and-new-EU-Taxonomy-templates-on-Dataland)

## 1. Unchanged Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for EU Taxonomy Financials (2020/852) - Expected implementation date: mid-August)*

These data points do not exist directly in the **EU Taxonomy Financials (2026/73)** framework but can be calculated from data points available in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of Data Points in EU Taxonomy Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-2020852).

## 3. Data Points with minor changes

These data points already existed in the **EU Taxonomy Financials (2020/852)** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Financials (2026/73)** framework is provided in the [List of Data Points in EU Taxonomy Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-financials-2020852).

## 4. Legacy Data Points Exclusive to EU Taxonomy Financials

These data points were removed from the EU Taxonomy Financials template and therefore do not exist in the new EU Taxonomy Financials (2026/73) framework.

# List of Data Points in EU Taxonomy Financials (2020/852)

![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
![New Data Point](https://img.shields.io/badge/New%20Data%20Point-3A7CA5)
![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)


## General ##
### General ###

* Fiscal Year Deviation:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Fiscal Year End:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Referenced Reports:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Are all Group Entities covered?:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Number of Employees:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Is NFRD mandatory?:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Is EU Taxonomy data reported on a mandatory basis?}
\end{aligned}
```
* Assurance:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

## Credit Institution

### Assets for Calculation of Green Asset Ratio

* Total (gross) Carrying Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Total Amount of Assets towards Taxonomy-relevant Sectors (Taxonomy-eligible):	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible}
\end{aligned}
```

* Total Amount of Assets which are Environmentally Sustainable (Taxonomy-aligned):	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Use of Proceeds:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Transitional:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional}
\end{aligned}
```

* Total Amount of Environmentally Sustainable Assets which are Enabling:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Turnover-based Total (gross) Carrying Amount} \times \text{Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling}
\end{aligned}
```

### Turnover-based Green Asset Ratio (stock)

* Substantial Contribution to Climate Change Mitigation in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Adapting:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

### CapEx-based Green Asset Ratio (stock)
* Substantial Contribution to Climate Change Mitigation in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation in Percent - Of which Adapting:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Use of Proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Use of Proceeds:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to any of the six Environmental Objectives in Percent - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

## Asset Management
### Average Value of Taxonomy-aligned Undertakings
* Weighted Average Value of all Investments - Turnover-based in Percent:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based in Percent:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - Turnover-based monetary amount:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based monetary amount:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)

## Insurance/Reinsurance

### Underwriting KPI

* Total of Absolute Premiums of Taxonomy-aligned Activities:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Total of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Total of Absolute Premiums of Taxonomy-eligible Activities} - \text{Total of Absolute Premiums of Taxonomy-aligned Activities}
\end{aligned}
```

* Total of Absolute Premiums of Taxonomy-non-eligible Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
 \text{Total of Absolute Premiums} - \text{Total of Absolute Premiums of Taxonomy-eligible Activities} 
\end{aligned}
```

* Proportion of Absolute Premiums of Taxonomy-aligned Activities:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Proportion of Absolute Premiums of Taxonomy-eligible but Taxonomy-non-aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Proportion of Absolute Premiums of Taxonomy-eligible Activities} - \text{Proportion of Absolute Premiums of Taxonomy-aligned Activities} 
\end{aligned}
```

* Proportion of Absolute Premiums of Taxonomy-non-eligible Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{100\%} - \text{Proportion of Absolute Premiums of Taxonomy-eligible Activities} 
\end{aligned}
```

### Average Value of Taxonomy-aligned Undertakings
* Weighted Average Value of all Investments - Turnover-based in Percent:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based in Percent:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - Turnover-based monetary amount:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of Turnover-based KPI in Percent - Aligned}
\end{aligned}
```

* Weighted Average Value of all Investments - CapEx-based monetary amount:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Assets covered by the KPI - monetary amount} \times \text{Share of CapEx-based KPI in Percent - Aligned}
\end{aligned}
```

### Breakdown of the Numerator of the KPI per Environmental Objective - Turnover-based
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of Turnover-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)

### Breakdown of the Numerator of the KPI per Environmental Objective - CapEx-based
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Climate Change Mitigation in Percent - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Climate Change Adaptation in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Sustainable Use and Protection of Water and Marine Resources in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Transition to a Circular Economy in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Pollution Prevention and Control in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Share of CapEx-based KPI substantially contributing to Protection and Restoration of Biodiversity and Ecosystems in Percent - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)

## Investment firms
### Dealing on own Account Services - Turnover-based
* Turnover-based Total Assets invested under Investment Firm's Activities dealing on own Account:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Climate Change Adaptation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Circular Economy - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

### Dealing on own Account Services - CapEx-based

* CapEx-based Total Assets invested under Investment Firm's Activities dealing on own Account:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Mitigation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Climate Change Adaptation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Circular Economy - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Pollution Prevention and Control - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Assets substantially contributing to any of the six Environmental Objectives - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

### Other Services - Turnover-based

* Turnover-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Circular Economy - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Turnover-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

### Other Services - CapEx-based

* CapEx-based Total Revenue from Investments and Services and Activities other than Dealing on own Account:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Transitional:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Mitigation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Climate Change Adaptation - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Sustainable Use and Protection of Water and Marine Resources - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Circular Economy - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Pollution Prevention and Control - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to Protection and Restoration of Biodiversity and Ecosystems - Of which Enabling:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Eligible:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Transitional:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* CapEx-based Proportion of Revenue substantially contributing to any of the six Environmental Objectives - Of which Enabling:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

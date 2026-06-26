# Overview

This page describes the mapping from the new EU Taxonomy Non-Financials template introduced by Regulation (EU) 2026/73 to Dataland’s old **EU Taxonomy Non-Financials** framework based on Regulation (EU) 2020/852.

The data points in the **EU Taxonomy Non-Financials** framework are grouped into four categories based on how they relate to the **EU Taxonomy Non-Financials (2026/73)** framework:
1. Unchanged Data Points
2. Calculated Data Points
3. Data Points with Minor Changes
4. Legacy Data Points Exclusive to EU Taxonomy Non-Financials

General information on the mapping between old and new EU Taxonomy templates on Dataland is available here: [Mapping between old and new EU Taxonomy templates on Dataland](https://github.com/d-fine/Dataland/wiki/Mapping-between-old-and-new-EU-Taxonomy-templates-on-Dataland)

## 1. Unchanged Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for the old EU Taxonomy Non-Financials - Expected implementation date: mid-August)*

These data points do not exist directly in the **EU Taxonomy Non-Financials (2026/73)** framework but can be calculated from existing data points in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of data points in EU Taxonomy Non-Financials](https://github.com/d-fine/Dataland/wiki/EU-Taxonomy-mapping-for-non%E2%80%90financial-undertakings%3A-new-template-%E2%86%92-old-template#list-of-data-points-in-eu-taxonomy-non-financials).

### Mapping to Non-Aligned Activities *(not yet implemented for old EU Taxonomy Non-Financials - Expected implementation date: mid-August)*

The data point **Non-Aligned Activities** contains a list of activities. These activities are mapped from the **Eligible or Aligned Activities** section of the **EU Taxonomy Non-Financials (2026/73)** framework.

Each activity has the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials | Mapping from EU Taxonomy Non-Financials (2026/73) |
|---|---|
| Activity | Eligible or Aligned Activities – Activity |
| NACE Code(s) | Eligible or Aligned Activities – NACE Code(s) |
| KPI | null |
| KPI (%) | Eligible or Aligned Activities – Eligible KPI (%) |


### Mapping to Aligned Activities *(not yet implemented for the old EU Taxonomy Non-Financials - Expected implementation date: mid-August)*

The data point **Aligned Activities** contains a list of activities. These activities are mapped from the **Eligible or Aligned Activities** section of the **EU Taxonomy Non-Financials (2026/73)** framework.

Each activity has the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials | Mapping from EU Taxonomy Non-Financials (2026/73) |
|---|---|
| Activity | Eligible or Aligned Activities – Activity |
| NACE Code(s) | Eligible or Aligned Activities – NACE Code(s) |
| KPI | Eligible or Aligned Activities – Aligned KPI |
| KPI (%) | Eligible or Aligned Activities – Aligned KPI (%) |
| Substantial Contribution Criteria – Climate Change Mitigation | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Climate Change Mitigation is disclosed / not empty |
| Substantial Contribution Criteria – Climate Change Adaptation | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Climate Change Adaptation is disclosed / not empty |
| Substantial Contribution Criteria – Water and Marine Resources | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Water and Marine Resources is disclosed / not empty |
| Substantial Contribution Criteria – Circular Economy | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Circular Economy is disclosed / not empty |
| Substantial Contribution Criteria – Pollution Prevention | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Pollution Prevention is disclosed / not empty |
| Substantial Contribution Criteria – Biodiversity and Ecosystems | 100% if Eligible or Aligned Activities – Substantial Contribution Criteria – Biodiversity and Ecosystems is disclosed / not empty |
| DNSH Criteria – Climate Change Mitigation | null |
| DNSH Criteria – Climate Change Adaptation | null |
| DNSH Criteria – Water and Marine Resources | null |
| DNSH Criteria – Circular Economy | null |
| DNSH Criteria – Pollution Prevention | null |
| DNSH Criteria – Biodiversity and Ecosystems | null |
| Minimum Safeguards | null |
| Enabling Activity | Eligible or Aligned Activities – Enabling Activity |
| Transitional Activity | Eligible or Aligned Activities – Transitional Activity |

## 3. Data Points with Minor Changes

These data points already existed in the **EU Taxonomy Non-Financials** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Non-Financials (2026/73)** framework is provided in the [List of data points in EU Taxonomy Non-Financials](https://github.com/d-fine/Dataland/wiki/EU-Taxonomy-mapping-for-non%E2%80%90financial-undertakings%3A-new-template-%E2%86%92-old-template#list-of-data-points-in-eu-taxonomy-non-financials).

## 4. Legacy Data Points Exclusive to EU Taxonomy Non-Financials

These data points do not exist in the **EU Taxonomy Non-Financials (2026/73)** framework and are only provided if the company reports using the old templates.

# List of data points in EU Taxonomy Non-Financials

![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)

## General

* Fiscal Year Deviation:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Fiscal Year End:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Scope Of Entities:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* NFRD Mandatory:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{Is EU Taxonomy data reported on a mandatory basis?}
\end{aligned}
```

* EU Taxonomy Activity Level Reporting:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Assurance:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Number of Employees:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* UN Global Compact Principles Compliance Policy:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* OECD Guidelines for Multinational Enterprises Compliance Policy:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* ILO Core Labour Standards:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Human Rights Due Diligence:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

## Revenue

* Total Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Non-Eligible Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{100\%} - \text{Revenue - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Revenue - Total Amount} \times (\text{100\%} - \text{Revenue - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Revenue - Total Amount} \times \text{Revenue - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Revenue - Eligible Share - Relative Share in Percent} - \text{Revenue - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
(\text{Revenue - Total Amount} \times \text{Revenue - Eligible Share - Relative Share in Percent}) - \text{Revenue - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (Revenue)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Transitional Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (Revenue)}
\end{aligned}
```

* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

## CapEx

* Total Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Non-Eligible Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{100\%} - \text{CapEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{CapEx - Total Amount} \times (\text{100\%} - \text{CapEx - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{CapEx - Total Amount} \times \text{CapEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{CapEx - Eligible Share - Relative Share in Percent} - \text{CapEx - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
(\text{CapEx - Total Amount} \times \text{CapEx - Eligible Share - Relative Share in Percent}) - \text{CapEx - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (CapEx)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Mitigation In Percent - Transitional Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Climate Change Adaptation In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Transition to a Circular Economy In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Pollution Prevention and Control In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Eligible:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Of which use of proceeds:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Enabling Share:	![Legacy Data Point](https://img.shields.io/badge/Legacy%20Data%20Point-6B7280)
* Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (CapEx)}
\end{aligned}
```

* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)

## OpEx

* Total Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Non-Eligible Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{100\%} - \text{OpEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{OpEx - Total Amount} \times (\text{100\%} - \text{OpEx - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Eligible Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{OpEx - Total Amount} \times \text{OpEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{OpEx - Eligible Share - Relative Share in Percent} - \text{OpEx - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
(\text{OpEx - Total Amount} \times \text{OpEx - Eligible Share - Relative Share in Percent}) - \text{OpEx - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (OpEx)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (OpEx)}
\end{aligned}
```
* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
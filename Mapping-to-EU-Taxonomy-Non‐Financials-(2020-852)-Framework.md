# Overview

This page describes the mapping to the **EU Taxonomy Non-Financials (2020/852)** framework on Dataland for companies reporting using the new templates from **Regulation (EU) 2026/73**.

If a company explicitly discloses a KPI that is part of the **EU Taxonomy Non-Financials (2020/852)** framework, the disclosed value is reported on Dataland. In this case, the explicitly disclosed value takes precedence over any shared or calculated value derived from the **EU Taxonomy Non-Financials (2026/73)** framework.

The data points in the **EU Taxonomy Non-Financials (2020/852)** framework are grouped into four categories based on how they relate to the **EU Taxonomy Non-Financials (2026/73)** framework.

General information on the mapping between EU Taxonomy frameworks on Dataland is available here: [Mapping between EU‐Taxonomy Frameworks on Dataland
](https://github.com/d-fine/Dataland/wiki/Mapping-between-EU%E2%80%90Taxonomy-Frameworks-on-Dataland)

## 1. Shared Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for EU Taxonomy Non-Financials (2020/852) - Expected implementation date: mid-August)*

These data points do not exist directly in the **EU Taxonomy Non-Financials (2026/73)** framework but can be calculated from existing data points in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of data points in EU Taxonomy Non-Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Non%E2%80%90Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-non-financials-2020852).

### Mapping to Non-Aligned Activities *(not yet implemented for EU Taxonomy Non-Financials (2020/852) - Expected implementation date: mid-August)*

The data point **Non-Aligned Activities** contains a list of activities. These activities are mapped from the **Eligible or Aligned Activities** section of the **EU Taxonomy Non-Financials (2026/73)** framework.

Each activity has the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials (2020/852) | Mapping from EU Taxonomy Non-Financials (2026/73) |
|---|---|
| Activity | Eligible or Aligned Activities – Activity |
| NACE Code(s) | Eligible or Aligned Activities – NACE Code(s) |
| KPI | null |
| KPI (%) | Eligible or Aligned Activities – Eligible KPI (%) |


### Mapping to Aligned Activities *(not yet implemented for EU Taxonomy Non-Financials (2020/852) - Expected implementation date: mid-August)*

The data point **Aligned Activities** contains a list of activities. These activities are mapped from the **Eligible or Aligned Activities** section of the **EU Taxonomy Non-Financials (2026/73)** framework.

Each activity has the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials (2020/852) | Mapping from EU Taxonomy Non-Financials (2026/73) |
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



## 3. Updated Data Points

These data points already existed in the **EU Taxonomy Non-Financials (2020/852)** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Non-Financials (2026/73)** framework is provided in the [List of data points in EU Taxonomy Non-Financials (2020/852)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Non%E2%80%90Financials-%282020-852%29-Framework/#list-of-data-points-in-eu-taxonomy-non-financials-2020852).

## 4. Legacy Data Points

These data points do not exist in the **EU Taxonomy Non-Financials (2026/73)** framework and are only provided if the company reports using the old templates.

# List of data points in EU Taxonomy Non-Financials (2020/852)

## General

* Fiscal Year Deviation:	shared data point
* Fiscal Year End:	shared data point
* Scope Of Entities:	shared data point
* NFRD Mandatory:	updated data point
```math
\begin{aligned}
\text{Is EU Taxonomy data reported on a mandatory basis?}
\end{aligned}
```

* EU Taxonomy Activity Level Reporting:	shared data point
* Assurance:	shared data point
* Number of Employees:	shared data point
* UN Global Compact Principles Compliance Policy:	shared data point
* OECD Guidelines for Multinational Enterprises Compliance Policy:	shared data point
* ILO Core Labour Standards:	shared data point
* Human Rights Due Diligence:	shared data point

## Revenue

* Total Amount:	shared data point
* Non-Eligible Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{100\%} - \text{Revenue - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{Revenue - Total Amount} \times (\text{100\%} - \text{Revenue - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	shared data point
* Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{Revenue - Total Amount} \times \text{Revenue - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{Revenue - Eligible Share - Relative Share in Percent} - \text{Revenue - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	calculated data point
```math
\begin{aligned}
(\text{Revenue - Total Amount} \times \text{Revenue - Eligible Share - Relative Share in Percent}) - \text{Revenue - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (Revenue)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Transitional Share:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Eligible:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Eligible:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Eligible:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Eligible:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Enabling Share:	legacy data point
* Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (Revenue)}
\end{aligned}
```

* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point

## CapEx

* Total Amount:	shared data point
* Non-Eligible Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{100\%} - \text{CapEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{CapEx - Total Amount} \times (\text{100\%} - \text{CapEx - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	shared data point
* Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{CapEx - Total Amount} \times \text{CapEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{CapEx - Eligible Share - Relative Share in Percent} - \text{CapEx - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	calculated data point
```math
\begin{aligned}
(\text{CapEx - Total Amount} \times \text{CapEx - Eligible Share - Relative Share in Percent}) - \text{CapEx - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (CapEx)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Climate Change Mitigation In Percent - Transitional Share:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Eligible:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Climate Change Adaptation In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Eligible:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Eligible:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Eligible:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Enabling Share:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Eligible:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Of which use of proceeds:	legacy data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Enabling Share:	legacy data point
* Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (CapEx)}
\end{aligned}
```

* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point

## OpEx

* Total Amount:	shared data point
* Non-Eligible Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{100\%} - \text{OpEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{OpEx - Total Amount} \times (\text{100\%} - \text{OpEx - Eligible Share - Relative Share in Percent})
\end{aligned}
```

* Eligible Share - Relative Share in Percent:	shared data point
* Eligible Share - Absolute Share:	calculated data point
```math
\begin{aligned}
\text{OpEx - Total Amount} \times \text{OpEx - Eligible Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Relative Share in Percent:	calculated data point
```math
\begin{aligned}
\text{OpEx - Eligible Share - Relative Share in Percent} - \text{OpEx - Aligned Share - Relative Share in Percent}
\end{aligned}
```

* Non-Aligned Share - Absolute Share:	calculated data point
```math
\begin{aligned}
(\text{OpEx - Total Amount} \times \text{OpEx - Eligible Share - Relative Share in Percent}) - \text{OpEx - Aligned Share - Absolute Share}
\end{aligned}
```

* Non-Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (OpEx)}
\end{aligned}
```

* Aligned Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Eligible or Aligned Activities (OpEx)}
\end{aligned}
```
* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point
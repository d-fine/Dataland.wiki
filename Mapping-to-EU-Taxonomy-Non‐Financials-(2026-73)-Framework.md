# Overview

This page describes the mapping to the **EU Taxonomy Non-Financials (2026/73)** framework on Dataland for companies that report EU Taxonomy data using the old templates.

If a company explicitly discloses a KPI that is part of the **EU Taxonomy Non-Financials (2026/73)** framework, the disclosed value is reported on Dataland. In this case, the explicitly disclosed value takes precedence over any shared or calculated value derived from the **EU Taxonomy Non-Financials (2020/852)** framework.

The data points in the **EU Taxonomy Non-Financials (2026/73)** framework are grouped into five categories based on how they relate to the **EU Taxonomy Non-Financials (2020/852)** framework.

General information on the mapping between EU Taxonomy frameworks on Dataland is available here: [Mapping between EU‐Taxonomy Frameworks on Dataland
](https://github.com/d-fine/Dataland/wiki/Mapping-between-EU%E2%80%90Taxonomy-Frameworks-on-Dataland)

## 1. Shared Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

These data points do not exist directly in the **EU Taxonomy Non-Financials (2020/852)** framework but can be calculated from existing data points in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of Data Points in EU Taxonomy Non-Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Non%E2%80%90Financials-%282026-73%29-Framework/#list-of-data-points-in-eu-taxonomy-non-financials-202673).

### Mapping to Eligible or Aligned Activities *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

The data point **Eligible or Aligned Activities** contains a list of activities. These activities are mapped from the **Non-Aligned Activities** and **Aligned Activities** sections of the **EU Taxonomy Non-Financials (2020/852)** framework.

Each activity contains the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials (2026/73) | Mapping from EU Taxonomy Non-Financials (2020/852) |
|---|---|
| Activity | Aligned Activities – Activity or Non-Aligned Activities – Activity |
| NACE Code(s) | Aligned Activities – NACE Code(s) or Non-Aligned Activities – NACE Code(s) |
| Aligned KPI | Aligned Activities – KPI |
| Aligned KPI (%) | Aligned Activities – KPI (%) |
| Eligible KPI (%) | Aligned Activities – KPI (%) + Non-Aligned Activities – KPI (%) |
| Substantial Contribution Criteria – Climate Change Mitigation | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Climate Change Mitigation is disclosed / not empty |
| Substantial Contribution Criteria – Climate Change Adaptation | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Climate Change Adaptation is disclosed / not empty |
| Substantial Contribution Criteria – Water and Marine Resources | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Water and Marine Resources is disclosed / not empty |
| Substantial Contribution Criteria – Circular Economy | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Circular Economy is disclosed / not empty |
| Substantial Contribution Criteria – Pollution Prevention | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Pollution Prevention is disclosed / not empty |
| Substantial Contribution Criteria – Biodiversity and Ecosystems | Aligned Activities – KPI (%) if Aligned Activities – Substantial Contribution Criteria – Biodiversity and Ecosystems is disclosed / not empty |
| Enabling Activity | Aligned Activities – Enabling Activity |
| Transitional Activity | Aligned Activities – Transitional Activity |

## 3. Updated Data Points

These data points already existed in the **EU Taxonomy Non-Financials (2020/852)** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the **EU Taxonomy Non-Financials (2020/852)** framework is provided in the [List of Data Points in EU Taxonomy Non-Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/Mapping-to-EU-Taxonomy-Non%E2%80%90Financials-%282026-73%29-Framework/#list-of-data-points-in-eu-taxonomy-non-financials-202673).

## 4. New Data Points Related to Nuclear and Gas Activities (N&G) *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

These data points do not exist in the **EU Taxonomy Non-Financials (2020/852)** framework or in the **EU Taxonomy Nuclear and Gas** framework as standalone fields. However, they are related to data points from the **EU Taxonomy Nuclear and Gas** framework.

The values are automatically calculated from disclosures of taxonomy-eligible and taxonomy-aligned economic activities in the **Eligible or Aligned Activities** section. These data points are not part of the templates provided in **Regulation (EU) 2026/73**; they were introduced on Dataland to help members determine the share of nuclear and fossil gas activities for non-financial undertakings.

For the applicable nuclear and fossil gas activities, the relevant relative eligible or aligned shares, expressed as percentages, are summed.

The applicable activities are:

- **Nuclear activities:** Activities referred to in Sections **4.26, 4.27, and 4.28** of Annexes I and II to Delegated Regulation (EU) 2021/2139.
- **Fossil gas activities:** Activities referred to in Sections **4.29, 4.30, and 4.31** of Annexes I and II to Delegated Regulation (EU) 2021/2139.

## 5. New Data Points

These data points were newly introduced in the **EU Taxonomy Non-Financials (2026/73)** framework and do not exist in the **EU Taxonomy Non-Financials (2020/852)** framework.

# List of data points in EU-Taxonomy Non-Financials (2026/73)
## General

* Fiscal Year Deviation:	shared data point
* Fiscal Year End:	shared data point
* Scope Of Entities:	shared data point
* Is EU Taxonomy data reported on a mandatory basis?:	updated data point
```math
\begin{aligned}
\text{NFRD Mandatory}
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
* Eligible Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Aligned Share - Relative Share in Percent:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point
* Relative Share of Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Relative Share of Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Relative Share of Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Relative Share of Fossil Gas Activities in Percent - Aligned:	new data point (N&G)
* Non-Assessed Share - Relative Share in Percent:	new data point
* Eligible or Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (Revenue) and Aligned Activities (Revenue)}
\end{aligned}
```

## CapEx

* Total Amount:	shared data point
* Eligible Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Aligned Share - Relative Share in Percent:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point
* Relative Share of Nuclear Activities in Percent - Eligible:	new data point (N&G)
* Relative Share of Nuclear Activities in Percent - Aligned:	new data point (N&G)
* Relative Share of Fossil Gas Activities in Percent - Eligible:	new data point (N&G)
* Relative Share of Fossil Gas Activities in Percent - Aligned:	new data point (N&G)
* Non-Assessed Share - Relative Share in Percent:	new data point
* Eligible or Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (CapEx) and Aligned Activities (CapEx)}
\end{aligned}
```

## OpEx

* Total Amount:	shared data point
* Eligible Share - Relative Share in Percent:	shared data point
* Aligned Share - Absolute Share:	shared data point
* Aligned Share - Relative Share in Percent:	shared data point
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	shared data point
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	shared data point
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	shared data point
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	shared data point
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	shared data point
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	shared data point
* Enabling Share In Percent:	shared data point
* Transitional Share In Percent:	shared data point
* Non-Assessed Share - Relative Share in Percent:	new data point
* Eligible or Aligned Activities:	calculated data point
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (OpEx) and Aligned Activities (OpEx)}
\end{aligned}
```
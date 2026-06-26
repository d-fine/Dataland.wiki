# Overview

This page describes the mapping from the old EU Taxonomy Non-Financials template introduced by Regulation (EU) 2020/852 to Dataland’s new EU Taxonomy Non-Financials (2026/73) framework based on Regulation (EU) 2026/73.

The data points in the **EU Taxonomy Non-Financials (2026/73)** framework are grouped into five categories based on how they relate to the **EU Taxonomy Financials** framework:
1. Unchanged Data Points
2. Calculated Data Points
3. Data Points with Minor Changes
4. New Data Points Related to Nuclear and Gas Activities (N&G) Exclusive to EU Taxonomy Non-Financials (2026/73)
5. New Data Points Exclusive to EU Taxonomy Non-Financials (2026/73)

General information on the mapping between old and new EU Taxonomy templates on Dataland is available here: [Mapping between old and new EU Taxonomy templates on Dataland](https://github.com/d-fine/Dataland/wiki/Mapping-between-old-and-new-EU-Taxonomy-templates-on-Dataland)

## 1. Unchanged Data Points

These data points are used in both frameworks without any change in meaning or usage.

## 2. Calculated Data Points *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

These data points do not exist directly in the old **EU Taxonomy Non-Financials** framework but can be calculated from existing data points in that framework.

The calculation logic for these data points is provided for each respective data point in the [List of Data Points in EU Taxonomy Non-Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/EU-Taxonomy-mapping-for-non%E2%80%90financial-undertakings%3A-old-template-%E2%86%92-new-template/#list-of-data-points-in-eu-taxonomy-non-financials-202673).

### Mapping to Eligible or Aligned Activities *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

The data point **Eligible or Aligned Activities** contains a list of activities. These activities are mapped from the **Non-Aligned Activities** and **Aligned Activities** sections of the old **EU Taxonomy Non-Financials** framework.

Each activity contains the following properties, which are mapped as described below:

| Property in EU Taxonomy Non-Financials (2026/73) framework | Mapping from EU Taxonomy Non-Financials framework |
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

## 3. Data Points with Minor Changes

These data points already existed in the old **EU Taxonomy Non-Financials** framework and were updated in line with the new templates. Updates may affect the data point’s name, category, subcategory, tooltip, and export alias.

For each updated data point, the corresponding data point in the old **EU Taxonomy Non-Financials** framework is provided in the [List of Data Points in EU Taxonomy Non-Financials (2026/73)](https://github.com/d-fine/Dataland/wiki/EU-Taxonomy-mapping-for-non%E2%80%90financial-undertakings%3A-old-template-%E2%86%92-new-template/#list-of-data-points-in-eu-taxonomy-non-financials-202673).

## 4. New Data Points Related to Nuclear and Gas Activities (N&G) Exclusive to EU Taxonomy Non-Financials (2026/73) *(not yet implemented for EU Taxonomy Non-Financials (2026/73) - Expected implementation date: mid-August)*

These data points do not exist in the **EU Taxonomy Non-Financials** framework or in the **EU Taxonomy Nuclear and Gas** framework as standalone fields. However, they are related to data points from the **EU Taxonomy Nuclear and Gas** framework.

The values are automatically calculated from disclosures of taxonomy-eligible and taxonomy-aligned economic activities in the **Eligible or Aligned Activities** section. These data points are not part of the templates provided in **Regulation (EU) 2026/73**; they were introduced on Dataland to help members determine the share of nuclear and fossil gas activities for non-financial undertakings.

For the applicable nuclear and fossil gas activities, the relevant relative eligible or aligned shares, expressed as percentages, are summed.

The applicable activities are:

- **Nuclear activities:** Activities referred to in Sections **4.26, 4.27, and 4.28** of Annexes I and II to Delegated Regulation (EU) 2021/2139.
- **Fossil gas activities:** Activities referred to in Sections **4.29, 4.30, and 4.31** of Annexes I and II to Delegated Regulation (EU) 2021/2139.

## 5. New Data Points Exclusive to EU Taxonomy Non-Financials (2026/73)

These data points were newly introduced in the **EU Taxonomy Non-Financials (2026/73)** framework and do not exist in the **EU Taxonomy Non-Financials** framework.

# List of data points in EU-Taxonomy Non-Financials (2026/73)

![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
![New Data Point](https://img.shields.io/badge/New%20Data%20Point-3A7CA5)
![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)

## General

* Fiscal Year Deviation:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Fiscal Year End:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Scope Of Entities:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Is EU Taxonomy data reported on a mandatory basis?:	![Data Point with Minor Changes](https://img.shields.io/badge/Data%20Point%20with%20Minor%20Changes-6C63A6)
```math
\begin{aligned}
\text{NFRD Mandatory}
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
* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Relative Share of Nuclear Activities in Percent - Eligible:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Nuclear Activities in Percent - Aligned:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Fossil Gas Activities in Percent - Eligible:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Fossil Gas Activities in Percent - Aligned:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Non-Assessed Share - Relative Share in Percent:	![New Data Point](https://img.shields.io/badge/New%20Data%20Point-3A7CA5)
* Eligible or Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (Revenue) and Aligned Activities (Revenue)}
\end{aligned}
```

## CapEx

* Total Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Relative Share of Nuclear Activities in Percent - Eligible:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Nuclear Activities in Percent - Aligned:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Fossil Gas Activities in Percent - Eligible:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Relative Share of Fossil Gas Activities in Percent - Aligned:	![New Data Point (N&G)](https://img.shields.io/badge/New%20Data%20Point%20%28N%26G%29-4A6FA5)
* Non-Assessed Share - Relative Share in Percent:	![New Data Point](https://img.shields.io/badge/New%20Data%20Point-3A7CA5)
* Eligible or Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (CapEx) and Aligned Activities (CapEx)}
\end{aligned}
```

## OpEx

* Total Amount:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Eligible Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Absolute Share:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Aligned Share - Relative Share in Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Mitigation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Climate Change Adaptation In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Sustainable Use and Protection of Water and Marine Resources In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Transition to a Circular Economy In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Pollution Prevention and Control In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Substantial Contribution to Protection and Restoration of Biodiversity and Ecosystems In Percent - Aligned:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Enabling Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Transitional Share In Percent:	![Unchanged Data Point](https://img.shields.io/badge/Unchanged%20Data%20Point-4C956C)
* Non-Assessed Share - Relative Share in Percent:	![New Data Point](https://img.shields.io/badge/New%20Data%20Point-3A7CA5)
* Eligible or Aligned Activities:	![Calculated Data Point](https://img.shields.io/badge/Calculated%20Data%20Point-D68C45)
```math
\begin{aligned}
\text{Activities extracted from Non-Aligned Activities (OpEx) and Aligned Activities (OpEx)}
\end{aligned}
```
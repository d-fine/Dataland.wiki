## DALA-7872: Remove dataland-data-exporter from the codebase

The dataland-data-exporter service has been decommissioned and removed from the codebase. It was the service that produced the legacy SFDR CSV and SQL Server exports. The exporter's container is no longer built or deployed and the sftp access of the users that used the dataland-data-exporter service has been disabled.

## DALA-7761: Add Validation for Currency Datapoints

We improved the calculation rules for the EU Taxonomy frameworks and made them more robust. Calculated values, such as the absolute CapEx shares (eligible, non-eligible and non-aligned), are now shown correctly when you work with the EU Taxonomy Non-Financials (2026/73) framework and its predecessor. To avoid incomplete data, Dataland now also checks that a monetary amount is always entered together with its currency, whether you upload data or edit it later.

## DALA-7862: Rework Data Model for SFDR

We aligned the SFDR framework with the KPI naming and scope agreed with members and providers. Several KPIs were renamed, obsolete ones were removed, and new financial KPIs such as market capitalization, total equity and GDP were added to support PCAF calculations. Your existing data was migrated automatically. In particular this change affected the following data points.

### Renamed KPIs
| Category | Previous name | New name | Old field | New field |
|---|---|---|---|---|
| Environmental / Water | Water consumption (m³) | Water withdrawal (m³) | `waterConsumptionInCubicMeters` | `waterWithdrawalInCubicMeters` |
| Environmental / Water | Relative water usage (m³ per million EUR revenue) | Water withdrawal intensity (m³ per million EUR revenue) | `relativeWaterUsageInCubicMetersPerMillionEURRevenue` | `waterWithdrawalIntensityInCubicMetersPerMillionEURRevenue` |
| Environmental / Biodiversity | Land degradation, desertification, soil sealing exposure | Land degradation, desertification, soil sealing | `landDegradationDesertificationSoilSealingExposure` | `landDegradationDesertificationSoilSealing` |
| Social / Social and employee matters | Violation of tax rules and regulation | Violation of UNGC principles and OECD guidelines | `violationOfTaxRulesAndRegulation` | `violationOfUngcPrinciplesAndOecdGuidelines` |
| Social / Human rights | Reported child labour incidents | Risk of child labour incidents | `reportedChildLabourIncidents` | `riskOfChildLabourIncidents` |
| Social / Human rights | Reported forced or compulsory labour incidents | Risk of reported forced or compulsory labour incidents | `reportedForcedOrCompulsoryLabourIncidents` | `riskOfReportedForcedOrCompulsoryLabourIncidents` |
| Social / Anti-corruption and anti-bribery | Reported convictions of bribery and corruption | Number of reported convictions of bribery and corruption | `reportedConvictionsOfBriberyAndCorruption` | `numberOfReportedConvictionsOfBriberyAndCorruption` |

### Removed KPIs
| Category | KPI | Field |
|---|---|---|
| Environmental / Energy performance | Applicable high impact climate sectors | `applicableHighImpactClimateSectors` |
| Environmental / Biodiversity | Highly biodiverse grassland exposure | `highlyBiodiverseGrasslandExposure` |
| Environmental / Greenhouse gas emissions | Scope 4 GHG emissions | `scope4GhgEmissionsInTonnes` |
| Environmental / Greenhouse gas emissions | GHG intensity Scope 4 | `ghgIntensityScope4InTonnesPerMillionEURRevenue` |
| Social / Green securities | Securities not certified as green | `securitiesNotCertifiedAsGreen` |
| Social / Social and employee matters | ISO 14001 certificate | `iso14001Certificate` |
| Social / Social and employee matters | Transparency disclosure policy | `transparencyDisclosurePolicy` |
| Social / Social and employee matters | Technologies expertise transfer policy | `technologiesExpertiseTransferPolicy` |
| Social / Social and employee matters | Average gross hourly earnings, male employees | `averageGrossHourlyEarningsMaleEmployees` |
| Social / Social and employee matters | Average gross hourly earnings, female employees | `averageGrossHourlyEarningsFemaleEmployees` |
| General / General | Data date | `dataDate` |
| General / General | Fiscal year deviation | `fiscalYearDeviation` |

### New KPIs
| Category | KPI | Field |
|---|---|---|
| General / Company | Company exchange status (listed / unlisted) | `companyExchangeStatus` |
| Financial / Financial | Gross domestic product (GDP) in EUR | `grossDomesticProductGdpInEUR` |
| Financial / Financial | PPP-adjusted GDP (USD) | `pppAdjustedGrossDomesticProductGdp` |
| Financial / Listed company | Market capitalization | `marketCapitalizationInEUR` |
| Financial / Listed company | Minorities interest | `minoritiesInterestInEUR` |
| Financial / Unlisted company | Total equity | `totalEquityInEUR` |
| Financial / Unlisted company | Total equity and debt | `totalEquityAndDebtInEUR` |

### Category changes
| Category (new) | KPI | Previous category | Field |
|---|---|---|---|
| General / Company | Fiscal year end | General / General | `fiscalYearEnd` |
| General / Company | Main PCAF sector (allowed values updated) | General / Company| `mainPcafSector` |
| Financial / Financial | Total revenue | Environmental / Greenhouse gas emissions | `totalRevenueInEUR` |
| Financial / Financial | Book value of debt | Listed company (per ticket) | `bookValueOfDebtInEUR` |
| Financial / Listed company | Enterprise value | Environmental / Greenhouse gas emissions | `enterpriseValueInEUR` |
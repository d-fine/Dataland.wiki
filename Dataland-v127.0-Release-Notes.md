## DALA-7872: Remove dataland-data-exporter from the codebase

The dataland-data-exporter service has been decommissioned and removed from the codebase. It was the service that produced the legacy SFDR CSV and SQL Server exports. The exporter's container is no longer built or deployed and the sftp access of the users that used the dataland-data-exporter service has been disabled.

## DALA-7761: Add Validation for Currency Datapoints

We improved the calculation rules for the EU Taxonomy frameworks and made them more robust. Calculated values, such as the absolute CapEx shares (eligible, non-eligible and non-aligned), are now shown correctly when you work with the EU Taxonomy Non-Financials (2026/73) framework and its predecessor. To avoid incomplete data, Dataland now also checks that a monetary amount is always entered together with its currency, whether you upload data or edit it later.

## DALA-7862: Rework Data Model for SFDR

We aligned the SFDR framework with the KPI naming and scope agreed with members and providers. Several KPIs were renamed, obsolete ones were removed, and new financial KPIs such as market capitalization, total equity and GDP were added to support PCAF calculations. Your existing data was migrated automatically.
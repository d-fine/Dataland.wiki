# Dataland v96.0: Release Notes

## List of tickets

### DALA-1424: Improve Swagger UI experience (API-only)

Our Swagger UI, which documents the use of the API, has been enhanced with various descriptions and examples. Essentially all path variables and request parameters now have descriptions and examples (see the first screenshot), and the JSON schemas of request and response bodies now have more expressive example values (see the second screenshot).

<div align="center">
<img width="1053" height="372" alt="Screenshot 2025-07-21 134243" src="https://github.com/user-attachments/assets/78a49f99-6af8-46e7-ac78-0b502d6fe021" />
<img width="624" height="688" alt="Screenshot 2025-07-21 134334" src="https://github.com/user-attachments/assets/79745702-a94c-493c-adf6-220debcc837b" />
</div>

### DALA-5942: Export aliases for improved download functionality

We’ve improved the CSV and Excel data export functionality by introducing human-readable aliases for column headers, replacing overly technical field names (e.g. `SCOPE_1_GHG_EMISSIONS_IN_T` instead of `data.environmental.greenhouseGasEmissions.scope1GhgEmissionsInTonnes.value`). The original JSON export remains unchanged.
A new toggle in the frontend allows users to choose between exporting with the original headers or the new aliases, with alias export only available when "Values only" is selected:

<img width="358" height="594" alt="468632073-00dccc0f-d24f-4790-9f76-32da5988a422" src="https://github.com/user-attachments/assets/669edd06-7d1a-4f93-a69d-a0a96996fc49" />

### DALA-6051: Data export: Columns that cannot have a non-null value should not be exported
In our previous logic we added columns to our data export (CSV and Excel) that never contained any values. For example, for the Eu Taxonomy Financials framework we exported a list of aligned activities and their values, and additionally we exported one new column that contained the reported data quality for all those activities, even though the user selected that they want to export values only, no additional information. That is now fixed.

### DALA-6070: Change the appearance of "Nuclear and Gas" data

The column order for nuclear and gas datasets has been aligned across the platform. Previously, the live data view displayed the columns in the order CCM, CCA, CCM+CCA, which differed from both the reports and the Dataland UI, where the order is CCM+CCA, CCM, CCA.

### DALA-6096: "Nuclear and Gas" metadata not displayed in certain situations

Metadata for nuclear and gas components with null values is now properly displayed in the frontend. Previously, when a component such as nuclearAndGasTaxonomyCapex had a null value but still included metadata like data source or data quality, this information was not shown in the UI. This has been corrected to ensure that metadata is displayed consistently, even when the component value is null, as is already the case for other components.

# Dataland v95.0: Release Notes

## List of tickets

### DALA-5780: Continuous Monitoring of companies in portfolio

Member users can now activate continuous monitoring for their portfolios. It is activated per portfolio using the new "EDIT MONITORING" button located on the right above the list of companies in the currently selected portfolio on the "MY PORTFOLIOS" page, see the following screenshot.

<img width="900" height="500" alt="Screenshot 2025-07-18 135134" src="https://github.com/user-attachments/assets/6ebd523a-6c63-42f4-a340-2fe4da1d7cca" />

As a member user, clicking on this button opens a new window (modal) where a starting reporting period (year) and the monitored frameworks can be chosen. "SFDR" is for monitoring of the SFDR framework only, while "EU Taxonomy" is for monitoring of the frameworks "EU Taxonomy for Financial Companies", "EU Taxonomy for Non-Financial Companies" and "EU Taxonomy Nuclear and Gas".

Currently, the effect of activating monitoring for a portfolio is that for all companies in the portfolio, all of the chosen frameworks and all reporting periods from the chosen one until 2024, data requests will be automatically created as appropriate. You can change the settings of your active monitoring per portfolio and, in particular, turn the monitoring off again completely using the "EDIT MONITORING" button. Please note that data requests created from activating the monitoring at some point are **not** automatically withdrawn when doing so.

### DALA-5533: Add companies to a portfolio from the company page

Users can now add a company to their portfolios directly from the company overview page. By clicking the new “+ Add to a portfolio” button, you can select one or multiple portfolios and confirm your selection.

<img width="900" height="500" alt="468046938-b5225d8e-f937-4bb1-857d-4512f5790c8f" src="https://github.com/user-attachments/assets/02d0b98d-ebcb-416d-a096-5cebf51548a8" />

### DALA-5870: Remove some frameworks (API-impact)

The following four unused frameworks were removed from Dataland completely:
* WWF Pathways to Paris
* ESG Datenkatalog für Großunternehmen
* Heimathafen
* Additional Company Information

This streamlines the browsing experience on Dataland and helps us focus on the frameworks that actually matter to our customers. The following frameworks remain:
* SFDR
* EU Taxonomy for Financial Companies
* EU Taxonomy for Non-Financial Companies
* EU Taxonomy Nuclear and Gas
* LkSG
* VSME

This is an **API-breaking change** with more details on the API-impact given in the [Noteworthy API Changes section](#noteworthy-api-changes-in-v950).

### DALA-5146: Improve Atom and Gas display

The display of Atom and Gas datasets has been improved as follows:
* Uploaded PDFs now appear at the top of the page.
* All activity table rows are now displayed; previously, empty rows were omitted.
* Fixed an issue where the % sign could wrap to the next line.

### DALA-2496: CapEx and OpEx Aligned Activities wrongfully display Revenue in Headers

Aligned and non-aligned activity windows for EU Taxonomy non-financial data sets now correctly display "CapEx", "OpEx", and "Revenue" in their headings and column labels. Previously, all windows incorrectly showed "Revenue" in place of the appropriate terms.

### DALA-5917: Unify NFRD Mandatory fields in Financials and Non-Financials

The EU Taxonomy Financials and EU Taxonomy Non-Financials frameworks now share a single datapoint indicating whether the NFRD is mandatory for a given company. Previously, each framework used separate datapoints for this information. The structure of the associated data

## Noteworthy API changes in v95.0: API-breaking changes

### DALA-5870

As mentioned above, this ticket changes the **DataTypeEnum** due to the removal of frameworks. This can lead to client errors even when none of the removed enum values are used. Moreover, please note that the framework-specific data controllers associated with the four removed frameworks have disappared completely.

Customers are kindly requested to regenerate their Dataland clients to ensure their API integration keeps working.

## Noteworthy API changes in v95.0: Non-breaking API changes

This sprint did not contain any non-breaking API changes of relevance to our customers.
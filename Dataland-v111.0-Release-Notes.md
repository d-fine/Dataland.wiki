## DALA-6615: Make it possible in the portfolio Export to export only the "latest" reporting period. 

When exporting data for a portfolio or a specific company, there is now a toggle "Latest reporting period only". When toggled on, the download will only return data for the latest available reporting period.

## DALA-6863: Add Member View to Data Sourcing Functionalities (frontend)
We have enhanced the Data Requests pages to provide a more comprehensive view of data requests and sourcing objects for all users. While the non-admin view now includes all relevant data points, admins have been granted an expanded view that displays the complete set of information for both the data sourcing and request objects. To further improve transparency and auditability, the Data Request Details page now features a chronological history of changes, allowing users to track every state transition for both requests and their associated data sourcing objects.

## DALA-6890: Rewrite QA page

The QA Overview page has been redesigned. The number of the available QA reports is now displayed here for each review, together with the name of the reviewer who is currently assigned.

## DALA-6931: Priority for Data-Sourcings

Data sourcing objects now have a priority field, with 1 being the highest priority and 10 as the default. Admins can additionally patch all variable fields of a data sourcing object - including priority, expected publication dates, document IDs, state, and more - via the PATCH /data-sourcing/{dataSourcingId} endpoint.

## DALA-4998: Add Assurance Data Point to QA-reports

QA reports for Assurance can now be posted for the EU Taxonomy Financial and Non-Financial frameworks, improving report completeness and accuracy.

# Noteworthy API changes in v111.0
* PATCH /data-sourcing/{dataSourcingId} - New admin-only endpoint to update all variable fields of a data sourcing object in a single request (priority, expected publication dates, document IDs, state, document collector, data extractor, admin comment, date of next sourcing attempt). Null fields are ignored.                                                                         
* All GET /data-sourcing endpoints - The priority field is now included in responses for admins and data providers. Non-privileged users receive null.
* POST /data-sourcing/priorities - Bulk endpoint to retrieve priorities for a list of data dimensions. Accessible to reviewers and admins.


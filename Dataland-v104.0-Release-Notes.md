## DALA-5670: Frontend support for uploading and editing data points from the View Data page

The "EDIT DATA" button now activates an "Edit Mode" that enables direct editing of individual data points within the framework overview page. Edit icons appear next to data points, opening a comprehensive dialog for modifying values, currency, quality, data source, page numbers, and comments. Uploaded documents are fully integrated, allowing users to link documents with automatic updates to publication dates. All changes are immediately visible streamlining the data editing workflow. The previous full dataset creation functionality remains available through the "EDIT DATASET" button.  This feature is currently available to users with Reviewer and Uploader rights and will be accessible for Dataland members later.

<img width="445" height="651" alt="The new modal for editing data points" src="https://github.com/user-attachments/assets/a190b85d-ce7a-4731-b684-c658a3584d2e" />

## DALA-6402: New requests in frontend (API-impact)

Users can now view and manage their data requests from the new [Data Sourcing Service](https://github.com/d-fine/Dataland/wiki/Dataland-v102.0:-Release-Notes#dala-6294-introduce-data-sourcing-service-api-only) directly in the frontend. The **MY DATA REQUESTS** tab now displays the new requests. This release continues the transition toward full adoption of the Data Sourcing Service.

Until this transition is complete, the old requests remain accessible on the **MY DATA REQUESTS LEGACY** tab.

## DALA-4295: Introduce company premium services in the backend (API-impact)

The purpose of this ticket is to replace the Premium User Keycloak role by a new Dataland Member role for users, which is derived from that user having some company role in a company that is a Dataland member. To that end, we introduced "company rights", which are attributed to companies (not users) on Dataland and currently have the two instances "Member" and "Provider". A user having any role in a company with Member rights has the "inherited role" Dataland Member.

In the Data Sourcing Service, User Service and Batch Manager, the old premium user checks were subsequently replaced by checks whether the user is a Dataland member (or has the Keycloak role "Admin"). In particular, henceforth Dataland members (not premium users) are able to create an unlimited number of daily requests and activate monitoring for their portfolios.

## DALA-6332: Use extended format for Fiscal Year End/Deviation in SFDR and PCAF (API-impact)

We have migrated certain plain data points, such as plainDateFiscalYearEnd and plainEnumFiscalYearDeviation, to extended data points. From now on, when uploading SFDR or PCAF data, these data points will have the extended format already used for the EU taxonomy framework. This should also be considered when using the Swagger UI.

# Noteworthy API changes in v104.0

## Breaking API changes

As part of DALA-6332, the plainDateFiscalYearEnd and plainEnumFiscalYearDeviation data points were migrated to the extendedDateFiscalYearEnd and extendedEnumFiscalYearDeviation data points, respectively. This change affects working with SFDR and PCAF data in particular.

## Non-breaking API changes

In DALA-6402, several endpoints inside the Request controller from the Data Sourcing Service now also return the company name and the user email. Furthermore, there is now an endpoint to retrieve all requests for the currently logged in user.

In DALA-4295, the Community Manager obtained two new controllers:
* Company Rights Controller, with admin-only endpoints for posting, retrieving and deleting company rights.
* Inherited Roles Controller, with an endpoint `GET /inherited-roles/{userId}`, which each Dataland user can utilize to query their own inherited roles. Dataland admins can, of course, query the inherited roles of any user.
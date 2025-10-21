## DALA-6294: Introduce Data Sourcing Service (API-only)

This ticket introduced a new backend service, called Data Sourcing Service, which will be responsible for handling the documentation of our data sourcing process via so-called data sourcing objects in the future. The service also harbors a new kind of data request objects (with their own set of request states matching the envisioned new data sourcing workflow), which will eventually replace the data requests currently in use.

In addition to setting the service up, this ticket also implemented a variety of endpoints for it (see the section on noteworthy API changes below).

## DALA-6295: Create new requests in data sourcing service (API-impact)

In this follow-up ticket of DALA-6294, the new Data Sourcing Service was connected to the frontend in the following ways:
* Single requests made from the corresponding page in the web interface are now created and stored as requests of the new kind. The request form was adapted accordingly, see the following screenshot.
<img width="1449" height="707" alt="Single_Request" src="https://github.com/user-attachments/assets/6d55ed82-5d8b-47e9-985b-e688d944750c" />

* The form for making a bulk data request was removed completely, as bulk requests are intended to only be made via portfolios in the future.
* Activating monitoring for a portfolio now makes a bulk data request of the new kind, i.e., a bulk of individual requests of the new kind are created and stored.

Please note that displaying requests of the new kind in the frontend was not part of this ticket. That is, while requests of the new kind are created and safely stored in our databases, only those of the old kind are displayed under tabs such as "My Data Requests". We kindly ask our users for a bit of patience before we finalize the integration of the new request system in the frontend.

## DALA-5963: Introduce Document upload in the UI

The new document upload feature allows company Owners or Uploaders to add documents for their company directly through the platform. 
Documents can be submitted via a streamlined modal, where relevant details such as publication date and reporting period can be specified.
Uploaded documents appear immediately in the company’s document section, improving efficiency and ensuring a consistent experience across the platform.

<img width="634" height="732" alt="Document_Upload" src="https://github.com/user-attachments/assets/681a9517-4109-49cc-96d6-3352c0da8517" />

## DALA-6371: Fix long loading time for large portfolios in the UI

The portfolio experience has been optimized for faster performance when managing large portfolios. Portfolios with many companies now use pagination, which reduces load times and improves responsiveness.

## DALA-6410: Introduce and Populate New Company Fields (API-only)

Added two new fields at the company level:
* **Fiscal year end:** Stores the date of the company’s latest available fiscal year end.
* **Reporting year shift:** Indicates whether the fiscal year is reported in the same year as the period, or in the previous year.
    * Value = 0: Fiscal year is reported as the end year (e.g., fiscal year end is DD.MM.2025, reporting period is 2025).
    * Value = -1: Fiscal year is reported as the previous year (e.g., fiscal year end is DD.MM.2025, reporting period is 2024).

Both fields are populated using the latest available Fiscal Year End information, otherwise left empty.


# Noteworthy API changes in v102.0

## Breaking API changes

As part of DALA-6410, all relevant endpoints in the Company Controller now support these new fields in their Request and Response bodies.

**Endpoints with additional fields in the Request body:**
- `PUT /companies/{companyId}`
- `PATCH /companies/{companyId}`
- `POST /companies`

**Endpoints with additional fields in the Response body:**
- `GET /companies/{companyId}`
- `PUT /companies/{companyId}`
- `PATCH /companies/{companyId}`
- `POST /companies`
- `GET /companies/{companyId}/info`

## Non-breaking API changes

As part of DALA-6294 and DALA-6295, several endpoints were implemented in the new Data Sourcing Service, distributed between Data Sourcing Controller and Request Controller:

* The Data Sourcing Controller contains all new endpoints pertaining to data sourcing objects. Many of them can only be used by Dataland admins, and we will not discuss those here in more detail. The endpoints that are not admin-only can be used by anyone with uploader rights and are listed below. The authorization logic of those endpoints is not final; it will be finalized once provider companies are properly supported on Dataland. For example, providers should only be able to query and patch data sourcings associated with their provider company.
  * `GET /data-sourcing/provider/{providerCompanyId}`: Retrieve the list of all stored data sourcings that are assigned to the provider company with the given company ID. In the endpoint response, some fields (such as the admin comment) are omitted.
  * `PATCH /data-sourcing/{dataSourcingId}/state`: Patch the state of a data sourcing object given by its ID.
  * `PATCH /data-sourcing/{dataSourcingId}/documents`: Patch the associated documents of a data sourcing object given by its ID.
  * `PATCH /data-sourcing/{dataSourcingId}/document-sourcing-attempt`: Patch the date of the next planned document sourcing attempt of a data sourcing object given by its ID.
* The Request Controller contains those endpoints which concern the new data requests. Its endpoints, in addition to a few admin-only ones, are as follows:
  * `POST /data-sourcing/requests/`: Used to create a data request of the new kind. Can be used by any registered Dataland user to make a request for themselves. Dataland admins can also use this to make requests in the name of other users.
  * `POST /data-sourcing/requests/bulk`: Used to create a bulk of data requests of the new kind at once. Same access rights as the previous endpoint.
  * `GET /data-sourcing/requests/{dataRequestId}`: Retrieve a data request of the new kind by its ID. Can be used by any registered user querying one of their own request IDs.
  * `GET /data-sourcing/requests/{dataRequestId}/history`: Retrieve a list of `StoredDataRequest` objects representing the history of the request with the given ID. Can be used by any registered user querying one of their own request IDs.


# Hotfixes associated with this release

* **Hotfix v102.1** [Release notes for v102.1](https://github.com/d-fine/DatalandInternal/wiki/Dataland-v102.1:-Release-Notes)
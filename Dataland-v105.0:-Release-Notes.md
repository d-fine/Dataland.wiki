## DALA-6456: Create endpoint to delete documents (API-only)

The platform now supports document deletion through a new endpoint in the Document Service. This improvement enables authorized users to remove outdated or incorrect documents directly from Dataland, simplifying document maintenance and enhancing overall data accuracy.

## DALA-6273: Introduce Accounting Service (API-only)

This ticket introduced a new service called Accounting Service. It serves to keep track of (manual) transactions of Dataland credits of a member company as well as their (automatically created) billed request. Most importantly, it can calculate the current credits balance of a member company.

## DALA-6470: Enable editing of document meta data through the Frontend

Document metadata can now be edited directly in the frontend, making it easier to keep information accurate and up to date. The uploader of the document will see an edit option in the document details and can adjust fields such as publication date and document type using a user-friendly form. Changes are saved immediately, streamlining metadata maintenance without relying on the API.

<img width="319" height="293" alt="The new modal to edit document details" src="https://github.com/user-attachments/assets/988ef441-a7b0-4e90-a6d8-b089e292adbc" />

## DALA-6594: Support Integration Partners

We added a new "GET /data/{framework}/latest"-endpoint to fetch data of the most recent available reporting period for a given company. This simplifies API-data retrieval for the most common use case of fetching the latest available data. A description on how to use the endpoint and portfolio endpoints was added to the wiki (https://github.com/d-fine/Dataland/wiki/Dataland-User-API:-Portfolio-Management-and-Data-Retrieval).


# Noteworthy API changes in v105.0

## Breaking API changes

The `GET /data-sourcing/provider/{providerCompanyId}` endpoint also returns the fields 'documentCollector' and 'dataExtractor'.

## Non-breaking API changes

The work on DALA-6456 added the DELETE /{documentId} endpoint to the Document Service. Additionally, DALA-6470 introduced a PUT /{documentId} endpoint which replaces the meta information of a document entirely. GET /data/{framework}/latest was introduced with DALA-6594.

The Accounting Service newly introduced on DALA-6273 can be reached under `/accounting`. It has a controller called Credits Controller with the following endpoints:
* `GET /credits/{companyId}/balance`: Query the current Dataland credits balance of a company on Dataland. Can be used by any user who has a role in that company, as well as by Dataland admins. The company does not have to be a Dataland member, but non-member companies will normally just always have a balance of `0.0`.
* `POST /credits/{companyId}/transaction`: Admin-only endpoint for posting a manual Dataland credits transaction (such as a yearly assignment of credits) to a company. The accredited amount can be both positive and negative and must be an integer multiple of `0.1`.


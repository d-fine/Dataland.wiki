## DALA-6783: Add Portfolio share button and dialog

Dataland members can now share their portfolios by clicking 'Share Portfolio' under the 'MY PORTFOLIOS' tab. Portfolios can be shared with any Dataland user, and access can be removed from the same dialog. A tag indicates when a portfolio is shared.

## DALA-6720: Add My Company tab

A new **My Company** tab has been added to improve navigation. When you are part of a company, this tab provides direct access to your company’s page, making it quicker and easier to find relevant information. The tab is only shown when applicable, keeping the interface clean and focused.

## DALA-6704: Make data export a post endpoint (API-only)

The former `GET /data/{framework}/export`-endpoint was changed to a `POST`-endpoint. This solves issues where users were unable to download huge portfolios because of technical limitations that `GET`-endpoints entail. When using the API, the download is now also a two step process in which the download is requested and the file can be downloaded using a new endpoint once it is available. This is to prevent long data preparation times timing out the connection and causing a failure in the download process.
The frontend was adapted accordingly and hides this new complexity; no visual changes were made.

## DALA-6851: Stop automatically accepting Datapoints when they get QA-Accepted

Do not set datapoints automatically to 'Accepted' based on the QA report verdict of a bot.

## DALA-6663: Fix Incorrect Timestamp Under MY DATA REQUESTS

A bug has been fixed where requests moved to _Processed_ did not receive an updated timestamp. Request state history now correctly reflects the time of each status change.

## DALA-6414: Introduce enhanced request controller

A new enhanced request controller has been introduced to improve request and data sourcing visibility. Request endpoints in this controller now return additional data sourcing fields, and the search functionality supports filtering by data sourcing state.

## DALA-5894: Replace PDF documentation by CSV documentation

The framework documentation has been updated to reduce maintenance effort and improve reliability. Instead of static PDF files, the documentation now points directly to the CSV framework definitions. The updated framework documentation can be found [here](https://github.com/d-fine/Dataland/wiki/Data-Framework-Documentation).

# Noteworthy API changes in v109.

## API-breaking changes

* **Data Export** is now a two step process.
  1. `/data/{framework}/export` is now `POST`-endpoint for requesting a downloadable file with the mandatory parameters being sent in the HTTP-body.
     A URL for querying the status of the data preparation process is returned.
  2. Once the data preparation process is finished, the file can be obtained by querying the new endpoint `...`.

* DALA-6414

Three endpoints are moved from the request controller to the enhanced-request controller. Most notably, the endpoint that returns requests by users is now available via `GET` `data-sourcing/enhanced-requests` and returns additional information about the data sourcing object attached to the request.
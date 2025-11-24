Any Dataland user can create and edit portfolios via the Dataland website dataland.com/portfolios and download the latest data for the associated companies. The same functionality is available via API using an API-key associated with the corresponding user account. Portfolios can be created and edited via the **User API** ([documentation](https://dataland.com/users/swagger-ui/index.html)). All changes made via API are also visible to the logged in user in the Dataland frontend.

In addition to portfolio creation, users can download the latest data for the companies in their portfolios according to a specified framework, allowing them to access up-to-date company data for analysis, reporting, or integration with other tools.

## Portfolio Structures

Portfolios on Dataland contain multiple companies and frameworks. They can be set to "monitored" if the user belongs to a company that is a Dataland member. Portfolios are identified by **portfolioId**s on Dataland while companies are associated with **companyId**s but can be also be identified with their corresponding **LEI or ISIN**. 

### Monitored frameworks
A portfolio can be set to "monitored" for a set of given frameworks. Once a portfolio is "monitored" data requests will be automatically triggered for the contained companies and associated frameworks depending on the expected publication date of new relevant reports.

Frameworks that can be monitored are:

- SFDR (Data Type Enum: sfdr)
- EU Taxonomy (which includes EU Taxonomy (Non-) Financials and Nuclear and Gas) (Data Type Enums: eutaxonomy-financials, eutaxonomy-non-financials, nuclear-and-gas)

If monitoring is activated for EU Taxonomy, requests are created depending on the associated sector of the given company. While financial companies in a monitored portfolio will trigger requests for EU Taxonomy Financials data, companies belonging to other sectors will trigger requests for EU Taxonomany Non-Financials data. If no sector is available requests will be created for both frameworks.

## Portfolio Management and Data Retrival

### 1. Retrieve existing portfolios

**Endpoint:** `GET /portfolios/` ([GET portfolios](https://test.dataland.com/users/swagger-ui/index.html#/portfolio-controller/getAllPortfoliosForCurrentUser))  

**Purpose:** All portfolios for the currently logged-in user are retrieved.

All currently existing portfolios and their corresponding ID (for further operations) can be fetched via this endpoint. The associated information is given, e. g.:

```json
[
  {
    "portfolioId": "1e63a842-1e65-43ed-b78a-5e7cec155c28",
    "portfolioName": "My Portfolio",
    "userId": "1e63a842-1e65-43ed-b78a-5e7cec155c28",
    "creationTimestamp": 1751291891271,
    "lastUpdateTimestamp": 1751291891271,
    "companyIds": [
      "c9710c7b-9cd6-446b-85b0-3773d2aceb48"
    ],
    "isMonitored": true,
    "monitoredFrameworks": [
      "sfdr"
    ]
  }
]
```
By using the portfolio ID, external developers may update an existing portfolio instead of creating a new one. This is important to avoid duplicate portfolios and to ensure that the portfolios always reflects the latest definitions and data selections from the integration partner’s application.

The replacePortfolio (`PUT /portfolios/{portfolioId}` ([PUT portfolios](https://test.dataland.com/users/swagger-ui/index.html#/portfolio-controller/replacePortfolio))) endpoint allows developers to completely replace an existing portfolio, including:

- Portfolio name
- Associated company IDs
- Monitoring settings
- Monitored frameworks

### 2. Creating a Monitored Portfolio

**Endpoint:**  `POST /portfolios/` ([POST portfolios](https://test.dataland.com/users/swagger-ui/index.html#/portfolio-controller/createPortfolio))

**Purpose:** Create a new portfolio and enable monitoring for selected frameworks.

**Access:** While any user on Dataland can create portfolios, the monitoring feature can only be used by users associated with Dataland member companies.

**Request Payload Example:**

```json
{
  "portfolioName": "My Portfolio",
  "companyIds": [
    "e716b566-c308-45c6-88be-b4d317a4fe93",
    "724c44b8-c3c1-4cc2-93f9-09945b39df6c",
    "bbfc5d81-0d28-4e8e-a357-ba4c0f1d4a4b",
    "f16a12ff-714c-4dd1-b141-eb8b0355c833",
    "f0125488-d080-43df-9ebe-d3bdb96d12f2"
  ],
  "isMonitored": true, // activate monitoring
  "monitoredFrameworks": [
   "sfdr", "eutaxonomy" // choose the frameworks to be monitored
  ]
}
```

Response Example:

```json
{
  "portfolioId": "6cfaf4d9-3db9-45f1-9568-fa70bb1d0822", // the ID of the created portfolio
  "portfolioName": "My Portfolio",
  "userId": "45be1c42-ed79-46f8-b34b-555ba70d8e9b",
  "creationTimestamp": 1763053632546,
  "lastUpdateTimestamp": 1763053632546,
  "companyIds": [
    "f16a12ff-714c-4dd1-b141-eb8b0355c833",
    "724c44b8-c3c1-4cc2-93f9-09945b39df6c",
    "e716b566-c308-45c6-88be-b4d317a4fe93",
    "f0125488-d080-43df-9ebe-d3bdb96d12f2",
    "bbfc5d81-0d28-4e8e-a357-ba4c0f1d4a4b"
  ],
  "isMonitored": true,
  "monitoredFrameworks": [
  "sfdr", "eutaxonomy"
  ]
}
```

### 3. Data Retrieval via the Dataland API

The **Data Retrieval** section explains how external integration partners can fetch the most up-to-date company data through the Dataland API.  
Each framework provides a dedicated **GET endpoint** that returns the latest avalable set of data for a given company.

All retrieval endpoints follow this pattern:
`GET /data/{framework}/latest?identifier={identifier}` on [Data API](https://test.dataland.com/api/swagger-ui/index.html#/).
The response contains the most recent data for the latest reporting period of the given company. Which reporting period that is, is also contained in the response.

Please note that data retrieval works on a per-company basis. In order to extract all data for a given portfolio, you need to loop over its companies via any identifier known to Dataland.

**Response Example**:

```json
{
  "companyId": "0cb28ab5-4d5f-4211-8ae2-bb47e18a6986",
  "reportingPeriod": "2024",
  "data": {
    "general": {
      "general": {
        "fiscalYearDeviation": {
          "value": "NoDeviation",
          "quality": "Incomplete",
          "comment": "synthesize virtual card",
          "dataSource": {
            "page": "952",
            "tagName": "partnerships",
            "fileName": "AnnualReport",
            "fileReference": "1902e40099c913ecf3715388cb2d9f7f84e6f02a19563db6930adb7b6cf22868",
            "publicationDate": null
          }
        },
        "fiscalYearEnd": {
          "value": "2024-08-11",
          "quality": "Reported",
          "comment": "back up redundant protocol",
          "dataSource": {
            "page": "630-879",
            "tagName": "blockchains",
            "fileName": "AnnualReport",
            "fileReference": "1902e40099c913ecf3715388cb2d9f7f84e6f02a19563db6930adb7b6cf22868",
            "publicationDate": null
          }
        }
      },
      "company": {
        "mainPcafSector": {
          "value": null,
          "quality": null,
          "comment": "back up auxiliary bus",
          "dataSource": {
            "page": "329",
            "tagName": "models",
            "fileName": "AnnualReport",
            "fileReference": "1902e40099c913ecf3715388cb2d9f7f84e6f02a19563db6930adb7b6cf22868",
            "publicationDate": null
          }
        },
        "companyExchangeStatus": null
      }
    },
    "companyValue": {
      "listedCompany": {
        "marketCapitalizationInEUR": {
          "value": 34463.87,
          "quality": "Incomplete",
          "comment": null,
          "dataSource": {
            "page": "975",
            "tagName": "methodologies",
            "fileName": "AnnualReport",
            "fileReference": "1902e40099c913ecf3715388cb2d9f7f84e6f02a19563db6930adb7b6cf22868",
            "publicationDate": null
          }
        },
        "bookValueOfDebtInEUR": {
          "value": 77750.29,
          "quality": null,
          "comment": "parse solid state sensor",
          "dataSource": null
        },
        "minoritiesInterestInEUR": {
          "value": null,
          "quality": "Incomplete",
          "comment": "override auxiliary program",
          "dataSource": {
            "page": "1011",
            "tagName": "initiatives",
            "fileName": "AnnualReport",
            "fileReference": "1902e40099c913ecf3715388cb2d9f7f84e6f02a19563db6930adb7b6cf22868",
            "publicationDate": null
          }
        }
      },
      "unlistedCompany": null
    },
    "environmental": {
      "greenhouseGasEmissions": "..."
    },
    "companyValueEstimation": "...",
    "environmentalEstimation": "..."
  }
}
```
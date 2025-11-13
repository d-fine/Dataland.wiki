External developers can access portfolio data on Dataland via the User API. This API allows you to create, update, monitor, and retrieve portfolio structures. Access is secured via API key authentication.

## API Access
Base URL: https://dataland.com/users/swagger-ui/index.html
Authentication: API key required in request headers.

### Portfolio Structures
Portfolios in Dataland are identified by unique IDs and can be associated with LEIs (Legal Entity Identifiers). The API supports creating new portfolios, applying monitoring, and retrieving the latest data.

### Typical Workflow
1. Creating a Portfolio
- Use POST /portfolios/ to create a new portfolio
- Payload: Portfolio data in JSON format, example:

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
  "isMonitored": true,
  "monitoredFrameworks": [
    "sfdr", 
    "eutaxonomy-financials",
    "eutaxonomy-non-financials",
    "nuclear-and-gas",
    "lksg",
    "pcaf"
    "vsme"
  ]
}

```
- Response: Portfolio object with its unique ID

```json
{
  "portfolioId": "6cfaf4d9-3db9-45f1-9568-fa70bb1d0822",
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
    "sfdr", 
    "eutaxonomy-financials",
    "eutaxonomy-non-financials",
    "nuclear-and-gas",
    "lksg",
    "pcaf"
    "vsme"
  ]
}
```

2. Apply Montoring
- Applying monitoring can either be achieved with the parameter "isMonitored" in POST /portfolios/ as shown above, or by using 
PATCH /portfolios{portfolioId}/monitoring
- Payload: Monitoring patch data
- Response: Updated portfolio object

3. Retrieve Latest Portfolio Data
- Use GET /portfolios/{portfolioId}/ to fetch the latest data for specific portfolio
- For enriched data, use GET /portfolios/{portfolioId}/enriched-portfolio
- For all portfolios of the current user, use GET /portfolios/

4. Download Data for QA or Analysis
- To get a segment of all portfolios, use GET /portfolios/all with optional chunkSize and chunkIndex query parameters
- To get portfolios for a specific user, GET /portfolios/users{userId}

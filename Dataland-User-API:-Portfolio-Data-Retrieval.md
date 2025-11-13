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
```json
- Response: Portfolio object with its unique ID

2. Apply Montoring
- Use PATCH /portfolios/{portfolioId}/monitoring
- Payload: Monitoring patch data
- Response: Updated portfolio object

3. Retrieve Latest Portfolio Data
- Use GET /portfolios/{portfolioId}/ to fetch the latest data for specific portfolio
- For enriched data, use GET /portfolios/{portfolioId}/enriched-portfolio
- For all portfolios of the current user, use GET /portfolios/

4. Download Data for QA or Analysis
- To get a segment of all portfolios, use GET /portfolios/all with optional chunkSize and chunkIndex query parameters
- To get portfolios for a specific user, GET /portfolios/users{userId}

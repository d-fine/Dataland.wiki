# Dataland User API – Portfolio Management

External developers can access portfolio data on Dataland via the **User API**. This API allows creating, updating, monitoring, and retrieving portfolio structures. Access is secured via **API key authentication**.

---

## Base Information

- **Base URL:** [https://dataland.com/users/swagger-ui/index.html](https://test.dataland.com/users/swagger-ui/index.html)  
- **Authentication:** API key required in request headers:  

Authorization: ApiKey <YOUR_API_KEY>


---

## Aspects

- All endpoints can be used by a member of a company **without uploader or admin rights**.  
- No raw datasets are downloaded; the API provides the **most up-to-date combined data** from datasets and data points.  
- **Target audience:** Developers of integration partners who want to manage portfolios on behalf of their customers.  

---

## Portfolio Structures

Portfolios are identified by **unique IDs** and can be associated with **LEIs (Legal Entity Identifiers)** or other common identifiers.  
Portfolios can contain multiple companies and can be monitored across frameworks.

**Monitored frameworks include:**  
`sfdr`, `eutaxonomy-financials`, `eutaxonomy-non-financials`, `nuclear-and-gas`, `lksg`, `pcaf`, `vsme`.

---

## Portfolio Updating & Creation

- **Check existing portfolios:** Retrieve portfolio names to verify if the client already has a portfolio for a given purpose.  
  - If yes: Use the **portfolio ID** and update via `PUT`.  
  - If no: Create a new portfolio using `POST`.  
- **Monitoring:** Ensure that monitoring is activated and set for the correct data type (`sfdr`, `eu taxonomy`, or both).  
- Portfolios can be created or updated using **LEIs or other common identifiers**.  

---

## Typical Workflow

### 1. Creating a Monitored Portfolio

**Endpoint:** `POST /portfolios/`  
**Purpose:** Create a new portfolio and enable monitoring for selected frameworks.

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
  "isMonitored": true,
  "monitoredFrameworks": [
    "sfdr",
    "eutaxonomy-financials",
    "eutaxonomy-non-financials",
    "nuclear-and-gas",
    "lksg",
    "pcaf",
    "vsme"
  ]
}
```

Response Example:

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
    "nuclear-and-gas",
    "lksg",
    "pcaf",
    "vsme"
  ]
}
```

2. Retrieving Portfolio Data

    Latest Portfolio Data: GET /portfolios/{portfolioId}/
    Returns the latest snapshot with all associated companies and monitoring data.

    Enriched Portfolio Data: GET /portfolios/{portfolioId}/enriched-portfolio
    Returns framework-specific insights such as ESG metrics or taxonomy scores.

    All Portfolios for the User: GET /portfolios/
    Lists all portfolios created by the authenticated user.

3. Updating a Portfolio

Endpoint: PUT /portfolios/{portfolioId}/
Purpose: Update portfolio details (name, companies, monitoring settings).

Example Request:

```json
{
  "portfolioName": "Updated Portfolio Name",
  "companyIds": [
    "f16a12ff-714c-4dd1-b141-eb8b0355c833",
    "724c44b8-c3c1-4cc2-93f9-09945b39df6c"
  ],
  "isMonitored": true,
  "monitoredFrameworks": ["sfdr", "eutaxonomy-financials"]
}
```

Response: Returns the updated portfolio object.
4. Best Practices

    Validate company IDs before adding them to a portfolio.

    Use enriched portfolio endpoints for monitoring frameworks to get the latest compliance metrics.

    Keep monitoring enabled for actively tracked portfolios.

    Respect API rate limits to avoid throttling.

5. Error Handling

    401 Unauthorized: API key missing or invalid.

    404 Not Found: Portfolio or company ID does not exist.

    400 Bad Request: Invalid request payload.

    429 Too Many Requests: Exceeded API rate limits. Retry after cooldown.

6. Recommended Workflow

    Check if a portfolio exists by name using GET /portfolios/.

    If exists, update portfolio via PUT /portfolios/{portfolioId}/.

    If not, create a new portfolio using POST /portfolios/.

    Ensure monitoring is active and configured for the correct framework(s).

    Retrieve portfolio data via GET /portfolios/{portfolioId}/ or /enriched-portfolio.

    Repeat updates or monitoring as required.
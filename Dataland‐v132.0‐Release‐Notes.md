# DALA-8164 Change Dataland Pricing on Platform
The new pricing model was updated on the Dataland Website. The annual membership fee is now 16000 EUR, new costs per credit are 160 EUR.
 
# DALA-8112 Store Proxy Suggestion Decisions
Portfolio owners can accept a proxy suggestion as a replacement of the proxied company, accept it as an addition to the portfolio, or reject it. Each decision is stored with the portfolio, retained when the portfolio is updated, and used to avoid showing the same proxy suggestion again. Owners can submit decisions through a new endpoint.
 
# DALA-8113 Backend proxy search flow with caching
Users can request proxy suggestions for all eligible companies in a portfolio through a new synchronous endpoint. Freshly cached suggestions are reused, while stale or missing results trigger new searches. Previously decided suggestions are excluded, but a different suggestion can still be shown for a company whose previous suggestion was rejected. Results are returned once processing is complete, with defined handling for timeouts and partial failures.
 
# DALA-7827 Automatic setting of FYE and Sector information
For creating data requests, some company information like the Fiscal Year End, the Sector and the Reporting Period Shift was entered manually. Now, this information is identified and populated using an LLM. Only if this process yields no results does a person need to enter the company data manually.
 
# DALA-7484 Host the Dataland MCP server at mcp.dataland.com (remote, OAuth-authenticated)
We deployed the new dataland mcp server at mcp.dataland.com. This allows users to query dataland directly form their coding agent or AI tool like Claude, ChatGpt or similar.
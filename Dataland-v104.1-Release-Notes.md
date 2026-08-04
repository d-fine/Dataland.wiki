## DALA-6614: Reparametrize the time window for request creation
We updated the logic for creating requests. Now request for a company will be created when the fiscal year end lies between one to six month in the past.

For example for a fiscal year end on 31 Dec 2025, requests will be created only if the batch runs between 01 Feb 2026 and 30 Jun 2026.
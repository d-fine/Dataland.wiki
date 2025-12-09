## DALA-6296: Modified validation and permission logic for api endpoints in Data-Sourcing Service

Several changes have been made to the access controls and output fields of the data sourcing service’s API endpoints. Some endpoints now have more restrictive permissions, while others have become more permissive. Additionally, output fields have been expanded to provide more comprehensive information. See below for specific details.

## DALA-6599: Represent in the frontend that a Company is a member of Dataland

Company user roles “Member” and “MemberAdmin” have been renamed to “Analyst” and “Admin”, while “Dataland Member” now exclusively refers to a company’s premium status. A new “Dataland Member” badge is displayed on the CompanyCockpitPage within the company information section, visible only to Dataland Admins and users with a role in that company.

## DALA-6585: Filter out non-sourceables in bulk data request endpoint

The bulk data request process has been improved to avoid creating unnecessary requests. When generating requests across companies, frameworks, and reporting periods, the system now also excludes cases where data sourcing has already been marked as non-sourceable. This ensures that bulk requests—and portfolio-based requests that rely on the same endpoint—focus only on actionable requests and avoid non-sourceable requests.

## DALA-6679: Request from actively monitored portfolios should only be created during the nightly batch job

The behavior of monitored portfolios has been adjusted to improve stability and avoid unintended request creation. Requests generated from actively monitored portfolios are now created exclusively during the nightly batch job, rather than immediately when a portfolio is edited or monitoring is enabled. This change ensures a smoother editing experience and prevents premature requests while users are still refining their portfolios.

## DALA-6401: Logic for Subsidiaries
Subsidiary companies (also known as daughter companies) often do not report data directly; instead, their data is included in consolidated group reports. To better reflect this, we have introduced a mapping table that allows a proxy company to be linked to a company that does not report data independently. This enhancement is a prerequisite for enabling users to choose whether they want to access reporting information for a proxy company when available, as well as to access and export this information.

Please note that proxy information for a company may vary across different reporting periods and frameworks. Validation ensures that conflicting proxy information for a company cannot be stored.

Admin users can access and manage proxy information via newly created GET, POST, PATCH, and DELETE endpoints in the dataland-backend, for example:  `GET /api/company-proxies/{proxyId}`.

## DALA-3716: Update Keycloak to v26
Keycloak has been upgraded from version 24.0.k5 to 26.4.6 to ensure we stay current with security patches, compatibility improvements, and ongoing vendor support.

# Noteworthy API changes in v106.0

## Non-breaking API changes

#### Data-sourcing service

All `GET` endpoints in the data-sourcing controller are now accessible to all Dataland users. However, for non-admin users, the `adminComment` and `associatedRequestIds` fields will appear as `null` (or as an empty list). The affected endpoints are:

- `GET /data-sourcing/{dataSourcingId}`
- `GET /data-sourcing`
- `GET /data-sourcing/{dataSourcingId}/history`
- `GET /data-sourcing/provider/{providerCompanyId}`

Changes to `PATCH` endpoints:
- **Users associated with the company designated as `documentCollector`** may now access the following PATCH endpoints, with certain restrictions:
  - `PATCH /data-sourcing/{dataSourcingId}/state` – Limited to changing the state to either `documentSourcingDone` or `NonSourceable`.
  - `PATCH /data-sourcing/{dataSourcingId}/documents`
  - `PATCH /data-sourcing/{dataSourcingId}/document-sourcing-attempt`

- **Users associated with the company designated as `dataExtractor`** have access to:
  - `PATCH /data-sourcing/{dataSourcingId}/state` – Limited to changing the state to `NonSourceable`.
## DALA-6191: Avoiding duplicate requests 
With this fix, Dataland can better detect whether a request from a user for a specific company, framework, and reporting period already exists — even if the request has been already been withdrawn or resolved.
This ensures that no unintended duplicates are created, especially when portfolio monitoring is running automatically in the background.

## DALA-3674: Update Dataland frontend to use PrimeVue 4

We updated our Component Library PrimeVue from version 3 to version 4. This introduced a change in our frontend styling, but the functionality of the Dataland webpage should have stayed the same more or less.

## DALA-6090: Data export: Column order (API-impact)
Previously, columns were inconsistently ordered. E.g., if entries had missing values, subsequent entries with complete data would have incorrectly positioned columns. Therefore we fixed inconsistent column ordering in portfolio and company exports when components have multiple properties (e.g., currency fields with value and currency columns) by adding ordered schemas to the specification service.
For this a new endpoint was introduced: GET/{frameworkSpecificationId}/resolved-schema, which returns the complete schema with all component structures resolved to their primitive types, including the correct column ordering for multi-property components like currencies. Additionally the export service was updated in order to make use of the schema definitions for the correct export:

<img width="729" height="52" alt="The new resolved-schema endpoint" src="https://github.com/user-attachments/assets/3156efa2-cd09-4f23-85d1-d893315ca0ad" />

Therefore data exports now have consistent logical column orderings regardless of data completeness in individual entries.

## DALA-6091: Make basic user info accessible by email to select users (API-only)

In Community Manager, there is a new controller, User Validation Controller, which currently has exactly one endpoint: **POST /user-validation/email**; see the first screenshot. The endpoint accepts an email address in the form of a one-field request body, and on success, it returns basic information on the Dataland user registered under that email address, namely their Dataland user ID, first and last name together with the passed email address; see the second screenshot. Only Dataland admins and users who are owner or member admin of at least one company on Dataland can use this endpoint.

<div align="center">
<img width="1199" height="146" alt="POST /user-validation/email endpoint" src="https://github.com/user-attachments/assets/1c2ea4e7-cd7a-4ea7-affd-8d246b6f8439" />

<img width="663" height="444" alt="Output of the new endpoint" src="https://github.com/user-attachments/assets/38b322b2-71c8-4484-a359-8d389b1eea90" />
</div>

## DALA-6134: Return basic user info in /company-role-assignments endpoint (API-only)

The GET /company-role-assignments endpoint of our Community Manager, which allows for a filtered search for company role assignments, has been modified to return so-called extended company role assignments; see the first screenshot. In addition to the usual information from a company role assignment (namely, Dataland company ID, Dataland user ID and role of the user in the company), these also contain the first and last name as well as the email address of the user; see the second screenshot.

<div align="center">
<img width="1124" height="75" alt="GET /company-role-assignments endpoint" src="https://github.com/user-attachments/assets/2bb7df2c-45d8-4568-8f2d-f873e39eabe9" />

<img width="779" height="460" alt="Output of the modified endpoint" src="https://github.com/user-attachments/assets/d1435630-f605-4df1-b8ff-bef812cb1fa7" />
</div>

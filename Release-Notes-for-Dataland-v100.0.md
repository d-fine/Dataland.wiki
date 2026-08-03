## DALA-6141: Add and remove Users to Company Users Page

We have extended the company users page to allow company owners and administrators to fully manage their company’s users.
With this enhancement, company owners and admins can now:

* Add new users directly to their company.
* Remove existing users from their company.
* Change a user’s role (e.g., between Admins and Members).

This improvement makes user and role management within Dataland more flexible and self-service for company owners and admins.
They can now add or remove users using dedicated buttons on the users page, and adjust roles via a new menu option.
<img width="1332" height="312" alt="Screenshot of the new company roles card for the Admins role" src="https://github.com/user-attachments/assets/0eab5f9e-2fba-4e0f-aa40-595b646731b8" />

## DALA-6147: Make the header tabs always visible

The navigation experience has been improved by keeping the top-level tabs (such as Companies and Portfolios) consistently visible across all pages, including company details and other subviews. This change removes the back button and provides direct access to navigation options at all times, ensuring a smoother and more intuitive browsing experience. The Portfolios tab has also been repositioned as the primary entry point and is now the default view after login.

## DALA-6179: Remember selected portfolio when navigating away from the portfolio overview page

The portfolio experience has been enhanced to provide smoother and more consistent navigation. The previously selected portfolio now remains active when navigating away from the portfolio view (e.g., by opening a company, editing portfolio monitoring, or editing the portfolio itself) and then returning. The last selected portfolio is remembered during the current browser session, preventing automatic reset to the first portfolio in the list. This update reduces unnecessary navigation steps and streamlines the user experience when managing portfolios.

## DALA-6146: Use listbox for portfolio selection

The portfolio selection experience has been improved. Instead of using a multiselect dropdown, a listbox is now available when adding a company to portfolios. This change makes selection clearer and more efficient, enhancing overall usability.

<img width="386" height="348" alt="The new listbox portfolio selection" src="https://github.com/user-attachments/assets/dbdfe8b1-40c1-49bf-80a5-1bced6dda8d4" />

## DALA-5353: Search all requests by company search string and reporting periods (API-impact)

The Community Manager endpoints `GET /requests` and `GET /numberOfRequests` to search for and, respectively, get the number of data requests based on filter parameters were modified to allow filtering by a company search string (which can be part of the company name or of any not Dataland-specific company identifier such as LEI or ISIN) and by multiple reporting periods.

Please note that as before, only Dataland admins and company owners restricting the search by the Dataland company ID of one of their owned companies (to be specified in the JSON field `datalandCompanyId`, not `companySearchString`, of the request body) can use this endpoint.

Additionally, the ticket involved some frontend changes (namely, the inclusion of an input field for the company search string and of a multi-select dropdown for the reporting periods) on the "All Data Requests" tab page, which is accessible only to logged-in Dataland admins.

# Noteworthy API changes in v100.0

## API-breaking changes

* **DALA-5353**: In addition to the new request body JSON field `companySearchString: string`, the inclusion of which alone would not be API-breaking, the aforementioned endpoints `GET /community/requests` and `GET /community/numberOfRequests` lost their request body field `reportingPeriod: string`, which got replaced by `reportingPeriods: string[]`. Hence, if you wish to filter by a single reporting period, please use something like `"reportingPeriods": ["2024"]` instead of `"reportingPeriod": "2024"` in the JSON request body henceforth.
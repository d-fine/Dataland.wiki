## DALA-6781: Create backend endpoints for portfolio sharing

The foundation for portfolio sharing has been introduced on the backend. Portfolio creators can now share portfolios with specific users and manage access programmatically, with shared portfolios prepared to appear in a dedicated **Shared Portfolios** view. The functionality of this ticket is limited to backend support only, and no changes are visible in the frontend yet.

## DALA-6782: Create Shared Portfolios tab

Portfolios shared with you now appear in a dedicated Shared Portfolios tab, which is visible once at least one portfolio has been shared. Shared portfolios are read-only, ensuring clear ownership, and can be removed from your overview whenever they are no longer needed.

<img width="631" height="170" alt="Overview of new Shared Portfolios tab" src="https://github.com/user-attachments/assets/ec09696d-3db8-4b6b-8eef-6ca8d01b722e" />

## DALA-6810: Make Dataland Credits visible for Members

If a company is a Dataland Member, all its users can now view the available credits.

## DALA-6773: Allow Admin to edit portfolios and portfolio monitoring of member portfolios

Admins can now edit member portfolios and update their monitoring settings, improving flexibility in portfolio management.

## DALA-6672: Eu-Taxonomy Nuclear And Gas will be ignored by the Accounting Service

Requests for the Eu-Taxonomy Nuclear And Gas framework will be ignored by the accounting service. Therefore no bills will be created by those requests.

## DALA-6671: Automatically delete bills in accounting service when a request is withdrawn

A company is now no longer billed for a request when that request is set from status `Processing` or `Processed` to status `Withdrawn` by a Dataland Admin.

## DALA-6172: Make 2025 a selectable reporting period in single requests 

As 2025 has come to an end, users may now select it as a reporting period for single requests. 

## DALA-6760: Link services in the footer

The data sourcing service, the accounting service and the specification service are now linked in the footer of Dataland, giving users quicker access to important resources and improving overall transparency.

# Noteworthy API changes in v108.

## DALA-6781

Portfolios now contain a field `sharedUserIds`, which contains the user IDs of all users with whom the portfolio is shared. Therefore, many API-endpoints involving portfolios now include this new field.


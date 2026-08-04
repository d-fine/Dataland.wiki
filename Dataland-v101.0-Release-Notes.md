## DALA-4288: User suggestion frontend implementation

On the **Add Users** modal, it is now possible not only to search for users by entering their exact email address, but also to select from a **suggested users list**.  

The suggestions are based on email suffixes associated with the company. This makes it easier to discover and add the right colleagues without needing to know their full email address.

* The new **Suggested Users list** appears directly below the email input field.  
* Suggested users are displayed with the same formatting as users found through exact email search (initials icon, name, email address).  
* Users can be moved to the **Selected Users** list on the right by clicking **Select**, and removed again with **Remove**.  
* A "Selected" badge indicates when a suggested user has already been chosen.

### Before  
_No suggestions were shown – users had to be found by entering their exact email address._  

### After  
_Suggested users are now displayed under the email input field and can be selected directly._  

<img width="1225" height="654" alt="Image of the new user suggestion modal" src="https://github.com/user-attachments/assets/3f50e010-49e2-4e2f-9df5-df6cf7489a2c" />

## DALA-6324: Add estimated fields to PCAF
The PCAF data model now supports estimated values for all eight existing numerical datapoints. Each field has a new estimated counterpart, organized under the categories _Company Value Estimation_ and _Environmental Estimation_. Estimated fields use the same specifications as their exact versions but feature aliases prefixed with ESTIMATED_ and tooltips starting with “Estimation of …”. This enhancement offers data providers 
and users greater transparency and flexibility. Additionally in the PCAF sector list, _Utilities_ has been added as an option and _Machinery_ removed.

## DALA-6221: Add backend functionality for user suggestions (API-only)

`CompanyInformation` and `CompanyInformationPatch` objects in our Datasets service (also known as "Backend") now have an additional field, `associatedSubdomains`, of type `string[]`. Under this field, Dataland admins can manually store company-specific parts of email addresses. For example, if a typical company email address looks like `"firstname.lastname@mycompany.com"`, the stored associated subdomain would be `"mycompany"`. Users who are not Dataland admins will not be able to modify the subdomains of any company on Dataland.

Additionally, the User Validation Controller inside our Community Manager was reworked as follows:
* Its name was changed to Email Address Controller.
* Its previously only endpoint, originally `POST /user-validation/email`, was changed to `POST /emails/validation`. Please note that this is an API-breaking change. The functionality of the endpoint itself was not changed.
* It got a new endpoint, `GET /emails/{companyId}/recommended-users`. For a given Dataland company ID, it returns a list of all registered Dataland users whose email address contains, between the symbols `'@'` on the left and `'.'` on the right, one of the subdomains associated with that company. Please note that subdomains themselves may contain the `'.'` character, so in case of an email address like `"firstname.lastname@hr.mycompany.com"`, one can store the matching subdomain `"hr.mycompany"`. Only Dataland admins and company owners or member admins querying the Dataland ID of a company where they have that role can use this endpoint.

## DALA-6330: Header tabs flicker on /companies page

Resolved an issue on the Companies page where scrolling would automatically jump back up, causing the header tabs to flicker. Scrolling behavior is now smooth and consistent with other tabs.

## DALA-6340: Small fixes with respect to request overview page

The following fixes were applied to the "All Data Requests" overview frontend page (which is only accessible to Dataland admins):
* The "Filter Requests" button is now right-justified again (as it was before).
* 2025 was added as a selectable reporting period to the corresponding dropdown.

<img width="900" height="200" alt="New changes to request overview page" src="https://github.com/user-attachments/assets/0ae8f1b6-af69-445f-b120-2943b8b5608e" />

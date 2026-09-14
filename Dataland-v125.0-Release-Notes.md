## DALA-6901: Display nonsourceability in the frontend

We have updated the frontend to clearly indicate non-sourceable reporting periods across multiple views. On the Portfolio page, these periods now appear struck-through under their respective frameworks, complete with a tooltip explaining their status. When viewing the Company Overview, each framework summary now displays a total count of any non-sourceable periods present. Additionally, the Dataset and Framework view pages feature a new banner that explicitly lists the non-sourceable reporting periods for the selected company and framework.

## DALA-7427: Make preapproval config editable through REST API

Reviewers now have the ability to adjust automatic approval settings directly through the API. This configuration update allows users to easily toggle automatic approvals on or off and fine-tune the specific thresholds that determine when a data change is significant enough to require additional manual review. This is another great step forwards towards optimizing and automating the review process for datasets, ensuring high quality standards and faster delivery for our customers. 

## DALA-4941: Filter for reporting period in company search

We have introduced a new reporting period filter on the Companies tab within Dataland. Users can now refine their company searches by seamlessly combining sector, framework, and reporting period criteria, providing significantly more flexibility and precision when browsing the database.

## DALA-4405: Remove document metadata from framework data models

To streamline our backend data models, document metadata such as file names and publication dates are no longer stored within individual datapoints. Instead, this information is now centrally managed within the document manager and is dynamically attached to the data only when it is displayed in the interface.
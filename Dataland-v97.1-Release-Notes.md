## DALA-6191: Avoiding duplicate requests 
With this fix, Dataland can better detect whether a request from a user for a specific company, framework, and reporting period already exists — even if the request has been already been withdrawn or resolved.
This ensures that no unintended duplicates are created, especially when portfolio monitoring is running automatically in the background.

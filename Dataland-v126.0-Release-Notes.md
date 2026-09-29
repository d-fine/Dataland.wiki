## DALA-7738: Allow comma-separated page numbers in data source page field
Data sources can now reference multiple pages or page ranges in a single page field. This is useful when the relevant information is spread across several pages of the same document. In addition to single pages such as 4 and page ranges such as 5-7, comma-separated lists such as 4, 112 or 4, 5-7 are now supported.

## DALA-7550: Remove Legacy Community-Manager Data Request
Everything related to our legacy data request system has been removed from the codebase. With that, both the frontend of dataland and our api suite has been simplified. For our users, Dataland has just become simpler, clearer, and easier to understand and use. 

## DALA-7741: Add Non-Sourceability to the data export
Company and portfolio exports now include an “Availability” column. It indicates whether a data dimension is “available” or “non-sourceable”. Non-sourceable data dimensions are now included in the export with their company information and reporting period, while the framework-specific data fields remain empty. Data dimensions without data or a non-sourceable status continue to be omitted.

## DALA-7696:  Fix non-sourceability filtering without data type
The `/metadata/nonSourceable` endpoint now correctly returns entries matching the other filters when no `dataType` is provided. Filtering by an explicitly specified `dataType` continues to work as before, and omitting all filters still returns all entries.

## DALA-7821 Modify the portfolio data structure
We updated our data schemas for portfolios, adding a new field to store proxy mappings a user has set. This is the ground work to later build the proxy feature into the portfolios.
## DALA-6942: Support filtering by priority on QA page

The QA Overview page has been enhanced with an additional filter for priority. Most filters are now accessible directly via the table headers for more intuitive use. Furthermore, many columns on the page can now be sorted. 

## DALA-7101: Change data sourcing priority coloring

We have updated the color scheme for data sourcing priorities to match the existing request priority colors.

## DALA-7064: View dataset without starting a review

It is now possible to inspect an uploaded dataset in Dataland without automatically starting the review process. Once a review has been started for a dataset, the user will be redirected straight to the corresponding review page.

## DALA-6983: EU Taxonomy Non-Financials (2026/73)

The EU Taxonomy Non-Financials framework based on the 2026/73 delegated regulation is now available on Dataland. Data for this framework can be uploaded (only via API), viewed, and exported similarly to the existing EU Taxonomy frameworks.

## DALA-6854: Implement review overview for data set reviews

We have introduced a new page that lets team members review and correct individual data points from uploaded datasets directly in Dataland. They can compare different values, choose which one to keep, and see who is responsible for the dataset under review, speeding up and simplifying the review process.

## DALA-7015: Setting the QA-Status of a formerly accepted dataset to rejected does not work as intended

We fixed a bug that caused inconsistencies when rejecting a formally accepted dataset: The number of available datasets shown on the company page did not match the actually available data. All inconsistencies have been cleaned up manually.
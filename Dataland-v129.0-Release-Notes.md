## DALA-7871 Update and adjust PCAF framework
Update the PCAF Framework - we added new mappings from SFDR into PCAF and did the ground work for new calculation rules in the next sprint. Additionaly Company Value was renamed to Financial to match the SFDR framework.

## DALA-7921 Implement edit data point for activity lists
We added a new edit modal in edit mode on the dataset page. This allows QARG reviewers to edit complex datapoints (like activity datapoints) directly in on the platform making reviews better/easier.

## DALA-7858 Allow the QARG reviewer to provide the reason for choosing provider on a QA-Rejected datapoint
QARG reviewers can now supply a comment on their decision for which datapoint to select for a given kpi in all cases. This data will be used to improve the DALAI bot.

## DALA-7909 Create proxy entry with AI
We implemented a new service as part of Dataland that will later be used to suggest proxies for companies in the portfolios. As part of the two tickets we added the scaffolding for the new service and built a mvp for making suggestions based on a give company id.

## DALA-7704 Add PCAF to portfolio download
The PCAF framework now replaces the column of Nuclear and Gas in the Portfolio overview and we added the possibility to select PCAF in the portfolio download dialog.

## National economic and greenhouse gas data now available on Dataland
We have implemented an annual process for uploading national economic and greenhouse gas data for the preceding year to public entities representing each country. Data for 2023, 2024 and 2025 is already available on Dataland.
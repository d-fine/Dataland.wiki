## DALA-7339: Do not open old framework request if new framework data is live

Since the introduction of the new EU taxonomy frameworks, requests for the old frameworks could be created via portfolio monitoring even if there was already data available for the new framework versions. With this story, we fixed this issue and no longer automatically create requests for old framework data if new framework data is already live.
It is still possible to create requests manually if needed.

## DALA-7241: Automatic Preapproval Quality Guardrails 
We are continuously refining our quality assurance processes to ensure you can make decisions with confidence. With this update, our system now automatically flags newly uploaded datapoints that show significant deviations from the previous year's data.

These flagged datapoints are then double-checked during our review process. This extra layer of protection ensures that the data you pull from Dataland remains accurate, reliable, and held to the highest standards.
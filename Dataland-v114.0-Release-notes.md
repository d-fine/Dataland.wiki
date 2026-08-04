## DALA-6922: Implement judge modal for data set reviews

As part of our new quality assurance workflow, the Judge Modal introduces a more seamless, customizable review process for updated datasets. Reviewers can now compare original data against AI-generated corrections and, if necessary, create fully custom datapoints.


## DALA-6875: Add finishing and aborting logic to dataset review entity

We have implemented the business logic for completing dataset reviews directly in Dataland. Reviewers can now either reject an entire dataset and thereby finish the pending review, or complete the review with acceptance. To finish with acceptance, every datapoint in the dataset must be explicitly judged by the reviewer.
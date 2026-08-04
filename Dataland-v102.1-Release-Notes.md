## DALA-6467: Custom Datapoints in PCAF get a 'provider' attribute when validating

We fixed a bug that in some cases introduced an invalid field data belonging to a PCAF data set. As a consequence, some PCAF data sets could not be fetched and the frontend showed no availble data sets, even if the data was there. With the fix, all PCAF data can be retrieved again.
Creating a data quality result 

Quality assurance can be performed for data sets in `QaStatus` `Accepted` or `Pending`.
1. Datasets for which Quality Assurance is outstanding can be identified by using the `GET /datasets` endpoint of the [Dataland QA API](https://dataland.com/qa/swagger-ui/index.html#/). `Reviewer` rights are required to access these.
1. An overview of datasets that are already accepted can be accessed through the `GET /metadata` endpoint of the [Dataset API](https://dataland.com/qa/swagger-ui/index.html#/qa-controller/getUnreviewedDatasetsIds)
1. For datasets in both, `Pending` and `Accepted` status, the [`Get /datasets/{dataId}`](https://dataland.com/api/swagger-ui/index.html#/meta-data-controller/getDataMetaInfo) enpoint can be used to identify the `DataTypeEnum` of the dataset which can e.g. be `sfdr`.
1. A dataset can be retrieved with the corresponding `GET` endpoint for its framework.
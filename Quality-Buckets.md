When setting the quality of a data point, the following options currently exist:

* Audited
* Reported
* Estimated
* Incomplete
* No Data Found

Furthermore, a data point may be left blank alltogether. The meaning of the different quality buckets is summarized in the table below:

| Quality Bucket | Meaning |
|---|---|
| Audited | Data point was found in the supporting document which was reviewed by an auditor |
| Reported | Data point was found in the supporting document |
| Incomplete | Data point was found but relevant parts are missing |
| Estimated | Data point was not found but estimated by the uploader |
| No Data Found | Data point was searched for but not found |
| Data Point is null | Data point was not searched for or is not relevant |

# Uploader decision tree

The decision tree for the data uploader is shown below:
 
![QualityBucketWorkflow](https://github.com/user-attachments/assets/b6f26ac0-139e-4ac2-a9ba-df3f9bfc1c51)

## Examples and further comments
> [!NOTE]
> This section is currently a work in progress and it's contents will change in the future

To make the meaning of the different quality buckets clearer, the following table contains example datapoins and further details.

| Quality Bucket | Dataset  | Example Datapoint | Comment |
|---|---|---|---|
| Audited        | [adidas AG](https://dataland.com/companies/b74fe176-8886-4127-aa88-a45a32c386ac/frameworks/eutaxonomy-non-financials)                   | Total Amount                | The value can be found in the provided Annual Report. The consolidated Financial statements have been audited by KPMG, the report is included in the Annual Report.                                                                                                                                                                                                                                                                                            |
| Reported       | [COMCAST CORPORATION](https://dataland.com/companies/f2218490-be2c-4f1e-8cbf-a1fc48d1e8cf/frameworks/sfdr)                              | Carbon Reduction Initiative | The company itself reports the existence of the initiative, but the report was not audited                                                                                                                                                                                                                                                                                                                                                                   |
| Incomplete     | [(i) CONTINENTAL RESOURCES, INC.](https://dataland.com/companies/1425d394-57cb-4f88-ad55-b8a5beed7d7e/frameworks/sfdr/f8c6ab6f-ce69-49cd-9c6a-33e03323351c) <br> [(ii) CARNIVAL CORPORATION.](https://dataland.com/companies/485eb70a-0938-4225-803f-483d0fc8a2c0/frameworks/sfdr/02c8e6ad-c17e-4fff-a7c7-16f892e317cc)                                                                                                                                         |  (i) Carbon Reduction Initiative<br>(ii) Supplier Code Of Conduct                           | For policies:<br> (i) When the topic of a policy is mentioned, but no specific policy is mentioned or provided, we consider this as Incomplete with no value (neither yes nor no) This is also reflected in the comment.<br> (ii) When a policy is mentioned, but the text of the policy itself is currently not available (on Dataland), this is considered as Data Quality Incomplete with value 'yes'. <br> (iii) When a value is given but not in enough detail. For example when it is not clear whether the Rate of Accidents is per 200,000 or per 1 million hours worked. <br>For "collective" datapoints (e.g. EU Taxonomy activities):<br> (iv)  some values are provided, others are not.                                                                                                                                                                                                        |
| Estimated      | [KfW](https://dataland.com/companies/0a9f1d07-162d-4152-93fc-f31826452d8e/frameworks/sfdr)                                                                                                                                        | Non-Renewable Energy Consumption Other | When a value is not explicitly stated but can be derived from provided information (e.g., non-renewable energy consumption = total energy consumption * [1 - renewable energy consumption percentage], currency or unit conversions, etc.).  <br> In the example, no energy source is provided for District heating, so it is a reasonable assumption that it is non-renewable.                                                                                                               |
| No Data Found  | [CARNIVAL CORPORATION.](https://dataland.com/companies/485eb70a-0938-4225-803f-483d0fc8a2c0/frameworks/sfdr/02c8e6ad-c17e-4fff-a7c7-16f892e317cc)                                                                                                                                        |   Human Rights Legal Proceedings                          | Finding the data was attempted but not successful.|


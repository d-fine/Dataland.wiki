## Overview
There are various quality buckets available for a data point.
Alternatively, a data point may be left entirely blank, meaning no value or quality information is provided. The meaning of the different quality categories is summarized in the table below:

| Quality Bucket | Meaning |
|---|---|
| Reported | Data point was found in the supporting document |
| Incomplete | Data point was partially found but relevant parts are missing |
| No Data Found | Data point was searched for but not found |
| Data Point is null | Data point was not searched for or is not relevant |

## Decision Tree

<img width="1011" height="831" alt="quality_bucket" src="https://github.com/user-attachments/assets/be2d2c2a-6bae-46b0-affb-ab55e176bc53" />

## FAQ

### Q1: What is helpful information about unavailability?  
**A1:** Any information given in the documents which explains why the value could not be determined. This could be:  
- A statement from the company explaining why they did not report a value for the field in question.  
- Information on the topic of the field that provides some insights, even if it is insufficient to determine a specific value.  
*(See example 3)*  

---

### Q2: When is a value ambiguous?  
**A2:** A value can be ambiguous for three main reasons:
1. From the information available, it is unclear if the value fits the definition of the field precisely.  
2. There are two or more conflicting values derived from the document. For numerical values, conflicting means that the values are deviating more than just because of rounding.
3. There is an incompleteness of information—some necessary information to confirm the value with certainty is missing from the documents.
*(See examples 4 and 5)* 

---

### Q3: How could an explanation of ambiguity look like?  
**A3:** After identifying the reason for the ambiguity, the explanation should include the following:  
1. Why is the value assessed to potentially not fit the definition of the field precisely?  
2. What are the conflicting values, and on what grounds was one of them chosen?  
3. Which necessary information is missing?  
*(See examples 4 and 5)* 

---

### Q4: When is an explanatory comment for unambiguous values helpful?  
**A4:** Not all data points with unambiguous values need a comment. However, in the following cases, a comment is helpful (1) or required (2):  
1. If the field is a qualitative field (usually the values here are “Yes” or “No”), an explanation on how the verdict was reached is usually enriching. If the field is a quantitative field and the value is explicitly stated in the document, in case it is found in a larger table it can still be helpful to denote in the comment in which column/row it can be found. *(See example 4 and 5)* 
2. If the field is a quantitative field and its value is the result of a calculation or (currency) conversion applied by the data collector, all applied operations need to be mentioned in the comment (including exchange rates and their date, if applicable). *(See examples 7 and 8)*


## Examples

### 1. **[Taunus-Sparkasse 2024](https://dataland.com/companies/506da65b-5f74-45c7-b294-f096442ac413/frameworks/eutaxonomy-financials)**  
**Datapoint**:  
_Insurance/Reinsurance – All Fields_

**Quality:**  
_null_

**Explanation:**  
_Data points are left empty._

**Image:**

<img width="821" height="166" alt="grafik" src="https://github.com/user-attachments/assets/7f088231-42d0-4178-9beb-a060432a638f" />

---

### 2. **[Mercedes Benz Group AG 2024](https://dataland.com/companies/ca4db94b-8b41-4899-9e44-bb4ee1c66318/frameworks/sfdr)**  
**Datapoint**:  
_Scope 4 GHG Emissions_

**Quality:**  
_NoDataFound_

**Explanation:**  
_The field was looked for, but no value or helpful information about unavailability was found._

**Image:**

<img width="781" height="57" alt="grafik" src="https://github.com/user-attachments/assets/b9b7a610-7b00-4cbd-9811-29489e64b82a" />

---

### 3. **[STMICROELECTRONICS N.V. 2024](https://dataland.com/companies/1b6c4af9-d146-48c1-8ea6-722690e59b36/frameworks/sfdr)**  
**Datapoint**:  
_ISO 14001 Certificate_

**Quality:**  
_Incomplete_

**Explanation:**  
_The company’s Annual Report provides a table listing sites and indicating which are ISO14001-certified. Since most, but not all sites are certified, the field cannot be filled with ‘Yes’ or ‘No’. Instead, the page with the table is provided and helpful information about unavailability is included in the comment._

**Image:**

<img width="1497" height="316" alt="grafik" src="https://github.com/user-attachments/assets/108a7463-02b5-4127-b994-51d7b794f3d1" />

---

### 4. **[AMPHENOL CORPORATION 2024](https://dataland.com/companies/0cc45eb1-e276-4aed-9da4-59a5ea474b35/frameworks/sfdr)**  
**Datapoint**:  
_Scope 3 Upstream GHG Emissions_

**Quality:**  
_Incomplete_

**Explanation:**  
_The field asks for the total amount of Scope 3 upstream GHG emissions (categories 1-8). The company’s report, however, does not distinguish between Categories 4 and 9. As a result, the total upstream emissions value is ambiguous and cannot reliably fit the definition. The comment contains an explanation of the ambiguity._

**Image:**

<img width="1473" height="415" alt="grafik" src="https://github.com/user-attachments/assets/7da28d32-b5e4-418a-9e1c-e72e3b249734" />

---

### 5. **[Daimler Truck Holding AG 2024](https://dataland.com/companies/9081abb0-094f-41fa-b6ee-b7a47e3fe390/frameworks/eutaxonomy-non-financials)**  
**Datapoint**:  
_Substantial Contribution to Climate Change Mitigation In Percent - Aligned_

**Quality:**  
_Incomplete_

**Explanation:**  
_Two conflicting values exist for this field, depending on which cells of the reporting table are used. One value (100%) comes from the cell marked in pink from the “Climate Change Mitigation” column, while another value (1.5%) results from summing aligned activities (see yellow-marked cells). The inconsistency suggests the latter value (1.5%) is correct, as the former is relative to the total aligned share of revenue. The comment explains the ambiguity in detail._

**Image:**

<img width="1479" height="372" alt="grafik" src="https://github.com/user-attachments/assets/acfccbd6-5002-4519-a844-fcca0734cc1d" />

<img width="706" height="354" alt="grafik" src="https://github.com/user-attachments/assets/b40eedfa-56fc-43bb-a172-a0b7db703c8f" />

---

### 6. **[VOLKSWAGEN AKTIENGESELLSCHAFT 2024](https://dataland.com/companies/2dae3e2d-3eb9-4f0d-84ab-ad740cd8a439/frameworks/sfdr)**  
**Datapoint**:  
_Scope 1 and 2 GHG Emissions Location-Based_

**Quality:**  
_Reported_

**Explanation:**  
_The value was not directly stated but calculated by summing related fields explicitly outlined in the document. The result is unambiguous but accompanied by an explanatory comment to clarify the calculation._

**Image:**

<img width="1487" height="369" alt="grafik" src="https://github.com/user-attachments/assets/37c82207-f706-4b5d-b6d1-d2d82e885da8" />


---

### 7. **[DEUTSCHE TELEKOM AG 2024](https://dataland.com/companies/2e807990-9056-4db4-9d95-2e6b2f39f88f/frameworks/sfdr)**  
**Datapoint**:  
_Carbon Reduction Initiatives_

**Quality:**  
_Reported_

**Explanation:**  
_The field explicitly specifies Carbon Reduction Initiatives aligned with the Paris Agreement. The company lists several initiatives in its Annual Report to achieve climate neutrality by 2040. This information is summarized in the explanatory comment._

**Image:**

<img width="1483" height="405" alt="grafik" src="https://github.com/user-attachments/assets/89fec1b4-bb7c-4a26-b6c8-57fc8c057a0e" />

---

### 8. **[Daimler Truck Holding AG 2024](https://dataland.com/companies/9081abb0-094f-41fa-b6ee-b7a47e3fe390/frameworks/eutaxonomy-non-financials)**  
**Datapoint**:  
_Revenue - Aligned Share - Absolute Share_

**Quality:**  
_Reported_

**Explanation:**  
_The value is explicitly stated in the reporting table. An explanatory comment is included to guide users to find the value, though the comment could be omitted as it does not add explanatory information about the value itself._

**Image:**

<img width="844" height="340" alt="grafik" src="https://github.com/user-attachments/assets/d4f2e30c-e601-4807-b828-68e56ed4df59" />

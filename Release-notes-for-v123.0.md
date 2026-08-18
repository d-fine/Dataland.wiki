## DALA-6987: EU Taxonomy mapping of activities from old to new non-financial framework
We mapped the aligned and non-aligned activities list of the old financial framework into the eligible or aligned activities list of the new non-financial framework.

## DALA-7363: Add Nuclear and Gas Data Points to the EU Taxonomy Non-Financials (2026/73) Framework
The EU Taxonomy (2026 regulation) framework now includes dedicated figures showing how much of a company's revenue and capital expenditure is eligible or aligned for nuclear and fossil gas energy activities. These values are calculated automatically from existing reported data and do not need to be entered manually. This gives users clear insights into how much of a company's revenue is eligible or aligned for nuclear and fossil gas energy activities, in line with the EU's climate delegated act. 

## DALA-7221: Fix: cannot set datapoint value to 0 in edit mode
We fixed an issue in edit mode where entries with a value of '0' could not be saved correctly.

## DALA-7691 Data-Availability check returns error on empty list input after refactoring
We fixed a bug that interrupted the scheduled portfolio bulk-data-request (scheduled data requests were not added).

## DALA-7482 Support for Calculated Fields - Mapping into Old Framework
The new 2026 EU Taxonomy frameworks does not include some data points that were part of the old framework. When you view a report in the old framework's format, Dataland now automatically derives some of the missing data points from the corresponding values reported under the new framework. This affects figures such as non-eligible and non-aligned shares of revenue, CapEx, and OpEx, as well as several insurance, asset management, and credit institution figures.
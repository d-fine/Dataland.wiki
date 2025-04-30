Welcome to the Dataland wiki!


# Architecture
[General architecture patterns](General-architecture-patterns)

# Use the API
[Use the API](Use-the-API)

# Use the UI
The user interface of [dataland.com](https://dataland.com/) allows you to perform the following actions:
1. Explore data
2. Request data
3. Upload data

## 1. Explore data
The [explore page](https://dataland.com/companies) allows users to browse through the companies for which data is available on Dataland.

## 2. Request data
If no results are available when looking for specific datasets on [dataland.com](https://dataland.com/), you can use the [request data](https://dataland.com/requests) functionality. This allows you to request data from missing companies, updates, and new or additional data from available companies for the available frameworks. You can find more information about the frameworks and indicators supported on Dataland under [supported frameworks](#user-content-supported-frameworks).

You can request data from multiple companies for multiple frameworks by providing one of the following company identifier type: LEI, ISIN, permID.

## 3. Upload data
[New datasets](https://dataland.com/companies/choose) allows users to upload data for a specific company and framework through a user interface. To get user provider rights, please reach out to [dataland@d-fine.de](dataland@d-fine.de).

Please note that after submitting a dataset, the data goes through an internal quality assurance process, before being released on the platform.

For additional information regarding the quality buckets see the [Quality Buckets](https://github.com/d-fine/Dataland/wiki/Quality-Buckets) page.

Note: When uploading data that allow for a comment, you are able to use Markdown formatting in these comments. An introductory guide for Markdown formatting can be found, e.g., here: [Markdown guide](https://www.markdownguide.org/getting-started/).

## 4. Stay informed on data
Dataland sends out automatically generated e-mails to keep its users informed about relevant changes to the data on the platform. For example, users get informed when an open request of theirs is answered through new QA-approved data.

There are two types of auto-generated e-mails sent to Dataland users:
* immediate notifications and
* weekly summary e-mails.

Users can control whether they want to be informed immediately at request-level. For more details on this and the different kinds of notification e-mails, see [here](https://github.com/d-fine/Dataland/wiki/Detailed-information-on-user-emails).

# Supported frameworks
Dataland currently supports 6 frameworks, giving users the possibility to explore, download, request and upload data for these frameworks. New frameworks are being regularly added to the platform. If you would like to request the addition of a framework, please contact [erik.breen@dataland.com](erik.breen@dataland.com).

## 1. EU Taxonomy 

The EU Taxonomy regulation supports companies (both financial and non-financial) in capturing their environmentally sustainable economic activities.

* Please find the documentation for the EU Taxonomy framework for **non-financial** companies [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/Dataland%20EU%20Taxonomy%20Data%20Framework%20IS.pdf).
* Please find the documentation for the EU Taxonomy framework for **financial** companies [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/Dataland%20EU%20Taxonomy%20Data%20Framework%20FS.pdf).

## 2. Sustainable Finance Disclosure Regulation

The Sustainable Finance Disclosure Regulation (SFDR) helps investors to properly assess how sustainability risks are integrated in the investment decision process.

Please find the documentation for the SFDR framework [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/Dataland%20SFDR%20Data%20Framework.pdf).

## 3. German Supply Chain Due Diligence Act

The _Lieferkettensorgfaltspflichtengesetz_ (LkSG) is a German law requiring companies to monitor human rights and environmental risks in their supply chains. 

Please find the documentation for the LkSG framework [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/Dataland%20LkSG%20Data%20Framework.pdf).

## 4. Pathways to Paris

The Pathways to Paris (PtP) framework was developed by WWF Germany and PwC Germany to capture companies’ progress on Paris-compatible transformation paths that are necessary to achieve the goals of the Paris climate protection agreement.

Please visit [pathwaystoparis.com](https://pathwaystoparis.com/en/) for more information. You can also find the documentation for the PtP framework [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/Dataland%20PtP%20Data%20Framework.pdf).

## 5. Small and Medium-sized Enterprises

This SME questionnaire has been developed in partnership with the State of Hessen and the chamber of commerce in Germany. It aims to help small and medium enterprises report on sustainability.

## 6. ESG Questionnaire für Corporate Schuldscheindarlehen

This ESG questionnaire has been jointly developed by GDV and VÖB to help insurers and public banks meet their legal and regulatory sustainability requirements. It is currently only available in German and relevant for companies, which are obliged to report under the CSRD Directive and / or obliged to report on sustainability in accordance with the disclosure requirements of Articles 19a and 29a of Directive 2023/34/EU.

You can find more information on the ESG Questionnaire [here](https://github.com/d-fine/Dataland/blob/main/documentation/frameworks/ESG%20Fragebogen%20Corporate%20Schuldscheindarlehen.pdf).

# Contribution

Please find our contribution guideline [here](https://github.com/d-fine/Dataland/blob/main/contribution/contribution.md).
# NUH OMOP Research Metadata

This site is the **data dictionary and metadata reference** for the OMOP Common Data Model (CDM) research dataset from **Nottingham University Hospitals NHS Trust (NUH)**, one of the largest acute NHS trusts in England, serving a population of approximately 2.5 million across Nottinghamshire and surrounding counties.

The pages here describe the dataset's structure: its tables, fields, data types, permitted values, and coding standards. The dataset is a pseudonymised research view; access to the data requires a formal data access request.

---

## Dataset

### [OMOP Common Data Model](schema/index.md)

A derived dataset in the [OMOP Common Data Model](https://ohdsi.github.io/CommonDataModel/). It is made from the NUH source datasets below, which are mapped to the OMOP CDM tables and standard vocabularies.

**Source datasets:**

| Dataset | Detail |
|---|---|
| [Systemic Anti-Cancer Therapy (SACT)](https://health-informatics-uon.github.io/nuh-data-sact/) | Systemic anti-cancer treatments: regimens, cycles and drug administrations |
| [Cancer Outcomes and Services Dataset (COSD)](https://health-informatics-uon.github.io/nuh-data-cosd/) | The cancer care pathway: referral, diagnosis, staging, treatment and outcomes |
| [Electronic Patient Record (EPR)](https://health-informatics-uon.github.io/nuh-data-epr/) | Core patient-level data, such as demographics |

**Tables:** the OMOP CDM tables in this dataset will be described here.

**Coding standards:** OMOP CDM, OMOP standard vocabularies

---

## Geographic and Temporal Coverage

| Dataset | Geography | Start | End | Frequency |
|---|---|---|---|---|
| OMOP | Nottinghamshire, England | 2020-01-01 | Ongoing | Quarterly |

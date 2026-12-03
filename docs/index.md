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

**Tables:**

| Table | Detail |
|---|---|
| [person](schema/Person.md) | One row per patient: year and month of birth, gender, race and ethnicity (as OMOP concepts and as source values), location, primary care provider and care site |
| [observation_period](schema/ObservationPeriod.md) | Spans of time in which the patient's clinical events are expected to be recorded: start and end dates, and the source of the period |
| [condition_occurrence](schema/ConditionOccurrence.md) | Diagnoses, signs and symptoms: condition concept and source code, start and end dates, condition status, stop reason, provider and visit |
| [drug_exposure](schema/DrugExposure.md) | Drugs given, prescribed or dispensed: drug concept and source code, start and end dates, quantity, days supply, route, dose unit, provider and visit |
| [procedure_occurrence](schema/ProcedureOccurrence.md) | Diagnostic and therapeutic procedures: procedure concept and source code, start and end dates, modifier, quantity, provider and visit |
| [measurement](schema/Measurement.md) | Structured results, such as laboratory tests and vital signs: measurement concept and source code, date, value (number or concept), unit, normal range, provider and visit |
| [observation](schema/Observation.md) | Other clinical facts, such as medical history, family history and lifestyle: observation concept and source code, date, value (number, text or concept), qualifier, unit, provider and visit |
| [death](schema/Death.md) | Up to one row per patient: date and time of death, type of death record, cause of death (as an OMOP concept and as a source value) |
| [specimen](schema/Specimen.md) | Biological samples: specimen concept, date, quantity and unit, anatomic site and disease status |
| [cdm_source](schema/CdmSource.md) | Metadata about the dataset: the source, the CDM holder, source and CDM release dates, CDM version and vocabulary version |

More OMOP CDM tables will be added over time.

**Coding standards:** OMOP CDM, OMOP standard vocabularies

---

## Geographic and Temporal Coverage

| Dataset | Geography | Start | End | Frequency |
|---|---|---|---|---|
| OMOP | Nottinghamshire, England | 2020-01-01 | Ongoing | Quarterly |

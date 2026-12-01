# Site Inspection Notes (Exploratory Schema)

This data schema describes Site Inspection Notes, created as a record of Building Control activity by Local Authority Building Control Bodies and Registered Building Control Approvers to meet the minimum statutory requirements under:

- Building Act 1984
- Building Regulations 2010 (as amended)
- Building (Registered Building Control Approvers etc.) (England) Regulations 2024

It set's out to record when inspections have taken place, what was inspected and any actions or outcomes requiring further attention.

This is not a statutory template. It is an exploratory discussion artefact.

## Site Inspection

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| site-inspection-reference | string | MUST | Unique identifier for site inspection |
| site-inspection-date | date-time | MUST | Date the inspection was conducted |
| start-time | date-time | MAY | Arrival time \- may need start time as well |
| end-time | date-time | MAY | Completion time (can be used to calculate duration) |
| inspectors | array\[object\] | MUST | Inspectors who conducted the inspection (see below) |
| other-parties-present | array\[object\] | MAY | Other people present for the inspection |
| site-location | object | MUST | The site to be visited |
| inspections | array\[object\] | MAY | What inspections were conducted. (Clarify requirement for planned/unplanned) |
| outcome | array\[object\] | MUST | Single or multiple? Fixed list? E.g. No access, Completed, Aborted?  |
| case-reference | string | MUST | Application Id/Reference |
| proposed-work | object | MUST | A sub module of the application? |
| notes | string | MAY | General observations e.g. weather conditions, left on good terms |
| observations | array\[object\] | MAY | A set of observations made during the site inspection |

## Site Location

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| address | string | MUST |  |
| number-name | string | MUST |  |
| street | string | MUST |  |
| town-city | string | MUST |  |
| postcode | string | MUST |  |
| uprns | array\[string\] | MUST | One or more 12-digit UPRNs |

## Proposed Work 

A subset of the case/application

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| work-description | string | MUST | Description of the building work |
| proposed-start-date | date | MAY | Intended commencement date |
| building-use | string | MAY | Intended building use |
| work-category | string | MAY |  |
| higher-risk-building | boolean | MAY |  |

## Inspector

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| inspector-reference | string | MUST | Inspectors unique identifier |
| name | string | MUST | Full name |
| registration-class | string | MUST | RBI competence \- Fixed list |
| registration-date | date | MUST | Date of registration |
| inspection-role | string | MUST | Fixed list or notes, e.g. Inspecting, Inspecting under supervision, Supervising, Observing  |

## Other Parties

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| name | string | MUST | Full name |
| role | string | MAY | Role on project, e.g. Site Manager |
| organisation | string | MAY | Company represented |
| duty-holder | boolean | MUST | Yes/No |

## Inspection

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| inspection-reference | string | MUST | Unique identifier for inspection (UUID or scheme reference) |
| inspection-type | string | MUST | Assuming a finite and standardised list of codes |
| outcome | string | MAY | Assuming a finite list of codes, e.g. Passed, Passed with conditions, Failed, Further inspection required |
| extent | string | MAY | The extent of the inspection \- needs clarification |
|  |  |  |  |

## Observation

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| observation-reference | string | MUST | Unique identifier for the observation (UUID or scheme reference) |
| inspection-types | array\[string\] | MAY | An observation could cover multiple inspection types (e.g. DPC and Drainage) |
| location | string | MAY | Describes the specific location on site, e.g. “Plot5b” \- URPNs? |
| notes | string | MUST | Description of what was observed |
| non-compliance | boolean | MUST | Determines whether action is required (contravention?) |
| actions-required | array\[object\] | MAY | Actions required as a result of the observation/contravention |
| documents | array\[object\] | MAY | Geotagged photos (location and time) or other documents to support the observation |

## Action

An observation could generate several actions

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| action-reference | string | MUST | Unique identifier for action (UUID or scheme reference) |
| description | string | MUST | Describes the action required in detail |
| action-type | string | MAY | Assume a fixed list. e.g. reinspection, further evidence required |
| timescales | integer | MAY | Time period for action (days from inspection date?) |

## Document 

| Field | Type | Required | Comments |
| :---- | :---- | :---- | :---- |
| document-reference | string | MUST | Unique identifier for document (UUID or scheme reference) |
| document-type | string | MUST | Assuming fixed list of document types |
| file-format | string | MUST | Assuming list of file types, e.g. pdf, jpg |
| document-url | string | MUST | Link to document |
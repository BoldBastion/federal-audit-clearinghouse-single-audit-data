[Federal Audit Clearinghouse Single Audit Data](https://apify.com/pink_comic/federal-audit-clearinghouse-single-audit-data?fpr=data)

# Federal Audit Clearinghouse - Single Audit Data & Compliance Reports

Search the **Federal Audit Clearinghouse (FAC)** database for government single audit records. The FAC is the official U.S. repository for single audits submitted under the Single Audit Act and 2 CFR Part 200 — required for any non-federal entity that expends $750,000 or more in federal awards in a fiscal year.

## What you get

Each result includes:

- **Organization name, EIN, UEI, city, state, ZIP**
- **Audit year and fiscal year end date**
- **Total federal awards expended** (USD)
- **Entity type** (non-profit, local government, state, tribal, etc.)
- **Going concern disclosure** flag
- **Material noncompliance disclosure** flag
- **Cognizant / oversight agency** code
- **Auditing firm name and state**
- **FAC acceptance date**

## Use cases

- **Compliance research:** Identify organizations with going concern or material noncompliance flags
- **Grant due diligence:** Verify audit history and expenditure levels for grant applicants or partners
- **Vendor / partner screening:** Check whether an organization has been audited and whether issues were found
- **Market research:** Find non-profits, local governments, and tribal entities by state and size
- **Procurement research:** Identify large federal grant recipients in a state or sector

## Input

| Field | Type | Description |
| --- | --- | --- |
| `auditeeState` | string | 2-letter state code (e.g. `CA`, `TX`) |
| `auditYear` | integer | Fiscal audit year (e.g. `2024`) |
| `auditeeName` | string | Partial organization name search (e.g. `UNIVERSITY`) |
| `entityType` | string | Entity type filter (e.g. `non-profit`, `local`, `state`, `tribal`) |
| `maxResults` | integer | Max records to return (default 100, max 10000) |

All fields are optional. With no filters, returns the most recent records.

## Output example

```
{
  "reportId": "2024-01-GSAFAC-0000038847",
  "auditYear": 2024,
  "auditeeName": "MALONE COMMUNITY CENTER HOUSING CORPORATION",
  "auditeeEin": "953924425",
  "auditeeUei": "H11KKSJZ1CM6",
  "auditeeState": "CA",
  "auditeeCity": "Long Beach",
  "auditeeZip": "90815",
  "auditorFirmName": "DAUBY O'CONNOR & ZALESKI, LLC",
  "auditorState": "IN",
  "totalAmountExpended": 2544346,
  "numberOfFindings": 0,
  "auditType": "single-audit",
  "entityType": "non-profit",
  "facAcceptedDate": "2024-05-06",
  "fyEndDate": "2024-01-31",
  "isGoingConcern": false,
  "isMaterialNoncompliance": false,
  "cogOrOver": "14"
}
```

## Data source

Uses the official [Federal Audit Clearinghouse API](https://api.fac.gov) — free, no registration required. Data covers audits from 2016 onward.
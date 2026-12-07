# Blueprint card: 15-level nested document

Exported with Ixim Studio 2027 · 2027.1.0.

## Summary

### Quality

✓ Perfect

No noise and no error scenarios. Totals are computed with messengers and match their detail.

“Intentional errors” switch: on, nothing to apply. To add errors, use the “Intentional errors” tab of the right-hand panel.

Rules that always hold in this blueprint:

- every total computed with messengers matches its detail
- values sent down by messengers are those of their parent

### Identity

- **Format:** JSON
- **Ixim Studio 2027 version:** 2027.1.0
- **Seed:** 2026 🔒 locked
- **Data locale:** en_US
- **Determinism:** Same blueprint + same seed + 2027.1.0 = same bytes
- **Blueprint fingerprint:** 8452…c46b  ✓ matches the copy saved in the .iximx
- **Author · saved:** Wil Barrios — Coding5s · 2026-12-07

### In numbers

- **levels:** 15
- **rows in total:** 100
- **columns:** 92
- **foreign keys:** 0
- **relations:** 16
- **messenger pairs:** 57

### Map (foreign key: child → parent)

- 15-level nested document · 100 rows · 8 col.
- divisions
- business_unit
- region
- country
- site
- department
- programs
- project
- workstream
- milestone
- sprint
- team
- backlog
- tasks
- ↑ 43 go up · ↓ 14 go down

### Measured data

- Source: no preview yet. Open the preview or generate the dataset to measure.
- Last generation: —

## Structure

### Levels and messengers

```
15-level nested document (root · 100 records)
├─ company_id, company, industry, currency, hourly_rate, total_hours …
└─ divisions  [list · 1 to 2 per record]   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
    ├─ division_name, division_code, hourly_rate, total_hours, total_cost, task_count …
    └─ business_unit  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
        ├─ business_unit_name, business_unit_code, hourly_rate, total_hours, total_cost, task_count …
        └─ region  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
            ├─ region_name, region_code, hourly_rate, total_hours, total_cost, task_count …
            └─ country  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                ├─ country_name, country_code, hourly_rate, total_hours, total_cost, task_count …
                └─ site  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                    ├─ site_name, site_code, hourly_rate, total_hours, total_cost, task_count …
                    └─ department  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                        ├─ department_name, department_code, hourly_rate, total_hours, total_cost, task_count …
                        └─ programs  [list · 1 to 2 per record]   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                            ├─ program_name, program_code, hourly_rate, total_hours, total_cost, task_count …
                            └─ project  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                ├─ project_name, project_code, hourly_rate, total_hours, total_cost, task_count …
                                └─ workstream  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                    ├─ workstream_name, workstream_code, hourly_rate, total_hours, total_cost, task_count …
                                    └─ milestone  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                        ├─ milestone_name, milestone_code, hourly_rate, total_hours, total_cost, task_count …
                                        └─ sprint  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                            ├─ sprint_name, sprint_code, hourly_rate, total_hours, total_cost, task_count …
                                            └─ team  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                                ├─ team_name, team_code, hourly_rate, total_hours, total_cost, task_count …
                                                └─ backlog  {object}   ↓ rate_from_parent · ↑ sum total_hours · ↑ sum total_cost · ↑ sum task_count
                                                    ├─ backlog_name, backlog_code, hourly_rate, total_hours, total_cost, task_count …
                                                    └─ tasks  [list · 1 to 3 per record]   ↓ rate_from_parent · ↑ sum hours · ↑ sum cost · ↑ count records · ↑ maximum hours
                                                        └─ task, status, hours, hourly_rate, cost, (→ backlog) …
```

### Field relations (16)

- A · industry → hourly_rate (category → integer · by value)
- B · division_name → division_code (category → category · by value)
- C · business_unit_name → business_unit_code (category → category · by value)
- D · region_name → region_code (category → category · by value)
- E · country_name → country_code (category → category · by value)
- F · site_name → site_code (category → category · by value)
- G · department_name → department_code (category → category · by value)
- H · program_name → program_code (category → category · by value)
- I · project_name → project_code (category → category · by value)
- J · workstream_name → workstream_code (category → category · by value)
- K · milestone_name → milestone_code (category → category · by value)
- L · sprint_name → sprint_code (category → category · by value)
- M · team_name → team_code (category → category · by value)
- N · backlog_name → backlog_code (category → category · by value)
- O · task → hours, status (category → integer · by value)

### Messengers (57 pairs)

- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ total_hours → hours_from_children (sum · if there is no data: 0)
- ↑ total_cost → cost_from_children (sum · if there is no data: 0)
- ↑ task_count → tasks_from_children (sum · if there is no data: 0)
- ↓ hourly_rate → rate_from_parent (value · if there is no data: empty)
- ↑ hours → hours_from_children (sum · if there is no data: 0)
- ↑ cost → cost_from_children (sum · if there is no data: 0)
- ↑ tasks → tasks_from_children (count records · if there is no data: 0)
- ↑ hours → longest_task_from_children (maximum · if there is no data: empty)

## Columns

### Level · 15-level nested document

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| company_id | Sequence | random | from 1 | — | — |  |
| company | Company | random | — | — | — |  |
| industry | Category | relation A | 4 values (Software, Manufacturing, Retail…) | — | — |  |
| currency | Category | random | 1 values (USD) | — | — |  |
| hourly_rate | Integer | relation A | — | — | — |  |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |

### Level · divisions

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| division_name | Category | random | 3 values (Operations, Technology, Commercial) | — | — |  |
| division_code | Category | random | 3 values (OPS, TEC, COM) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ 15-level nested document) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ 15-level nested document) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ 15-level nested document) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · business_unit

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| business_unit_name | Category | random | 3 values (Consumer, Enterprise, Public Sector) | — | — |  |
| business_unit_code | Category | random | 3 values (CNS, ENT, PUB) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ divisions) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ divisions) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ divisions) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · region

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| region_name | Category | random | 3 values (North America, Europe, Asia Pacific) | — | — |  |
| region_code | Category | random | 3 values (NAM, EUR, APA) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ business_unit) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ business_unit) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ business_unit) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · country

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| country_name | Category | random | 3 values (United States, Canada, Mexico) | — | — |  |
| country_code | Category | random | 3 values (US, CA, MX) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ region) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ region) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ region) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · site

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| site_name | Category | random | 3 values (Headquarters, Plant, Branch Office) | — | — |  |
| site_code | Category | random | 3 values (HQ, PL, BR) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ country) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ country) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ country) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · department

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| department_name | Category | random | 3 values (Engineering, Finance, Marketing) | — | — |  |
| department_code | Category | random | 3 values (ENG, FIN, MKT) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ site) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ site) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ site) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · programs

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| program_name | Category | random | 3 values (Modernization, Growth, Compliance) | — | — |  |
| program_code | Category | random | 3 values (MOD, GRW, CMP) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ department) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ department) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ department) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · project

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| project_name | Category | random | 3 values (Data Platform, Mobile App, Billing Revamp) | — | — |  |
| project_code | Category | random | 3 values (DPL, MAP, BIL) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ programs) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ programs) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ programs) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · workstream

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| workstream_name | Category | random | 3 values (Backend, Frontend, Quality) | — | — |  |
| workstream_code | Category | random | 3 values (BE, FE, QA) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ project) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ project) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ project) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · milestone

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| milestone_name | Category | random | 3 values (Alpha, Beta, Release) | — | — |  |
| milestone_code | Category | random | 3 values (ALP, BET, REL) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ workstream) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ workstream) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ workstream) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · sprint

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| sprint_name | Category | random | 3 values (Sprint 1, Sprint 2, Sprint 3) | — | — |  |
| sprint_code | Category | random | 3 values (S01, S02, S03) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ milestone) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ milestone) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ milestone) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · team

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| team_name | Category | random | 3 values (Platform, Payments, Growth Squad) | — | — |  |
| team_code | Category | random | 3 values (PLT, PAY, GSQ) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| (→ sprint) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ sprint) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ sprint) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · backlog

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| backlog_name | Category | random | 3 values (Features, Bugs, Tech Debt) | — | — |  |
| backlog_code | Category | random | 3 values (FEA, BUG, TDB) | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| total_hours | Integer | formula | hours_from_children | — | — | computed with the clean row |
| total_cost | Integer | formula | cost_from_children | — | — | computed with the clean row |
| task_count | Integer | formula | tasks_from_children | — | — | computed with the clean row |
| longest_task_hours | Integer | formula | longest_task_from_children | — | — | computed with the clean row |
| (→ team) | sum | messenger ↑ | total_hours → hours_from_children | — | — |  |
| (→ team) | sum | messenger ↑ | total_cost → cost_from_children | — | — |  |
| (→ team) | sum | messenger ↑ | task_count → tasks_from_children | — | — |  |

### Level · tasks

| Column | Type | How it is generated | Range or values | Empty | Distribution (sample) | Notes |
|---|---|---|---|---|---|---|
| task | Category | random | 4 values (Design, Build, Test…) | — | — |  |
| status | Category | random | 4 values (Done, In Progress, Blocked…) | — | — |  |
| hours | Integer | random | — | — | — |  |
| hourly_rate | Integer | formula | rate_from_parent | — | — | computed with the clean row |
| cost | Integer | formula | hours * hourly_rate | — | — | computed with the clean row |
| (→ backlog) | sum | messenger ↑ | hours → hours_from_children | — | — |  |
| (→ backlog) | sum | messenger ↑ | cost → cost_from_children | — | — |  |
| (→ backlog) | count records | messenger ↑ | tasks_from_children | — | — |  |
| (→ backlog) | maximum | messenger ↑ | hours → longest_task_from_children | — | — |  |

## Intentional errors

### State

Intentional errors: on

Off, the same blueprint generates the perfect dataset (byte-identical to turning off each error by hand). Nothing is deleted.

- 0 scenarios in the records: They break the structure: orphan keys, duplicate, blank or malformed rows.
- 0 fields with noise: They dirty a cell's content: out of range, invalid format, empties…
- ≈ 0% of rows affected: Estimated from the blueprint's percentages: about 0 of 100 rows have at least one error.

### Detail

This blueprint has no intentional errors configured.

## Uses and warnings

### What it is for (based on what the blueprint has)

- Teaching JOINs and aggregations: totals that match their detail thanks to messengers.
- Reports and dashboards: 30 category columns and 0 date columns.

### Warnings

No warnings.

### How to reproduce it exactly

```
Ixim Studio 2027 · 2027.1.0 · seed 2026 · fingerprint 8452…c46b
Same blueprint + same seed + same version = same bytes.
Another Ixim Studio 2027 version may generate other data with this blueprint.
```

### Author notes

—

### License and data

All data is fictitious, generated from scratch (not anonymized real data). Names and emails use Faker lists (MIT); emails use reserved domains. The generated file is yours: Ixim Studio 2027 imposes no license on your data.

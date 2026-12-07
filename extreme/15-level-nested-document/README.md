# 15-level nested document

A company cost roll-up nested 15 levels deep: an hourly rate flows down every level and hours, costs and task counts add up through all of them.

### [⬇ Download blueprint (.iximx)](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/15-level-nested-document/15-level-nested-document.json.iximx) · [⬇ Download data](https://github.com/WilfredoBarrios/ixim-datasets/raw/main/extreme/15-level-nested-document/data/15-level-nested-document.json)

![The Ixim Blueprint open in Ixim](preview/blueprint.png)

📋 **[Blueprint card](card.md)**: what this blueprint guarantees, its structure, how each column is generated, its intentional errors and suggested uses (exported from Ixim).

## Why it's extreme

- **15 levels of nesting** (the root plus 14 objects and lists), the deepest tree Ixim allows by default.
- **A value that flows down 14 levels:** the industry decides the hourly rate at the root, and every level receives it from its parent through a messenger pair.
- **Totals that add up 14 levels:** hours, cost and task count rise from the tasks to the root, summed at every level by chained messenger pairs.
- **A relation on every level:** each name decides its code, each task its hours and status.
- Every record checks out: the audit recomputes every total at every level.

Counted from the blueprint; level **Extreme** ([how levels are defined](../../docs/complexity-levels.md)).

| Measure | Count |
|---|---|
| Tables or sheets | 1 |
| Nesting levels | 15 |
| Fields | 220 |
| Relations | 16 |
| Messenger pairs | 57 |
| Formulas | 58 |
| Noisy fields and error scenarios | 0 |

**Relations by kind**

| Source → receiver | Count |
|---|---|
| category → category | 14 |
| category → integer | 2 |

**Messenger pairs by direction and operation**

| Direction · operation | Count |
|---|---|
| up · sum | 41 |
| down · value | 14 |
| up · count_records | 1 |
| up · max | 1 |

## Data preview

First record:

```json
{
  "company_id": 1,
  "company": "Flores PLC",
  "industry": "Manufacturing",
  "currency": "USD",
  "hourly_rate": 85,
  "divisions": [
    {
      "division_name": "Commercial",
      "division_code": "COM",
      "hourly_rate": 85,
      "total_hours": 9,
      "total_cost": 765,
      "task_count": 2,
      "business_unit": {
        "business_unit_name": "Public Sector",
        "business_unit_code": "PUB",
        "hourly_rate": 85,
        "total_hours": 9,
        "total_cost": 765,
        "task_count": 2,
        "region": {
          "region_name": "Europe",
          "region_code": "EUR",
          "hourly_rate": 85,
          "total_hours": 9,
          "total_cost": 765,
          "task_count": 2,
          "country": {
            "country_name": "Mexico",
            "country_code": "MX",
            "hourly_rate": 85,
            "total_hours": 9,
            "total_cost": 765,
            "task_count": 2,
            "site": {
              "site_name": "Headquarters",
              "site_code": "HQ",
              "hourly_rate": 85,
              "total_hours": 9,
              "total_cost": 765,
              "task_count": 2,
              "department": {
                "department_name": "Engineering",
                "department_code": "ENG",
                "hourly_rate": 85,
                "total_hours": 9,
                "total_cost": 765,
                "task_count": 2,
                "programs": [
                  {
                    "program_name": "Modernization",
                    "program_code": "MOD",
                    "hourly_rate": 85,
                    "total_hours": 9,
                    "total_cost": 765,
                    "task_count": 2,
                    "project": {
                      "project_name": "Billing Revamp",
                      "project_code": "BIL",
                      "hourly_rate": 85,
                      "total_hours": 9,
                      "total_cost": 765,
                      "task_count": 2,
                      "workstream": {
                        "workstream_name": "Quality",
                        "workstream_code": "QA",
                        "hourly_rate": 85,
                        "total_hours": 9,
                        "total_cost": 765,
                        "task_count": 2,
                        "milestone": {
                          "milestone_name": "Alpha",
                          "milestone_code": "ALP",
                          "hourly_rate": 85,
                          "total_hours": 9,
                          "total_cost": 765,
                          "task_count": 2,
                          "sprint": {
                            "sprint_name": "Sprint 1",
                            "sprint_code": "S01",
                            "hourly_rate": 85,
                            "total_hours": 9,
                            "total_cost": 765,
                            "task_count": 2,
                            "team": {
                              "team_name": "Payments",
                              "team_code": "PAY",
                              "hourly_rate": 85,
                              "total_hours": 9,
                              "total_cost": 765,
                              "task_count": 2,
                              "backlog": {
                                "backlog_name": "Tech Debt",
                                "backlog_code": "TDB",
                                "hourly_rate": 85,
                                "total_hours": 9,
                                "total_cost": 765,
                                "task_count": 2,
                                "longest_task_hours": 6,
                                "tasks": [
                                  {
                                    "task": "Review",
                                    "status": "Done",
                                    "hours": 3,
                                    "hourly_rate": 85,
                                    "cost": 255
                                  },
                                  {
                                    "task": "Test",
                                    "status": "In Progress",
                                    "hours": 6,
                                    "hourly_rate": 85,
                                    "cost": 510
                                  }
                                ]
                              }
                            }
                          }
                        }
                      }
                    }
                  }
                ]
              }
            }
          }
        }
      }
    },
    {
      "division_name": "Commercial",
      "division_code": "COM",
      "hourly_rate": 85,
      "total_hours": 20,
      "total_cost": 1700,
      "task_count": 4,
      "business_unit": {
        "business_unit_name": "Consumer",
        "business_unit_code": "CNS",
        "hourly_rate": 85,
        "total_hours": 20,
        "total_cost": 1700,
        "task_count": 4,
        "region": {
          "region_name": "North America",
          "region_code": "NAM",
          "hourly_rate": 85,
          "total_hours": 20,
          "total_cost": 1700,
          "task_count": 4,
          "country": {
            "country_name": "Canada",
            "country_code": "CA",
            "hourly_rate": 85,
            "total_hours": 20,
            "total_cost": 1700,
            "task_count": 4,
            "site": {
              "site_name": "Plant",
              "site_code": "PL",
              "hourly_rate": 85,
              "total_hours": 20,
              "total_cost": 1700,
              "task_count": 4,
              "department": {
                "department_name": "Engineering",
                "department_code": "ENG",
                "hourly_rate": 85,
                "total_hours": 20,
                "total_cost": 1700,
                "task_count": 4,
                "programs": [
                  {
                    "program_name": "Modernization",
                    "program_code": "MOD",
                    "hourly_rate": 85,
                    "total_hours": 8,
                    "total_cost": 680,
                    "task_count": 2,
                    "project": {
                      "project_name": "Mobile App",
                      "project_code": "MAP",
                      "hourly_rate": 85,
                      "total_hours": 8,
                      "total_cost": 680,
                      "task_count": 2,
                      "workstream": {
                        "workstream_name": "Quality",
                        "workstream_code": "QA",
                        "hourly_rate": 85,
                        "total_hours": 8,
                        "total_cost": 680,
                        "task_count": 2,
                        "milestone": {
                          "milestone_name": "Release",
                          "milestone_code": "REL",
                          "hourly_rate": 85,
                          "total_hours": 8,
                          "total_cost": 680,
                          "task_count": 2,
                          "sprint": {
                            "sprint_name": "Sprint 3",
                            "sprint_code": "S03",
                            "hourly_rate": 85,
                            "total_hours": 8,
                            "total_cost": 680,
                            "task_count": 2,
                            "team": {
                              "team_name": "Payments",
                              "team_code": "PAY",
                              "hourly_rate": 85,
                              "total_hours": 8,
                              "total_cost": 680,
                              "task_count": 2,
                              "backlog": {
                                "backlog_name": "Features",
                                "backlog_code": "FEA",
                                "hourly_rate": 85,
                                "total_hours": 8,
                                "total_cost": 680,
                                "task_count": 2,
                                "longest_task_hours": 7,
                                "tasks": [
                                  {
                                    "task": "Review",
                                    "status": "To Do",
                                    "hours": 1,
                                    "hourly_rate": 85,
                                    "cost": 85
                                  },
                                  {
                                    "task": "Design",
                                    "status": "Done",
                                    "hours": 7,
                                    "hourly_rate": 85,
                                    "cost": 595
                                  }
                                ]
                              }
                            }
                          }
                        }
                      }
                    }
                  },
                  {
                    "program_name": "Growth",
                    "program_code": "GRW",
                    "hourly_rate": 85,
                    "total_hours": 12,
                    "total_cost": 1020,
                    "task_count": 2,
                    "project": {
                      "project_name": "Billing Revamp",
                      "project_code": "BIL",
                      "hourly_rate": 85,
                      "total_hours": 12,
                      "total_cost": 1020,
                      "task_count": 2,
                      "workstream": {
                        "workstream_name": "Frontend",
                        "workstream_code": "FE",
                        "hourly_rate": 85,
                        "total_hours": 12,
                        "total_cost": 1020,
                        "task_count": 2,
                        "milestone": {
                          "milestone_name": "Release",
                          "milestone_code": "REL",
                          "hourly_rate": 85,
                          "total_hours": 12,
                          "total_cost": 1020,
                          "task_count": 2,
                          "sprint": {
                            "sprint_name": "Sprint 3",
                            "sprint_code": "S03",
                            "hourly_rate": 85,
                            "total_hours": 12,
                            "total_cost": 1020,
                            "task_count": 2,
                            "team": {
                              "team_name": "Growth Squad",
                              "team_code": "GSQ",
                              "hourly_rate": 85,
                              "total_hours": 12,
                              "total_cost": 1020,
                              "task_count": 2,
                              "backlog": {
                                "backlog_name": "Tech Debt",
                                "backlog_code": "TDB",
                                "hourly_rate": 85,
                                "total_hours": 12,
                                "total_cost": 1020,
                                "task_count": 2,
                                "longest_task_hours": 9,
                                "tasks": [
                                  {
                                    "task": "Build",
                                    "status": "In Progress",
                                    "hours": 9,
                                    "hourly_rate": 85,
                                    "cost": 765
                                  },
                                  {
                                    "task": "Test",
                                    "status": "Done",
                                    "hours": 3,
                                    "hourly_rate": 85,
                                    "cost": 255
                                  }
                                ]
                              }
                            }
                          }
                        }
                      }
                    }
                  }
                ]
              }
            }
          }
        }
      }
    }
  ],
  "total_hours": 29,
  "total_cost": 2465,
  "task_count": 6
}
```

## Details

| | |
|---|---|
| Format | JSON |
| Level | Extreme |
| Domain | Corporate cost roll-up |
| Rows | 100 |
| Seed | 2026 |
| Data locale | `en_US` |
| Ixim version | 2027.1.0 |
| License | CC BY 4.0 · fictional data |

## How to open it in Ixim

1. Download the blueprint (`.iximx`) with the link above.
2. In Ixim, go to **Structured → JSON** and click **Load blueprint**.
3. Choose the file, then click **Generate & Export**. The same seed gives the same data.

[← All datasets](../../CATALOG.md)

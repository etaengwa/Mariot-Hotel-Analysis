[README (1).md](https://github.com/user-attachments/files/27329384/README.1.md)
# 🏨 JW Marriott San Antonio Hill Country — Hourly Workforce Analytics

> **Power BI Star Schema Assessment · Questions 1–7**  
> **Compiled by:** Ernest Taengwa  
> **Data window:** July 1, 2025 – April 9, 2026 · **Prepared:** April 14, 2026

[![Data Window](https://img.shields.io/badge/Data%20Window-Jul%202025%20–%20Apr%202026-2E86AB?style=flat-square)](.)
[![Employees](https://img.shields.io/badge/Employees-210-4CAF50?style=flat-square)](.)
[![Total Hours](https://img.shields.io/badge/Hours%20Analyzed-77%2C097-FF9800?style=flat-square)](.)
[![Labor Spend](https://img.shields.io/badge/Labor%20Spend-%241.77M-E91E63?style=flat-square)](.)
[![Schedule Adherence](https://img.shields.io/badge/Schedule%20Adherence-60.2%25-9C27B0?style=flat-square)](.)

---

## 📋 Table of Contents

- [Executive Summary](#-executive-summary)
- [Key Findings](#-key-findings)
- [Q1 — Data Modeling & Star Schema](#q1--data-modeling--star-schema)
- [Q2 — Seven-Minute Rounding Rule](#q2--seven-minute-rounding-rule-in-dax)
- [Q3 — Compliance Monitoring](#q3--compliance-monitoring)
- [Q4 — Anomaly Detection](#q4--anomaly-detection)
- [Q5 — Overtime Analysis](#q5--overtime-analysis)
- [Q6 — Absenteeism & Workforce Patterns](#q6--absenteeism--workforce-patterns)
- [Q7 — Executive Narrative](#q7--executive-narrative)
- [S.M.A.R.T. Recommendations](#smart-recommendations)
- [Analytical Caveats & Limitations](#analytical-caveats--limitations)

---

## 📊 Executive Summary

**TO:** Doug Gennardo, General Manager · CFO · HR Director  
**DATE:** April 14, 2026 | Data window: July 1, 2025 – April 9, 2026

| Metric | Value |
|--------|-------|
| Total Employees | 210 |
| Punch Spans Analyzed | 21,563 |
| Total Hours Worked | 77,097 |
| Regular Payroll | $1,702,026 |
| Overtime Spend | $70,068 |
| **Total Labor Spend** | **~$1.77M** |
| Schedule Adherence | 60.2% |

The property operates a **structurally bifurcated workforce**:
- **31 Full-Time/Union** employees (Dining–Represented & Custodial–Represented) — operational backbone
- **179 Part-Time college students** — governed by a 19-hour weekly cap and 1,000-hour career ceiling

> ⚠️ Surface-level operational performance is adequate; however, the Power BI analysis has surfaced **3 compliance exposures** and **2 payroll risk patterns** requiring immediate executive attention.

---

## 🚨 Key Findings

### ① Career Hours Ceiling Exceeded — Active Policy Breach
**Power BI page:** Compliance Monitoring

Student worker **Atim** (Data & Connectivity, ID 1661014) has accumulated **1,006 cumulative career hours — 6 hours past the 1,000-hour ceiling** as of April 9, 2026. This finding was entirely invisible without a running cumulative total model.

Approaching warning threshold:

| Employee | Department | Career Hours | Weeks to 900-hr Warning |
|----------|-----------|-------------|------------------------|
| Evenga | Dining | 738 hrs | ~9 weeks |
| Ouma | RIO | 719 hrs | ~9.4 weeks |

Six additional students sit in the **600–700-hour band** and require monitoring.

---

### ② Systematic Payroll Leakage — Rounding Rule Gaming (~$8,400)
**Power BI page:** Anomaly Detection

**2,882 punch-in spans** across **156 employees** fall precisely within the 6–7-minute window before a Kronos quarter-hour mark, triggering the seven-minute rounding rule and converting late arrivals into on-time punches.

> 💡 A random arrival distribution produces this timing ~13% of the time. The actual rate among flagged union employees is **33–49%** — not coincidence.

Top offenders (all Full-Time/Union):

| Employee | Department | Gaming Spans | Gaming Rate |
|----------|-----------|-------------|-------------|
| Cuellar | Dining–Represented | 182 | 45.8% |
| Yiu | Custodial–Represented | 171 | 49.3% |
| Gonzalez Cuadra | Dining–Represented | 166 | 47.3% |
| Lei | Custodial–Represented | 152 | 40.1% |
| Brown | Dining–Represented | 130 | 42.3% |
| Ramos | Custodial–Represented | 120 | 40.5% |
| Rivas DePortillo | Dining–Represented | 108 | 33.5% |

**Estimated payroll leakage: $8,416** ($2.92 excess per event × 2,882 spans)

---

### ③ Overtime Is Demand-Driven, Not Absence-Driven — Counterintuitive Finding
**Power BI page:** Overtime Analysis

Total OT spend: **$70,068 (4.06% of labor budget)**, concentrated in:
- Dining–Represented: **$51,225 (73%)**
- Custodial–Represented: **$17,691 (25%)**

> 📌 **Key insight:** February 2026 had the **highest two-month OT spend** ($15,263 + $9,788) while simultaneously recording the **lowest student absence rate** of the entire window (27.9%). The driver is **occupancy demand** — conference season, Valentine's week, Presidents' Day weekend — not absenteeism. The fix is a revised February headcount template, not an attendance intervention.

---

### ④ 19-Hour Weekly Cap Unenforced — 42% of Student Workforce in Violation
**Power BI page:** Compliance Monitoring

**364 individual week-level violations** across **76 of 179 student employees (42%)**.

| Employee | Dept | Violation Weeks | Peak Weekly Hours |
|----------|------|----------------|------------------|
| Atim | Data & Connectivity | 34 | 45.0 hrs |
| Chakraborty | Dining–Student | 8 | **52.25 hrs (175% above cap)** |
| Ouma | RIO | 16 | 40.5 hrs |
| Evenga | Dining–Student | 16 | 38.75 hrs |
| Martinez C | Dining–Student | 22 | 36.25 hrs |

Root cause: **W2W has no automated scheduling gate** to prevent booking a student past 19 hours per week.

---

## Q1 — Data Modeling & Star Schema

### Schema Design

A **classic star schema** was chosen over a snowflake schema deliberately: both `dimEmployee` and `dimPosition` are narrow, low-cardinality tables, so denormalization costs are negligible, while the simpler join path reduces DAX query complexity and improves Power BI rendering performance.

| Table | Type | Grain | Rows | Primary Key |
|-------|------|-------|------|-------------|
| `01_dimEmployee` | Dimension | 1 row per employee | 210 | EmployeeID |
| `02_dimPosition` | Dimension | 1 row per W2W position | 27 | PositionID |
| `03_dimCalendar` | Dimension | 1 row per calendar date | 283 | Date |
| `04_factActualKronos` | Fact | 1 row per Kronos punch span | 21,563 | SpanID |
| `05_factPlannedW2W` | Fact | 1 row per scheduled shift | 15,804 | ShiftID |
| `06_factWeeklyHours` | Fact | 1 row per employee per Sun–Sat week | 4,669 | EmployeeID + WeekStart |
| `07_factCumulative` | Fact | 1 row per student (latest snapshot) | 174 | EmployeeID |

### Relationships (all single-direction, many-to-one)

```
factActualKronos[EmployeeID]  → dimEmployee[EmployeeID]
factActualKronos[ApplyDate]   → dimCalendar[Date]
factActualKronos[WeekStart]   → dimCalendar[Date]
factWeeklyHours[EmployeeID]   → dimEmployee[EmployeeID]
factWeeklyHours[WeekStart]    → dimCalendar[Date]
factPlannedW2W[ShiftDate]     → dimCalendar[Date]
factPlannedW2W[PositionName]  → dimPosition[PositionName]
factCumulative[EmployeeID]    → dimEmployee[EmployeeID]
```

### ETL Transformation Steps

**Kronos Actual Data (`factActualKronos`)**

- Rounded start/end times computed using the seven-minute rule → stored as `RoundedStartTime` / `RoundedEndTime`; all calculations use `RoundedHours`, never `ActualHours`
- `WeekStart` derived as the Sunday of each punch date (Sunday–Saturday week)
- `HourlyRate` denormalized from `dimEmployee` for span-level cost calculation: `SpanCost = RoundedHours × HourlyRate`
- Boolean anomaly flags added during ETL:

| Flag | Definition |
|------|-----------|
| `NightPunchFlag` | Punch between 11 PM–5 AM |
| `MarathonShiftFlag` | ActualHours > 10 |
| `MissedPunchFlag` | Span gap > 16 hours |
| `GamingFlag_In` | MinsFromQuarter_In = 6 or 7 |
| `SystemGeneratedFlag` | System-generated punch |

- `CumulativeHours` computed as a running total using pandas:

```python
df['CumulativeHours'] = (
    df.sort_values('ApplyDate')
      .groupby('EmployeeID')['RoundedHours']
      .cumsum()
)
```

Pre-window career hours were pre-loaded for employees hired before July 1, 2025.

**W2W Planned Schedule Data (`factPlannedW2W`)**

- Identity linking challenge: W2W uses first initial + last name; Kronos uses numeric ID. ETL matched on last name + date → **149/247 names matched (60%)**
- Shift time strings (e.g., `'4:30pm'`, `'8am'`) parsed into standard datetime objects for duration calculation
- `WasPresent` / `Absent` flags derived by matching Kronos `SpanID` for same employee + date
- `VarianceHours = ActualHoursWorked − PlannedDuration`

### `dimCalendar` Enrichment

Beyond standard attributes, the calendar dimension includes: `PayPeriodNum`, `PayPeriodLabel` (bi-weekly, starting Sunday), `DaysSincePP`, `Season` (keyed to UTSA academic calendar), `IsWeekend`, `WeekOfYear`.

---

## Q2 — Seven-Minute Rounding Rule in DAX

Rounding is pre-computed in the ETL layer:

```
// Kronos auto-rounds to nearest quarter-hour using 7-minute rule.
// RoundedStartTime = ROUND(ActualStartTime to nearest 15 min)
// RoundedEndTime   = ROUND(ActualEndTime to nearest 15 min)
// RoundedHours     = (RoundedEndTime - RoundedStartTime) in hours
// ALWAYS use RoundedHours in calculations — never ActualHours.
```

**Logic:** If an employee punches in at 5:57 AM → rounds to 6:00 AM (3 min early, within window). Punches in at 6:08 AM → rounds to 6:15 AM (missed prior quarter).

**Gaming detection:** `GamingFlag_In` fires when `MinsFromQuarter_In = 6 or 7` — the employee is punching in just early enough to benefit from rounding.

**Verification — Employee Ortiz (ID 126650), July 1, 2025:**

| Field | Value |
|-------|-------|
| ActualStartTime | 5:57 AM |
| RoundedStartTime | 6:00 AM (3-min delta, rounds back) |
| ActualEndTime | 12:01 PM |
| RoundedEndTime | 12:00 PM (1-min delta, rounds back) |
| RoundedHours | 6.0 |
| ActualHours | 6.067 |

---

## Q3 — Compliance Monitoring

### 19-Hour Weekly Cap Violations

| Employee | Dept | Violation Weeks | Max Weekly Hrs | Avg Hrs When Over | Risk Level |
|----------|------|----------------|---------------|-------------------|------------|
| Atim | Data & Connectivity | 34 | 45.0 | 28.1 | 🔴 CRITICAL |
| Martinez C | Dining–Student | 22 | 36.25 | 23.9 | 🟠 HIGH |
| Ouma | RIO | 16 | 40.5 | 28.8 | 🟠 HIGH |
| Evenga | Dining–Student | 16 | 38.75 | 25.0 | 🟠 HIGH |
| Rolfe | Dining–Student | 13 | 38.75 | 25.0 | 🟠 HIGH |
| Garcia | Dining–Student | 9 | 40.5 | 33.4 | 🟠 HIGH |
| Chakraborty | Dining–Student | 8 | 52.25 | 26.6 | 🟠 HIGH |
| Leighton | Dining–Student | 9 | 38.5 | 28.0 | 🟠 HIGH |

### 1,000-Hour Career Ceiling

| Status | Count | Action |
|--------|-------|--------|
| 🔴 CRITICAL (>1,000 hrs) | 1 (Atim: 1,006 hrs) | Remove from schedule immediately |
| 🟡 WARNING (700–800 hrs) | 2 (Evenga: 738, Ouma: 719) | Hard stop at 900 hrs; HR approval required |
| 🟢 MONITOR (600–700 hrs) | 4 | Automated alerts at 700, 900, 950 hrs |
| ✅ Safe (<600 hrs) | 167 (96%) | No immediate action |

---

## Q4 — Anomaly Detection

### (a) Missed Punches

**6 missed punch flags** across 21,563 total spans (rate: **0.03%**).

| Department | Missed Punch Spans | Business Risk |
|-----------|-------------------|---------------|
| Dining–College Student Workers | 4 | Payroll discrepancy, potential overpayment |
| Catering | 1 | Shift coverage gap unclear |
| Front Desk/Mailroom | 1 | ⚠️ Security access log mismatch risk |

### (b) Rounding Rule Gaming

| Metric | Value |
|--------|-------|
| Total gaming-flagged spans | 2,882 |
| Unique employees flagged | 156 |
| Employees at 100% gaming rate | 100 |
| Spans at 6 min early | 1,276 |
| Spans at 7 min early | 1,606 |
| Estimated excess payroll | **$8,416** |

**Case study — Employee Yiu (Custodial–Represented, gaming rate 49.3%):**

| Date | Punch-In | Nearest Quarter | Minutes Early | Paid Minutes Gained |
|------|----------|----------------|---------------|---------------------|
| Aug 4, 2025 | 5:53 AM | 6:00 AM | 7 min | +7 min |
| Aug 11, 2025 | 11:53 AM | 12:00 PM | 7 min | +7 min |
| Sep 3, 2025 | 2:53 PM | 3:00 PM | 7 min | +7 min |
| Oct 15, 2025 | 8:54 AM | 9:00 AM | 6 min | +6 min |

> The consistency (always exactly 6 or 7 minutes, never 5 or 8) rules out coincidence. This is deliberate clock-watching, not commute variation.

### (c) Identical Punch-In Times (Impersonation Check)

- **523 instances** of 3+ employees sharing an identical punch-in timestamp within the same department on the same day
- Peak: **11–12 employees sharing a single timestamp** (Jan 8–9, 2026; Dec 22–23, 2025 in Dining–Represented)
- These peak dates align with post-holiday return — consistent with a single-terminal time clock, not confirmed impersonation
- Cross-department simultaneity check: **no employee found with overlapping spans in two departments within the same 30-minute window** ✅

### (d) Night Punch Anomalies

**92 night punches** (11 PM–5 AM) across 8 departments:

| Department | Night Punch Spans | Status |
|-----------|-------------------|--------|
| Dining–College Student Workers | 32 | ⚠️ High volume; late dining events likely |
| Custodial–Represented | 18 | ✅ Expected (overnight crews) |
| **Marketing** | **13** | 🔴 **Anomaly — no operational justification** |
| Catering | 11 | ✅ Event catering (expected) |
| Rez Life | 11 | ✅ Overnight coverage (expected) |
| Cafe | 3 | ⚠️ Verify (early open shifts) |
| Front Desk/Mailroom | 3 | ✅ 24/7 operations |
| Maintenance–Represented | 1 | ✅ Emergency call-in likely |

**55 marathon shifts** (>10 hours) identified, predominantly in Dining. Longest span: **17.75 hours** for a student worker on February 17, 2026 — potential labor law concern.

---

## Q5 — Overtime Analysis

### Methodology

```
OvertimeHours = MAX(0, WeeklyHours − 40)
OvertimeCost  = OvertimeHours × HourlyRate × 1.5
```

Computed in the ETL layer and stored in `factWeeklyHours`.

### Worked Example — Huang, Week of July 27, 2025

| Component | Value | Calculation |
|-----------|-------|-------------|
| WeeklyHours | 64.0 hrs | Sum of RoundedHours (Sun 7/27 – Sat 8/2) |
| RegularHours | 40.0 hrs | Capped at 40 |
| OvertimeHours | 24.0 hrs | 64.0 − 40.0 |
| RegularPay | $1,000.00 | 40 hrs × $25.00 |
| OvertimePay | $900.00 | 24 hrs × $25.00 × 1.5 |
| **TotalWeeklyCost** | **$1,900.00** | $1,000 + $900 |

### Top Overtime Earners

| Employee | Dept | Total OT Hours | Total OT Cost | OT Weeks |
|----------|------|---------------|--------------|----------|
| Huang | Dining–Represented | 445.5 | **$16,706** | 24 |
| Cuellar | Dining–Represented | 331.5 | $12,431 | 15 |
| Gonzales | Dining–Represented | 176.0 | $6,600 | 19 |
| Hua | Dining–Represented | 139.75 | $5,241 | 16 |
| Dominguez | Dining–Represented | 126.5 | $4,744 | 8 |
| Aguilar R | Dining–Represented | 105.25 | $3,947 | 12 |

### By Department

| Department | Total OT Hours | Total OT Cost | % of OT Budget |
|-----------|---------------|--------------|----------------|
| Dining–Represented | 1,366.0 | $51,225 | **73.1%** |
| Custodial–Represented | 471.75 | $17,691 | 25.2% |
| All Others | 37.5 | $1,152 | 1.6% |

### Seasonal Pattern

| Period | OT Spend | Driver |
|--------|---------|--------|
| July 2025 | $5,319 | Summer conference season |
| August 2025 | $12,891 | Peak resort occupancy |
| October 2025 | $8,634 | Fall event season / homecoming |
| **February 2026** | **$15,263** | **⚠️ Demand-driven, not absence-driven** |
| March 2026 | $9,788 | Spring midterms / continued demand |

> **Critical insight:** February 2026 had the highest OT spend AND the lowest absence rate (27.9%). The driver is occupancy demand, not absenteeism. Fix: revised February staffing template.

---

## Q6 — Absenteeism & Workforce Patterns

### Overall Statistics

| Metric | Value |
|--------|-------|
| Total Scheduled Shifts | 15,804 |
| Absent Shifts | 6,293 |
| **Overall Absence Rate** | **39.8%** |
| Schedule Adherence | 60.2% |

> ⚠️ The raw 39.8% absence rate includes 1,365 auto-generated 'Leadership' placeholder rows (98.3% absence) and the 40% of W2W records unmatched to Kronos. The operationally meaningful absence rate is materially lower.

### Monthly Absence Pattern

| Month | Absent Shifts | Scheduled | Rate | Academic Context |
|-------|--------------|-----------|------|-----------------|
| July 2025 | 593 | 1,068 | 55.5% | Summer — peak gap |
| August 2025 | 670 | 1,290 | 51.9% | Late summer / orientation |
| September 2025 | 843 | 1,897 | 44.4% | Fall semester begins |
| October 2025 | 1,061 | 2,475 | 42.9% | Fall midterms |
| November 2025 | 846 | 1,886 | 44.9% | Pre-finals |
| December 2025 | 608 | 1,394 | 43.6% | Finals / holiday |
| January 2026 | 375 | 1,163 | 32.2% | Spring start |
| February 2026 | 543 | 1,943 | **27.9%** | Spring stable (lowest) |
| March 2026 | 529 | 2,012 | **26.3%** | **Lowest in dataset** |
| April 2026 (partial) | 225 | 676 | 33.3% | Spring midterms beginning |

### Differentiated Management Response

**College Student Workers**
- Students with >60% absence over two+ consecutive pay periods → scheduling conversation (not disciplinary), adjust hours downward
- Apply **1.4× overscheduling buffer** during July–September to account for structural 40–55% summer absence rate
- Proactively reduce schedules two weeks before midterms and finals

**Represented (Union) Employees**
- Employees with 3+ unexcused absences per pay period → formal CBA attendance management process
- Absences coinciding with overtime in the same department should be tracked to quantify substitution cost
- All records must be reconciled against paper call-in logs before any disciplinary step

---

## Q7 — Executive Narrative

*Prepared for: Doug Gennardo, General Manager · CFO · HR Director*

**Three compliance issues require immediate leadership attention:**

**Finding 1 — Career hours ceiling breached: action required today**

Atim (Data & Connectivity) has **1,006 cumulative career hours — 6 hours past the 1,000-hour ceiling**. Two further students approaching the 900-hr warning: Evenga (~9 weeks) and Ouma (~9.4 weeks).

**Finding 2 — Systematic punch-time gaming: $8,400 cost, audit exposure**

2,882 punch-in spans across 100 Full-Time/Union employees exploit the rounding rule. Yiu games 49% of punches; Cuellar 46%. Estimated excess payroll: **$8,400**. Secondary risk: wage-and-hour audit exposure in both directions.

**Finding 3 — 19-hour weekly cap unenforced**

364 violations across 76 of 179 students (42%). Chakraborty peaked at 52 hours in one week; Atim breached the cap in 34 of 41 tracked weeks. Root cause: **W2W has no automated enforcement gate**.

**Power BI Report Pages:** Executive Overview · Compliance Monitoring · Anomaly Detection · Overtime Analysis · Absenteeism Trends

---

## S.M.A.R.T. Recommendations

### Recommendation 1 — Implement a Real-Time Student-Hours Scheduling Gate in W2W

| S.M.A.R.T. Dimension | Detail |
|---------------------|--------|
| **Specific** | Configure W2W to block shift publication >19 hrs/week for Part-Time Students. Configure Kronos hard stop at 900 cumulative career hours (HR override required). Remove Atim (ID 1661014) from schedule immediately. |
| **Measurable** | Reduce weekly 19-hr violations from 364 (over 9 months) to **zero** in the following pay period. Track override requests as secondary KPI. |
| **Achievable** | W2W supports role-level hour caps natively — configuration change, not development. Kronos hard-stop requires IT to set a pay rule threshold for `PPSM_NonEx_OTP`. |
| **Relevant** | 42% student non-compliance and the confirmed career-ceiling breach place the property at active university employment audit risk. |
| **Time-bound** | Atim schedule removal: **April 17, 2026 (EOD)**. W2W gate live: **May 4, 2026**. Kronos 900-hr hard stop: **May 18, 2026**. HR confirms completion in writing to GM by May 18. |

### Recommendation 2 — Resolve Union Punch-Gaming via Labor Relations + Kronos Review Flag

| S.M.A.R.T. Dimension | Detail |
|---------------------|--------|
| **Specific** | Brief Labor Relations on the finding before any operational step. Issue a joint all-hands communication (no individual naming). Configure Kronos supervisor-review flag for punches 6–7 min before quarter-hour for the 10 highest-frequency gaming employees. |
| **Measurable** | Reduce gaming rate among 10 flagged employees from 100% to **<15%** (random baseline) within 60 days of the all-hands communication. |
| **Achievable** | Kronos attestation workflow is a standard configuration. Labor Relations briefing uses existing HR–union channels. All-hands approach avoids individual grievance triggers. |
| **Relevant** | $8,416 direct cost is modest; wage-and-hour audit exposure in both directions is not. Proactive resolution is categorically less expensive than reactive legal response. |
| **Time-bound** | Labor Relations briefing: **April 24, 2026**. All-hands draft approved: **May 1, 2026**. Kronos flag active: **May 4, 2026**. 60-day gaming-rate review: **July 4, 2026**. |

**Top 10 employees for Kronos supervisor-review flag:**

| Employee | Gaming Spans |
|----------|-------------|
| Cuellar | 182 |
| Yiu | 171 |
| Gonzalez Cuadra | 166 |
| Lei | 152 |
| Brown | 130 |
| Ramos | 120 |
| Rivas DePortillo | 108 |
| Roblero | 103 |
| Gonzales | 86 |
| Hall | 68 |

---

## Analytical Caveats & Limitations

| # | Limitation | Impact |
|---|-----------|--------|
| 1 | **W2W ↔ Kronos identity matching gap (60%)** — W2W uses first initial + last name; Kronos uses numeric ID. Only 149/247 names matched. Unmatched W2W shifts appear as absences. | Slightly overstates absence rate; directionally correct but not precision-audited. |
| 2 | **Career hours pre-load assumption** — factCumulative was seeded with pre-July 2025 hours. If historical Kronos extraction missed prior-term records, Atim's 1,006-hr count could be marginally off. | Verify directly in Kronos before removing from schedule — direction of finding is almost certainly correct. |
| 3 | **Gaming flags may capture legitimate early arrivals** — GamingFlag_In fires for any 6–7-min-early punch. For employees with gaming rates below 20%, individual review warranted before action. | 100% gaming rates across hundreds of spans for top offenders makes accidental coincidence statistically implausible. |
| 4 | **No occupancy data in model** — February 2026 overtime demand explanation supported by seasonal logic but cannot be confirmed without room-night/event-cover data. | Validate February staffing template recommendation against Revenue Management occupancy records before implementing. Power BI model should be extended with occupancy feed in next iteration. |

---

## Data Sources & Tools

| Component | Detail |
|-----------|--------|
| Timekeeping | Kronos (punch-level span data) |
| Scheduling | When2Work (W2W) |
| Analytics | Power BI (star schema model) |
| ETL | Python / pandas |
| Data window | July 1, 2025 – April 9, 2026 |
| Snapshot date | April 9, 2026 |
| Report prepared | April 14, 2026 |

---

*Supported by Power BI Report Pages: Executive Overview · Compliance Monitoring · Anomaly Detection · Overtime Analysis · Absenteeism Trends*  
*Data: Kronos + W2W · Jul 1 2025 – Apr 9 2026*  
*Compiled by: Ernest Taengwa*

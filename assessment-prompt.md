# Cenith Power BI Assessment — Program Portfolio Analysis

## Overview

You have been provided three CSV files representing data from a fictional government program office managing a portfolio of 150 technology projects across five programs. Your task is to build a Power BI report that helps a **Program Manager** make decisions about their portfolio.

**Time limit:** Please limit your time to around **2 hours** on this assessment.

**Deliverables:**
- A .pbix file containing your report
- A short writeup (can be included in the .pbix as a text box, or as a separate document) explaining your modeling and design choices

---

## Data Files

| File | Description |
|---|---|
| **projects.csv** | 150 projects with program, status, dates, and budget figures |
| **milestones.csv** | ~725 milestone records linked to projects by `project_id` |
| **team_assignments.csv** | ~450 team assignment records linked to projects by `project_id` |

**Note:** The data is intentionally imperfect. Some dates may be missing, some records may have inconsistencies. How you handle these is part of the assessment.

---

## Required Analysis (choose one)

Build report pages that answer **one** of the following three questions:

### Option A — Schedule Risk
> *Which projects are at risk of missing their deadlines, and how does schedule performance vary across programs?*

Consider: milestone slippage patterns, overdue milestones, planned vs. actual end dates for completed projects.

### Option B — Budget Health
> *How is the portfolio tracking against planned budgets, and where are the biggest variances?*

Consider: budget utilization by program and status, over/under-spend patterns, relationship between project duration and budget variance.

### Option C — Team Utilization
> *Where are team members over- or under-allocated, and how does effort distribution look across the portfolio?*

Consider: hours actual vs. allocated, people assigned to many projects, role distribution across programs.

---

## Requirements

- **Data Model:** Set up proper relationships between the three tables. Do not flatten everything into a single table.
- **DAX Measures:** Include at least **3 meaningful DAX measures** (not just default SUM/COUNT aggregations from drag-and-drop). Examples: schedule variance, budget utilization %, over-allocation flags.
- **Interactivity:** Include at least one slicer or cross-filter interaction.
- **Design Writeup:** A few sentences or bullet points explaining why you structured the model and visuals the way you did.

---

## Bonus Points

These are not required, but will differentiate strong candidates:

- Addressing an additional question
- Conditional formatting to highlight problem areas (red/yellow/green)
- A clean, consistent visual design with a logical page layout
- Handling of data quality issues (missing dates, edge cases) with documentation of assumptions
- A meaningful calculated table or column beyond basic measures
- Bookmarks or drill-through pages

---

## Evaluation Criteria

| Area | Weight |
|---|---|
| Data Modeling (relationships, grain, correctness) | 30% |
| DAX Measures (complexity, correctness, usefulness) | 25% |
| Visual Design & Storytelling (clarity, layout, answers the question) | 25% |
| Data Quality Handling & Writeup | 20% |

---

*Good luck! We're looking for practical, clear work — not pixel-perfect design. Focus on making something a real program manager would find useful in a timely manner.*

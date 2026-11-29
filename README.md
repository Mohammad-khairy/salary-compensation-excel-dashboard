# Salary &amp; Compensation Analytics Dashboard

![Salary & Compensation Analytics](header.svg)

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-dashboard-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-data%20prep-0b3b26)
![Pivot Table](https://img.shields.io/badge/Pivot%20Table%20%2B%20Slicers-interactive-0b3b26)
![DAX](https://img.shields.io/badge/DAX-measures-10b981)
![Status](https://img.shields.io/badge/status-complete-10b981)

## The project

A compensation analytics dashboard built in Excel over a 500-employee HR roster spanning 7 US cities. It answers the questions a leadership or HR team actually asks about payroll: How big is the total pay bill and what is the average salary? Which roles and departments carry the most cost? Does pay follow education and experience the way we expect? And how does compensation split by gender?

Everything is wired to five slicers (department, job title, location, education and gender), so every KPI and chart re-slices in one click.

Headline numbers for the full company:

- **$4,962,657** total salary bill
- **$9,925** average salary
- **500** employees across **7** locations
- **21** job titles in **7** departments

## At a glance

<div align="center">
  <img src="insights.svg" alt="Headline metrics and chart" width="100%"/>
</div>

## The dashboard in motion

<div align="center">
  <img src="demo.gif" alt="Animated dashboard walkthrough" width="100%"/>
</div>

*Animated preview of the live dashboard - the full tour is in [demo.mp4](demo.mp4).*

## The dashboard

The dashboard is a single Excel sheet arranged as a KPI strip on top, a 3x3 chart grid in the middle, a job-title league table down the right edge, and the slicer panel on the left.

![The full dashboard, unfiltered](page-dashboard.jpg)

What each visual says at the full-company level:

- **Employees per Job Title** - Software Engineers are the largest group (33), with SEO Specialists (32), Marketing Managers and Account Managers (31 each) close behind; Financial Analysts are the smallest team (16).
- **Top 10 Salary Range per Job** - the min-to-max pay band for the ten widest-ranging roles, from HR Assistant up to Software Engineer.
- **Salary Distribution per Location** - the pay bill is spread remarkably evenly: every one of the 7 cities sits between roughly $700K and $950K.
- **Avg Salary by Education Level** - the surprise of the dataset: Master's holders edge everyone at $10,198, ahead of High School ($9,952), BSC ($9,817) and even PhD ($9,756). More degrees do not automatically mean more pay here.
- **Headcount per Department** - IT and Sales lead at 80 employees each, then Marketing (77), Operations (74), R&amp;D (70), HR (61) and Finance (58).
- **Top 10 Highest Paid Jobs** - led by Research Analyst ($394,554) and R&amp;D Manager ($321,216), with Marketing Manager, Account Manager and Sales Executive filling out the top tier down to $260,204.
- **Employees Count by Location** - Philadelphia and Fort Worth are the biggest sites (77 each), Indianapolis the smallest (64).
- **Total vs Avg Salary, by Department and by Location** - paired column-and-line charts that separate "big because it is well paid" from "big because it is well staffed".
- **Avg Salary by Experience** - a steady climb from about $5K at entry level to $20K+ past 30 years, with the expected mid-career plateaus visible.
- **Male vs Female, headcount and salary** - the workforce is 52% female / 48% male, and the salary split lands at 53% / 47%, a near mirror.

## The slicers in action

The dashboard is built to be interrogated. Two examples from the walkthrough video:

**Slicing to the HR department** - the KPIs snap to a $1,111,577 pay bill across 109 employees at a $10,198 average, and the gender mix flips to 60% female.

![HR department slice](slice-hr-department.jpg)

**Slicing to a single role** - isolating IT Managers leaves 4 people earning $61,600 combined at a $15,400 average, one in each of Seattle, Denver, San Jose and Indianapolis, 75% male by headcount.

![IT Manager slice](slice-it-manager.jpg)

## Full walkthrough video

[Watch the dashboard being sliced end to end](demo.mp4) (50 seconds, no audio).

## Tools and techniques

- **Microsoft Excel** - Pivot Table, Pivot Charts and slicers on a 500-row HR roster cleaned and shaped in **Power Query**, with **DAX** measures for the KPIs
- Data preparation: type cleanup, education and department grouping, min/max salary bands per role
- Dashboard layout: KPI cards, a synchronized chart grid and a five-slicer control panel

## Files in this repo

| File | What it is |
| --- | --- |
| `page-dashboard.jpg` | The full dashboard, unfiltered |
| `slice-hr-department.jpg` | HR department slice |
| `slice-it-manager.jpg` | Single-role slice (IT Manager) |
| `demo.mp4` | Full walkthrough video |

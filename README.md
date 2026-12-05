# SmartPark: Smart Parking Platform

**Project management plan for the City of Houston's downtown parking garage network**

CIS 4374: Information Systems Project Management · University of Houston · Fall 2026
Author: Hugo Santos

---

## Overview

SmartPark is a web and mobile platform that lets drivers find, reserve and pay for parking across a city's downtown garages. It also gives garage staff and city transportation officials live occupancy data, pricing controls and reporting.

This repository is **not a software codebase**. It is the semester-long project management deliverable for the course: a single document, built week by week, that takes a project from market research through planning, execution tracking and closure. Every project management artifact in it (scope, requirements, WBS, schedule, backlog, risks, budget, stakeholders, closure) is tied to the same fictional project, so the pieces can be checked against each other.

## Final Submission

| Deliverable | File |
|---|---|
| **Final project document (Word)** | [`SmartPark_Final.docx`](SmartPark_Final.docx) |
| **Final project document (PDF)** | [`SmartPark_Final.pdf`](SmartPark_Final.pdf) |
| **Post-mortem (separate document)** | [`Post Martem.docx`](Post%20Martem.docx) |
| **AI use disclosure** | [`ai_use.txt`](ai_use.txt) |

The final document has a title page, table of contents, header with date, footer with page numbers, numbered table and figure captions, and a references section.

## Project at a Glance

| | |
|---|---|
| **Client** | City of Houston downtown parking garage program |
| **Delivery team** | 16 people across six teams: Mobile, Web, Backend, Mapping and Location Services, Payment Integration, and QA |
| **Methodology** | Scrum, tracked in Jira (backlog items SCRUM-9 to SCRUM-57) |
| **Planned duration** | 15 weeks |
| **Approved budget** | $739,910 (labor $484,500, 20% overhead, non-labor $62,000, 15% contingency $96,510) |
| **Requirements** | 17 functional, 7 non-functional, 18 use cases |
| **Compliance focus** | PCI-DSS for payments, ADA and WCAG 2.1 AA for accessibility |

**Target niche:** city-run downtown parking garages. Unlike consumer marketplaces or curbside payment apps, SmartPark is designed around one city's garage network, its pricing ordinances and its existing municipal payment infrastructure.

## Document Contents

| Section | Topic | Main artifacts |
|---|---|---|
| 1 | Existing Software Landscape | Competitor review (ParkMobile, Passport, SpotHero, ParqEx) and differentiation |
| 2 | Vision and Scope | Project acquisition, company introduction, project overview |
| 3 | Software Requirements Specification | Purpose and scope, overall description, functional and non-functional requirements, 18 use cases |
| 4 | Work Breakdown Structure | Deliverable-based WBS |
| 5 | Project Timeline | 15-week Gantt chart |
| 6 | Product Backlog and Sprint Planning | Backlog by category, Sprint 1 plan, Jira Sprint 1 board |
| 7 | Risk, Quality and Communication Management | Risk identification, risk register, quality plan, communication plan |
| 8 | Resource and Cost Management | Roles and resources, bottom-up cost plan, RACI matrix |
| 9 | Stakeholder Management and Charters | Stakeholder analysis, power-interest grid, project charter, team charter |
| 10 | Project Closure Report | Planned vs actual, achievements and shortfalls, lessons learned, recommendations, sign-off |
| 11 | References | Sources cited |

**Note on Section 10:** the closure report is a simulated, fictional outcome (go-live in week 16 at $697,700 against the approved budget). It was written to practice closure reporting, and the figures are not real project results.

## Repository Structure

```
smart-parking-platform/
├── README.md                      This file
├── SmartPark_Final.docx           Final project document (Word)
├── SmartPark_Final.pdf            Final project document (PDF)
├── Post Martem.docx               Post-mortem: Microsoft 365 global outage
├── ai_use.txt                     AI use disclosure (questions asked and answers used)
├── SmartPark1.docx, SmartPark HW2-HW9.docx   Earlier weekly versions of the document
├── Screenshot 2026-09-24 104923.png   Jira Sprint 1 board capture
├── docs/                          Initial project plan stub
└── research/                      Research notes folder
```

The numbered `SmartPark` files are the weekly checkpoints, kept so the history of the document can be followed. They are superseded by the final document.

## Build History

The document grew one homework at a time, and the commit history follows that progression:

| Stage | Added |
|---|---|
| Research and scope | Competitor landscape, vision and scope, SRS |
| Planning | Work breakdown structure and Gantt chart |
| Agile execution | Product backlog and Sprint 1 plan in Jira |
| Risk and communication | Risk register, quality management, communication plan |
| Resources | Roles, bottom-up cost plan, RACI matrix |
| Stakeholders | Stakeholder analysis, project charter, team charter |
| Closure | Closure report and post-mortem |

## Post-Mortem

The post-mortem is a separate document, as the assignment required. It analyzes the Microsoft 365 global outage of November 2026, a project or technology not covered in class.

## AI Use

Claude was used throughout the semester to help with understanding course concepts, structuring sections and drafting. Every question asked and the answer used is recorded in [`ai_use.txt`](ai_use.txt).

## Author

**Hugo Santos**, University of Houston
CIS 4374: Information Systems Project Management

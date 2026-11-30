# mesapp

mesapp is the MES web app at Delta Electronics Thailand: the web application factory and QA staff use for production reports and checks. It is a separate project from [det-ai-center](../det-ai-center). det-ai-center was later split out of it as its own portal on its own server, with its own backend, while mesapp stays the home of the factory report pages.

Everything on this page uses sample data. No screen, number or name comes from a live system.

## At a glance

| | |
|---|---|
| Frontend | React, TypeScript, Tailwind, built and deployed with GitLab CI/CD |
| Backend | The company's MES REST API (C#, ASP.NET Core) with Oracle and SQL Server behind it |
| Used by | Factory, QA and Finance staff |
| Pages I built | Yield Tracker Report, CTP check, DNI Shipping Report, API Dashboard, Dashboard Finance |

## The pages

### Yield Tracker Report

Production yield for the QA team. Filters pick the factory, customer code, line, models and date range, and the page shows input, fail and yield per station for each week, with the yield tinted amber or red. A click on a fail count opens the individual repair records, and the data can be exported to Excel or CSV. Exports run in batches, so many models at once do not freeze the browser, and hover previews are cached.

**Principle:** go from a summary to one repair record in a click, and never load more than the person asked for.

### CTP check

Compares the line plan of one schema with the MES process plan of the other and marks every row MATCH or MISMATCH, with the mismatching group in red. It replaces a comparison that used to be checked by hand. A search by line, MO number or equipment code narrows it, and tabs separate all rows from matches and mismatches.

**Principle:** let the machine do the comparing and show a person only what differs.

### DNI Shipping Report

Follows an invoice from the shipped unit down to its child boards. A person enters several invoices at once, the page shows the shipping locations, the parent work order and the child boards inside, and an export dialog lets them choose the columns for an Excel file. A download-all button gets the AOI images for the boards.

**Principle:** answer "what was inside this shipment" from one search.

### API Dashboard

The log analytics of the [log platform](../det-ai-center#ai-opensearch-log-dashboards-search-and-summaries) inside the MES portal, for the people who work in mesapp every day: dashboards, search, a floating AI assistant that shows its steps and charts, shareable reports, a comparison with the period before, and a phone layout.

**Principle:** show the numbers where the people already work, and make every report shareable by a link.

### Dashboard Finance

A first version of a page for the Finance role that reuses the finance matching API, so finance staff reach it from the web app they already use. It opens only to the Finance role.

**Principle:** one source of truth, many entrances, access decided by role.

## Sample screens

All of these are drawn with sample data.

| | |
|---|---|
| ![Yield Tracker Report](images/mesapp-yield-tracker.png) | ![CTP check](images/mesapp-ctp-check.png) |
| ![DNI Shipping Report](images/mesapp-dni-shipping.png) | |

## How it fits together

```mermaid
flowchart LR
    User["Browser\nSSO login"] --> App["mesapp (React, TypeScript)\nreport pages"]
    App -->|"JWT"| API["MES REST API (C#)\nread-only reports,\ncapped and paged"]
    API --> Oracle[("Oracle")]
    API --> MSSQL[("SQL Server")]
    App --> LogAPI["Log platform API"]
    App --> FinAPI["Finance matching API"]
    CI["GitLab CI/CD"] -.-> App
```

The reports are read-only, capped and paged so they never put load on the live Oracle database, and older versions of each endpoint stay untouched.

## See also

[`experience/delta-electronics`](../delta-electronics) for the rest of the work at Delta, [`experience/det-ai-center`](../det-ai-center) for the AI portal, and [`experience/architecture.md`](../architecture.md) for more diagrams.

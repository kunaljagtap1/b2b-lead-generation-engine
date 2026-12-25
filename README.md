# B2B Lead Generation Engine

A no-code prospecting workflow built in Clay to move from a filtered company list to a reviewed list of relevant decision-makers.

The workflow uses Apollo for company sourcing, Clay for cleanup and people discovery, Findymail for email validation, and Google Sheets for the final handoff.

## Why I built this

A company export is only a starting point. Before a sales team can use it, the records need to be cleaned, the right people need to be identified, and contact data needs to be checked.

I built this workflow to connect those steps while keeping the email-enrichment work within a defined credit budget.

This is a portfolio workflow demonstration using a fictional HR and recruitment SaaS targeting scenario. It is not a live outbound campaign.

## Target account profile

| Attribute | Target |
|---|---|
| Geography | United States and United Kingdom |
| Company categories | IT services and software |
| Employee bands | 11–50 and 51–200 |
| Target roles | Founders, CEOs, HR leaders and Talent Acquisition leaders |

These filters define the initial search. They do not prove that every company returned is a strong fit; individual records still need review.

## Workflow at a glance

```mermaid
flowchart TD
    A["Apollo: company search"] --> B["Export company list"]
    B --> C["Clay: clean company records"]
    C --> D["Normalize company domains"]
    D --> E["Enrich company details"]
    E --> F["Clay: find relevant people"]
    F --> G["130 people discovered"]
    G --> H["Select 50 for email pilot"]
    H --> I["Work-email enrichment"]
    I --> J["Findymail validation"]
    J --> K["Review selected records"]
    K --> L["28-record decision-maker list"]
    L --> M["Google Sheets handoff"]
```

## How the workflow was run

### 1. Source companies

I used Apollo to find companies matching the target geography, company categories and employee bands, then exported the results for further processing.

### 2. Clean and enrich company records

The company export was brought into Clay. I kept the source data separate, cleaned company names, normalized website domains and used company lookup fields to add context such as firmographics, location and LinkedIn URLs.

The normalized domain acts as the main key for connecting company records to people.

### 3. Find relevant people

I used Clay's Find People workflow to look for roles connected to the target buying group:

- Founder and CEO
- HR leadership and HR management
- Talent Acquisition leadership

This stage returned 130 people associated with the company list.

### 4. Run a limited email-enrichment pilot

Rather than running email enrichment across all 130 people, I selected 50 contacts for a smaller pilot. The work-email waterfall was followed by Findymail validation.

The pilot was deliberately limited to manage credit usage. The 200-credit figure discussed during planning was a budget allocation, not a measured usage total.

### 5. Review and prepare the handoff

The final Google Sheets masterlist contains 28 selected decision-maker records. The 28 records are a curated output; they should not automatically be described as 28 verified email addresses. The actual validation-status field is the source of truth for email status.

## Results

| Workflow stage | Observed count |
|---|---:|
| Company table | 49 rows |
| People discovered | 130 |
| Email-enrichment pilot | 50 contacts |
| Final decision-maker masterlist | 28 records |

These counts describe different stages of the workflow, not one conversion funnel. The 50-contact pilot was a subset of the 130 people discovered.

## Data model

The workflow has three practical data layers:

| Layer | Main fields |
|---|---|
| Company | Company name, cleaned name, domain, industry, employee count, geography and LinkedIn URL |
| Person | Name, title, LinkedIn URL, company association and available email fields |
| Handoff | Selected contact, role, company, work email and validation status |

The normalized company domain is the preferred matching key. Original source fields should be retained where possible so that changes can be checked.

More detail: [Data model](docs/data-model.md).

## Tools used

| Tool | How it was used |
|---|---|
| Apollo | Initial company sourcing |
| Clay | Company cleanup, enrichment, people discovery and email workflow |
| Findymail | Email validation |
| Google Sheets | Reviewed decision-maker handoff |
| Mermaid | Workflow and data-relationship diagrams |

## What this project demonstrates

- Building a multi-step prospecting process across separate GTM tools.
- Cleaning company records and using normalized domains to connect data.
- Finding people based on a defined set of buyer roles.
- Limiting enrichment to a controlled sample instead of spending credits across the full list.
- Keeping email availability separate from email validation.
- Preparing a structured list that another GTM team member can review.

## Limitations

- Email enrichment was run on 50 of the 130 discovered people, not the full people table.
- The 28 final records are curated selections; their email status must be read from the validation field.
- The initial ICP filters are sourcing criteria, not proof of fit for every company.
- No outbound campaign was run, so there are no reply, meeting, pipeline or revenue results to report.
- Provider coverage and enrichment results can be incomplete or out of date.

See [Validation and limitations](docs/validation-and-limitations.md).

## What I would improve next

1. Add explicit ICP-fit and disqualification reasons at the company level.
2. Store the source and validation status for each contact field.
3. Expand the email pilot in measured batches after checking credit cost.
4. Add repeatable checks for domain quality, role relevance and geography.
5. Document a CRM handoff step once the target CRM and required fields are defined.

## Repository guide

- [Workflow diagram](workflow.mmd)
- [Data architecture](data-architecture.mmd)
- [Data model](docs/data-model.md)
- [Validation and limitations](docs/validation-and-limitations.md)
- [Screenshot capture guidance](docs/screenshots/README.md)

## Privacy

Do not commit personal email addresses, phone numbers or private prospect details. Screenshots and sample exports should be redacted before they are added to this public repository.

---

**Project 01 · GTM Engineering Portfolio**

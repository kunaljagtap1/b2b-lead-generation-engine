# B2B Lead Generation Engine

A hands-on GTM Engineering portfolio project demonstrating a B2B prospecting workflow built with **Apollo, Clay, and Google Sheets**.

The workflow starts with company sourcing, standardizes company data, discovers relevant decision-makers, runs a limited email-enrichment pilot, validates email results, and organizes the final records in a masterlist.

> **Project scope:** This is a portfolio workflow demonstration using a fictional HR/recruitment SaaS use case. It is not a production campaign and no outreach-performance claims are made.

## Project snapshot

| Stage | Result |
|---|---:|
| Companies in Clay Company Table | 49 |
| People discovered in Find People table | 130 |
| Contacts included in the email-waterfall pilot | 50 |
| Records in the final Decision Makers masterlist | 28 |

**Important interpretation:** The Find People screenshot shows `50/130 rows`, meaning 50 rows are visible in the current view while the table contains 130 rows. The email waterfall was run on the first 50 contacts due to the available credit budget. The final masterlist contains 28 records. These are stage-specific counts, not a single conversion-rate funnel; the 28 records should not be described as 28 verified emails unless the validation-status field supports that claim.

## Business use case

Imagine an HR/recruitment SaaS company that wants to build a targeted B2B prospect list. The workflow is designed to identify organizations that fit an initial ICP and surface relevant people who may influence or own HR, talent acquisition, or company-level buying decisions.

### Initial ideal customer profile

- **Geography:** United States and United Kingdom
- **Company types:** IT services and software companies
- **Employee bands:** 11–50 and 51–200
- **Target roles:** Founders, CEOs, HR leaders, HR managers, and talent acquisition leaders

The ICP describes the intended targeting criteria. Always inspect the actual exported country and company fields before treating every record as a confirmed ICP match.

## Tools used

- **Apollo:** Initial company prospecting and CSV export.
- **Clay:** Company data cleaning, domain normalization, company lookup/enrichment, people discovery, and work-email waterfall.
- **Findymail:** Email validation step used in the workflow.
- **Google Sheets:** Final masterlist and review surface.
- **GitHub:** Documentation and portfolio presentation.
- **Canva:** Carousel design for project promotion.

No Python or SQL was used as part of the GTM workflow.

## Workflow

1. Source an initial company list in Apollo and export the records.
2. Import the company records into Clay.
3. Clean company names and normalize domains from website data using a formula column.
4. Use company lookup/enrichment to supplement company attributes.
5. Run Find People to identify relevant decision-makers.
6. Use company lookup data to associate people with company domains and LinkedIn company pages.
7. Run the work-email waterfall on the first 50 contacts as a credit-conscious pilot.
8. Validate the resulting email data using Findymail.
9. Route the selected records into the Decision Makers masterlist in Google Sheets.

See the architecture diagrams in [`diagrams/`](diagrams/).

## Architecture diagrams

### End-to-end workflow

```mermaid
flowchart TD
    A["Apollo: company prospecting"] --> B["CSV export"]
    B --> C["Clay: Company Table"]
    C --> D["Clean names and normalize domains"]
    D --> E["Company lookup / enrichment"]
    E --> F["Clay: Find People"]
    F --> G["130 people discovered"]
    G --> H["Select 50-contact pilot"]
    H --> I["Work-email waterfall"]
    I --> J["Findymail validation"]
    J --> K["Review and curate"]
    K --> L["28-record Decision Makers masterlist"]
    L --> M["Google Sheets"]
    M --> N["GitHub portfolio documentation"]
```

### Data architecture

```mermaid
flowchart LR
    A["Apollo company search"] --> B["Company CSV"]
    B --> C["Clay Company Table"]
    C --> D["Clean company name"]
    D --> E["Normalize company domain"]
    E --> F["Company lookup fields"]
    F --> G["Clay Find People"]
    G --> H["130 discovered people"]
    H --> I["50-contact email pilot"]
    I --> J["Work-email waterfall"]
    J --> K["Findymail validation"]
    K --> L["Curated 28-record masterlist"]
    L --> M["Google Sheets"]
```

## Data outputs

The project was organized into three working tables/exports:

| Output | Observed export size | Purpose |
|---|---:|---|
| Company Table | 49 rows | Cleaned and enriched company records |
| Find People | 50-row visible export; 130 rows in the Clay table | Decision-maker discovery results |
| Decision Makers | 28 rows | Final curated masterlist |

### Key fields

**Company Table** includes company name, employee count, industry, website, normalized/final domain, company LinkedIn URL, location, country, phone, technologies, revenue, industry codes, description, and founding year.

**Find People** includes first and last name, full name, personal LinkedIn URL, job title, company name/domain, country, and email/verification-related fields.

**Decision Makers masterlist** includes first name, last name, full name, job title, personal LinkedIn URL, company name, company domain, company LinkedIn URL, work email, and verification status.

## Credit-conscious execution

The initial Clay planning budget was 200 credits. The work-email waterfall was intentionally limited to the first 50 contacts rather than being run across all 130 discovered people.

The original planning allocation was:

| Workstream | Planned credits |
|---|---:|
| Initial testing | 20 |
| Enrichment | 60 |
| Email operations | 40 |
| Troubleshooting | 30 |
| Reserve | 50 |
| **Total planned** | **200** |

These figures were a planning allocation, not an audited statement of actual credit consumption.

## Diagrams

- [End-to-end workflow](diagrams/workflow.mmd)
- [Data architecture](diagrams/data-architecture.mmd)

GitHub can render Mermaid diagrams directly in Markdown when embedded in a `.md` file. The `.mmd` files are also included as standalone source files.

## Screenshots

The repository includes the Company Table screenshot supplied for this documentation pass.

Add the actual screenshots for the remaining stages before publishing:
- `screenshots/find-people.png`
- `screenshots/decision-makers-masterlist.png`

Do not use mock screenshots. If the screenshots contain personal contact information, blur or redact it before making the repository public.

## Limitations and interpretation

- Email enrichment was run on a 50-contact pilot cohort, not all 130 discovered people.
- The final masterlist contains 28 rows; it is a curated output, not evidence that every discovered person received an email.
- The project does not report reply rates, meetings booked, pipeline generated, or revenue impact because no campaign outcome data was part of this workflow.
- Email verification outcomes should be described using the actual `Verified` field values. Do not claim a 100% verification rate without calculating it from the complete final dataset.
- The 200-credit allocation was a plan; actual Clay credit usage should only be stated if confirmed in Clay usage history.

## What this project demonstrates

- Building a multi-step B2B prospecting workflow.
- Cleaning and normalizing company data.
- Connecting company records with people records.
- Discovering decision-makers by role.
- Managing enrichment scope under a limited credit budget.
- Validating email data and structuring a final masterlist.
- Documenting a GTM workflow with clear stages, outputs, and limitations.

## Future improvements

1. Expand email enrichment beyond the initial 50-contact pilot when credits are available.
2. Add explicit ICP-fit and exclusion-reason fields.
3. Add deduplication checks for people and company domains.
4. Track email-validation categories separately (for example, valid, invalid, risky, or unknown) if those categories are available in the validator output.
5. Add a repeatable QA checklist for country, role, company size, and domain completeness.
6. Connect the masterlist to a documented outreach-ready handoff process.

## Repository structure

```text
b2b-lead-generation-engine/
├── README.md
├── diagrams/
│   ├── workflow.mmd
│   └── data-architecture.mmd
├── screenshots/
│   ├── company-table.webp
│   ├── find-people.png                 # add actual screenshot
│   └── decision-makers-masterlist.png # add actual screenshot
├── sample-data/
│   └── README.md
└── docs/
    ├── canva-carousel.md
    └── linkedin-announcement.md
```

## Privacy note

Before publishing, remove or anonymize personal emails, phone numbers, and any prospect-level data that should not be publicly exposed. Prefer a small, redacted sample over uploading the full contact database.

# B2B Lead Generation Engine

> A no-code B2B prospecting workflow that turns an ICP-defined company list into a curated decision-maker masterlist using Apollo, Clay, Findymail and Google Sheets.

## Overview
This project demonstrates how a GTM Engineer can connect company sourcing, data normalization, people discovery, email enrichment, validation and structured handoff into one repeatable workflow.

The system answers: which companies fit the initial targeting criteria; can company records be standardized; which people hold relevant roles; which contacts can enter a credit-conscious enrichment pilot; and how can reviewed records be handed off cleanly?

**Scope:** Portfolio workflow demonstration using a fictional HR/recruitment SaaS use case. It is not a production campaign, and no outreach-performance or revenue claims are made.

## Business problem
A raw prospect list is not yet a usable GTM asset. Sales teams need clean account records, relevant people, checked contact data and a consistent handoff format. This project builds that foundation while controlling enrichment spend.

## Target ICP

| Attribute | Target |
|---|---|
| Geography | United States and United Kingdom |
| Company categories | IT services and software |
| Employee bands | 11–50 and 51–200 |
| Target personas | Founders, CEOs, HR leaders/managers, Talent Acquisition leaders |

The ICP describes the intended search criteria. Individual records should still be checked against their actual company attributes before outreach.

## Solution architecture

~~~mermaid
flowchart TD
 A["Apollo company prospecting"] --> B["Company CSV export"]
 B --> C["Clay company table"]
 C --> D["Clean names and normalize domains"]
 D --> E["Company enrichment / lookup"]
 E --> F["Clay Find People"]
 F --> G["130 discovered people"]
 G --> H["Select 50-contact pilot"]
 H --> I["Work-email waterfall"]
 I --> J["Findymail validation"]
 J --> K["Review and curate"]
 K --> L["28-record decision-maker masterlist"]
 L --> M["Google Sheets handoff"]
~~~

## GTM workflow
1. **Source accounts:** Find companies in Apollo using target geography, industry and employee bands.
2. **Preserve source data:** Import the export into Clay and retain the original table.
3. **Normalize company data:** Clean company names and isolate normalized domains.
4. **Enrich accounts:** Use company lookup/enrichment to supplement account attributes.
5. **Discover personas:** Run Clay Find People for founder, executive, HR and talent acquisition roles.
6. **Run a bounded email pilot:** Apply the work-email waterfall to the first 50 contacts, not the full 130-person table.
7. **Validate:** Use Findymail to validate the resulting email records.
8. **Curate and hand off:** Review the output and organize selected records in Google Sheets.

## Results

| Workflow stage | Observed result |
|---|---:|
| Company Table | 49 company rows |
| Find People table | 130 people discovered |
| Email-waterfall pilot | 50 contacts |
| Decision Makers masterlist | 28 records |

These are stage-specific counts, not a single conversion funnel. The 28 masterlist records must not be described as 28 verified emails unless actual validation-status values support that statement.

## Data model
- **Company layer:** company name, cleaned name, employee count, industry, website/domain, LinkedIn company URL and geography.
- **People layer:** name, title, personal LinkedIn URL, company association and available contact fields.
- **Handoff layer:** selected contact identity, role, company, domain, LinkedIn references, work email and validation status.

## Tools and technology
- **Apollo:** initial company sourcing and export.
- **Clay:** cleanup, domain normalization, company lookup, people discovery and email waterfall.
- **Findymail:** email validation.
- **Google Sheets:** reviewed decision-maker masterlist.
- **GitHub / Mermaid:** technical documentation and architecture.
- **Canva / LinkedIn:** portfolio communication assets.

## Credit-conscious design
The email waterfall was intentionally limited to 50 of the 130 discovered people because of the available credit budget. The 200-credit allocation discussed during planning was a budget plan, not an audited actual-usage report.

## Limitations and assumptions
- Email enrichment was not run across all 130 people.
- The final 28-row masterlist is curated output; it does not prove all 130 people had email addresses.
- Email validity must be reported from the actual validation field, not inferred from the presence of an email.
- No campaign, reply-rate, meeting, pipeline or revenue outcomes were measured.
- ICP filters are sourcing criteria, not proof that every record is a perfect fit.

## What this project demonstrates
Multi-stage B2B prospecting workflow design; company data cleanup and domain normalization; company-to-person association; persona-based contact discovery; credit-aware enrichment; validation-aware handoff and honest reporting.

## Future improvements
1. Expand email enrichment to additional contacts when credits are available.
2. Add explicit ICP-fit and disqualification-reason fields.
3. Add repeatable QA checks for domains, role relevance and geography.
4. Quantify email-validation categories from the full export.
5. Add CRM routing and a documented outreach handoff.

## Repository guide
- [Workflow diagram](workflow.mmd)
- [Data architecture](data-architecture.mmd)
- [Data model](docs/data-model.md)
- [Validation and limitations](docs/validation-and-limitations.md)
- [Screenshot guidance](docs/screenshots/README.md)

## Privacy
Do not publish personal emails, phone numbers or private prospect-level information. Use redacted screenshots and small, anonymized samples where necessary.

---
**Project:** GTM Engineering Portfolio — Project 01
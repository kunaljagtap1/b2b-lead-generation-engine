# Data Model — B2B Lead Generation Engine

## Company records
The company table is the account foundation. Core fields include company name, cleaned company name, website, normalized domain, industry, employee size, geography and company LinkedIn URL.

**Primary matching key:** normalized company domain, where available.

## People records
The Find People stage returns person-level records associated with companies. Relevant fields include first and last name, full name, job title, personal LinkedIn URL, company name/domain and available email fields.

Target persona groups: Founder / CEO; HR leadership and management; Talent Acquisition leadership.

## Decision-maker handoff
The final Google Sheets masterlist contains selected decision-maker records and relevant company context. Email and verification fields should retain the actual validator status.

~~~mermaid
erDiagram
 COMPANY ||--o{ PERSON : has
 PERSON ||--o| MASTERLIST_RECORD : selected_into
 COMPANY {
   string company_name
   string normalized_domain
   string industry
   string employee_band
   string country
 }
 PERSON {
   string full_name
   string job_title
   string linkedin_url
   string work_email
   string validation_status
 }
 MASTERLIST_RECORD {
   string company_domain
   string contact_name
   string role
   string email_status
 }
~~~

## Data-quality rules
- Prefer normalized domain for company matching.
- Keep original source fields where possible.
- Do not treat a missing email as a failed company fit.
- Do not treat a populated email field as verified unless the validator status says so.
- Avoid publishing personal contact data in a public repository.

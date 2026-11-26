# Data schema (generalised)

Design reference for the private CRM. Table and field names follow the real design; industry-specific value lists and one partner-specific field name have been replaced with generic ones. Patterns borrowed from mature CRMs: separate objects for companies / contacts / opportunities / activities (HubSpot "associate records"), a leads inbox before opportunities (Pipedrive "Leads Inbox"), domain/email de-duplication on import (HubSpot "deduplication"), and separate *matching* vs *duplicate* rules (Salesforce "Duplicate Management").

```mermaid
erDiagram
  users ||--o{ companies : owns
  companies ||--o{ contacts : "primary company"
  companies ||--o{ activities : timeline
  companies ||--o{ tasks : "next steps"
  companies ||--o{ evidence : sources
  companies ||--o{ contact_channels : "public inbox / form"
  companies ||--o{ outreach_drafts : "unsent messages"
  companies ||--o{ opportunities : has
  companies |o--o{ companies : "parent / subsidiary"
  contacts ||--o{ activity_contacts : ""
  activities ||--o{ activity_contacts : ""
  outreach_drafts ||--o{ draft_revisions : "earlier versions"
  audit_events }o--|| users : actor
```

Every business table also has: `id` (ULID), `created_at/by`, `updated_at/by`, `version` (optimistic lock), `deleted_at` (soft delete). Times are stored in UTC.

## companies — the lead

| Field | Notes |
|---|---|
| `display_name`, `legal_name` | Legal name only when confirmed — never guessed |
| `website`, `normalized_domain` | Domain lower-cased without `www.`/path; indexed but **not unique** (subsidiaries can share a domain) |
| `parent_company_id` | Group / subsidiary relation |
| `hq_country`, `markets`, `region`, `timezone` | HQ country (ISO code) is separate from markets served |
| `account_type` | `distributor_agent` · `manufacturer` · `brand` · `service_provider` · `competitor` · `unknown` |
| `segments`, `applications` | Multi-value; value lists maintained in settings |
| `fit_category` | `A` strong fit · `B` plausible · `C` not this round · `U` unverified |
| `fit_reason`, `unknowns` | Stored **separately**: why it fits vs. what we don't know |
| `priority`, `research_confidence` | high / medium / low — a ranking judgement, never a fake win-probability |
| `lead_status`, `status_reason`, `on_hold_until` | See status model in the README |
| `do_not_contact`, `reference_account`, `exclusion_reason` | Independent flags, not statuses |
| `partner_overlap` | `unknown` · `pending` · `checked_clear` · `overlap` — checked against the partner's existing customers before first contact |
| `owner_id`, `next_action`, `next_action_due` | "Next step" is a projection of the latest open task |
| `sourced_by_id`, `sourced_at`, `source_batch_id` | Who found the company, when, in which batch |

## contacts

| Field | Notes |
|---|---|
| `company_id` | Required — no contact without a company |
| `full_name`, `job_title`, `function` | Only with a source; `function` ∈ management / business_development / product_technical / r_and_d / procurement / other |
| `email`, `email_normalized` | Unique when present; shared/department inboxes are attached to the **company**, not to a person |
| `email_status`, `email_status_at`, `email_source` | Provider's verification status kept as-is; "verified" ≠ consent |
| `linkedin_url`, `country`, `timezone` | Contact location separate from company HQ |
| `contact_status` | not_contacted · contacted · replied · bounced · left_company |
| `do_not_contact` | Flag |

## activities — things that actually happened

`type` ∈ email_out · email_in · linkedin_out · linkedin_in · call · meeting · note · handoff · status_change · import · merge. Plus `occurred_at/tz`, `subject`, `summary`, `outcome` (interested / not_now / not_relevant / referral / auto_reply / bounced / no_show / held), meeting fields, and `system=1` for system-generated rows that users cannot edit.

**Drafts are not activities.** A draft becomes an `email_out` activity only when someone marks it as sent.

## contact_channels, outreach_drafts, draft_revisions

- `contact_channels`: company-level public routes — `route_type` (email / contact_form), `email` or `form_url`, `source_url`, `checked_on`, `email_status`, `delivery_tested`. Not attached to any individual.
- `outreach_drafts`: `company_id`, `subject`, `body`, `internal_rationale` (why this angle — never sent), `evidence_url`, `revision`, `review_status` (starts as pending partner review), `review_comment`, `reviewed_by/at`.
- `draft_revisions`: every earlier subject/body per revision, so review comments always refer to a specific version.

Reviewing never changes the company's status and never creates an activity.

## evidence

`company_id`, `url`, `excerpt`, `source_kind` (official_site / data_provider / linkedin / news / association / other), `researched_on`, `batch_id`. A data-provider page is labelled as such — never passed off as the company's own site.

## tasks, opportunities, audit

- `tasks`: title, due date, assignee, status (open / done / cancelled). Overdue = open and past due. Completing a task prompts for the next one.
- `opportunities`: created only once a company is interested — so candidates don't become fake deals.
- `audit_events`: append-only; entity, action (create / update / delete / restore / merge / import / rollback), field-level before → after, actor, batch.

## Import rules

1. Preview → field mapping → confirm. Every row gets a batch ID.
2. Match keys: external source ID, research ID, normalised domain, normalised work email. Blank values are never match keys.
3. Same batch twice → no duplicates. Blank never overwrites a value. Status never moves backwards. Research imports are capped at `ready_to_contact`.
4. Name similarity only warns; different legal entities are never auto-merged.
5. Counts of created / updated / skipped / errored rows are shown — nothing is silently dropped.

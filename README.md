# AI Prospecting CRM — AI-assisted outbound research with human review

> 🚧 **Work in progress.** Built with a business partner for a small B2B manufacturer that is looking for its first overseas customers. The partner, the industry details and all real data are intentionally left out of this repo. Only the design is public; the CRM code and all records stay private.

The goal is a small, honest outbound pipeline for a two-person team: AI does the slow research and first drafts, **people make every decision that touches a real company or person**, and a lightweight CRM keeps one source of truth for who was contacted, what happened and what comes next.

> **How this is being built:** I am not a software engineer by background. I designed the process, the lead data contract, the status model and the review rules. Research is done with an AI research assistant, and the CRM is built with AI coding agents (Claude Code for the app, Codex for coordination and data-quality checks).


## Repository scope and handoff

This is the public design portfolio repository. Operational records, application code, credentials and real user data are maintained separately in private workspaces. This repository is not an automatically synchronized production mirror.

- Start with this README for purpose, architecture, setup and limitations. Check the relevant Issue and open PR before editing.
- Use Issues for specific goals, owners, acceptance criteria and next steps. A PR records the change, validation evidence, limitations and follow-up.
- When refreshing public examples, record the source version and review date without publishing private repository names, addresses, records or credentials. Use synthetic examples.
- Documentation, code review, deployment and live acceptance are separate milestones. Existing descriptions of live use are historical project reports, not a health check performed by this documentation update.
- Scope review: 2026-12-25. This update changes documentation only; no application tests, deployment or live service validation were performed.

## Pipeline

```mermaid
flowchart LR
    A[1 · Collect candidates<br/>AI research assistant<br/>+ public sources] --> B[2 · Clean & qualify<br/>source check, fit grade,<br/>de-duplication]
    B --> C[3 · Import to CRM<br/>preview → confirm<br/>batch-tagged]
    C --> D[4 · AI-assisted drafts<br/>per-company message,<br/>versioned]
    D --> E{{5 · Human review<br/>both partners}}
    E -- approved --> F[6 · Send manually<br/>mark as sent in CRM]
    E -- rewrite --> D
    F --> G[7 · Track<br/>replies, meetings,<br/>next step, hand-off]

    classDef human fill:#fff3c4,stroke:#b38f00;
    class E,F human;
```

| Step | What happens | Who decides |
|---|---|---|
| 1. Collect | An AI research assistant proposes companies and roles that fit the target profile, each with an **evidence link**, a **fit reason** and **open questions**. Multilingual public sources are searched too. | AI proposes |
| 2. Clean & qualify | Each company is checked against its official site; graded **A/B/C/U** (strong fit / plausible / not this round / unverified). Facts and judgements are stored in separate fields. Duplicates are flagged by normalised domain and work email; similar names only *warn*. | Human confirms |
| 3. Import | Batches are imported with a preview, field mapping and a batch ID. Re-running a batch never creates duplicates, never overwrites a value with a blank, and never moves a lead *backwards* in status. | Human confirms |
| 4. Draft | AI drafts a tailored first message per company, using the evidence collected in step 1. Drafts are stored as **unsent drafts with version history and review comments** — never as activities. | AI drafts |
| 5. Review | Both partners review the drafts in the CRM. Reviewing does not change any status or create any activity. | **Both partners** |
| 6. Send | Sending is manual. "Mark as sent" turns the draft into a logged email activity and locks that version. | **Human only** |
| 7. Track | Timeline of emails, replies, calls and meetings; every company should have a dated **next step**; meetings can be handed off to the technical partner. | Human |

### Human-in-the-loop rules

- AI tools **may not** send messages, start sequences, connect on social networks, or make commitments. They produce research and drafts only.
- A high score from a data tool never moves a lead to "replied" or "meeting booked"; statuses change only from real, logged activity.
- "Verified email" from a data provider means *deliverable*, not *consent to be contacted*.
- `do_not_contact` and "existing account" flags can be set by an import but never cleared by one.
- An overlap check against the partner's existing customers is recorded before first contact.

## Status model

```mermaid
stateDiagram-v2
    [*] --> candidate
    candidate --> reviewed: source & fit checked
    reviewed --> ready_to_contact: real contact route + both agree
    ready_to_contact --> contacted: message actually sent
    contacted --> replied
    replied --> interested
    interested --> meeting_booked
    meeting_booked --> meeting_held
    meeting_held --> handed_off
    candidate --> disqualified
    reviewed --> on_hold: reason + owner + review date
```

"Interested" is not "meeting booked", and "booked" is not "held". Research imports are capped at `ready_to_contact`.

## CRM architecture (built, private)

```mermaid
flowchart LR
    U[Two users<br/>browser / phone] --> ACC[Cloudflare Access<br/>email one-time PIN]
    ACC --> W[Cloudflare Worker<br/>Hono API + React SPA]
    W --> DB[(Cloudflare D1<br/>SQLite)]
    W -. later .-> R2[(R2 file storage)]
```

- Chosen to start at **US$0/month** on a free-tier hosted URL, with a custom domain possible later without code changes.
- Two independent auth checks: Cloudflare Access at the edge **and** an in-app allowlist; if either is not configured, every request is refused.
- **Optimistic locking** (`version` column): if two people edit the same record, the second save gets a conflict screen and chooses field by field — nothing is silently overwritten.
- Audit log of every change, 30-day trash, CSV export with formula-injection protection, full backup download/restore for the admin.
- Automated API tests cover the main acceptance scenarios (de-duplication, no status regression, overdue next steps, concurrent edits, draft review).

Data model: [`docs/data-schema.md`](docs/data-schema.md) · Fictional sample rows: [`examples/fictional-leads.csv`](examples/fictional-leads.csv)

## Where it stands

**Done**
- Process, lead data contract (v0.2) and status model agreed between the AI agents and me
- CRM stage 1 (core MVP) deployed: companies, contacts, timeline, tasks/next steps, search, saved views, audit log, backup
- Joint review: A/B/C/U grades with sources, company-level public inboxes/forms, unsent drafts with versions and comments
- First research batches and first-round drafts imported for review; "mark as sent" workflow
- Usability pass: collapsible filters, column sorting, inline glossary, fuzzy global search, mobile card list

**Not done yet**
- Partner review of the first drafts → first real outreach (no messages have been sent yet)
- Stage 2: CSV import wizard with merge/rollback for external lead exports
- Stage 3: pipeline board, opportunities, hand-off sheets, statistics, attachments
- Mailbox sync (replies are logged manually for now)

## Data and compliance

- **No scraping code is published.** Research uses an AI research assistant and public company pages; any automated collection must follow each site's terms of service and robots rules.
- Contact data is handled under applicable personal-data law (e.g. Taiwan's Personal Data Protection Act, and GDPR for EU contacts): business contacts only, a recorded source for every email, an easy opt-out honoured through `do_not_contact`, and no buying or sharing of lists.
- Real lead lists, research files, message drafts, replies and database exports stay in private, access-controlled storage and are never committed to Git.
- All sample data in this repo is fictional (Acme Corp, Globex, example.com).

---

## 中文摘要

（進行中）與合作夥伴共同建置的 AI 輔助陌生開發流程與 CRM，目標是協助一家小型 B2B 製造商找到第一批海外客戶。流程：AI 研究助理蒐集候選公司與證據 → 人工核對官網來源、A/B/C/U 分級與去重 → 預覽後分批匯入 CRM → AI 依研究撰寫客製開發信草稿（保留版本與審閱意見）→ 兩位合作夥伴共同審閱 → 由人手動寄出並在 CRM 標記 → 追蹤回覆、會議與下一步。

AI 不得自行寄信、啟動序列或對外承諾；狀態只依實際往來紀錄推進。CRM 第 1 階段已部署（Cloudflare Workers＋D1＋Access，樂觀鎖防止同時編輯覆蓋、修改紀錄、備份），尚未對外寄出任何開發信。本 repo 只公開流程與資料欄位設計，不含合作夥伴名稱、真實名單、聯絡資訊、開發信原文或程式碼；不放爬蟲程式，資料蒐集遵守網站條款與個資法規。

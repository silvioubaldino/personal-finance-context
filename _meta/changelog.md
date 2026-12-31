---
id: META-changelog
type: meta
title: Changelog do repo de contexto
status: approved
updated: 2026-12-29
owner: Silvio Ubaldino
---

# Changelog — Context

All notable changes to the shared docs (PROD, REQ, AYD, ROAD, decisions) are documented
here — **what** changed in each of them, so the living docs have a trail of edits. The
**why** is not repeated here: it lives inside the doc that changed (an AYD states its own
rationale, a PDR/ADR *is* the rationale).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this
repo adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Policy**:
- **Order:** most recent on top; new entries go **above** the previous ones.
- **Unreleased:** unreleased work accrues under `## Unreleased` (always the top block), with
  no date/version. On the PRs, `## Unreleased` becomes `## [dd-MM-yyyy - vX.Y.Z]`
  (SemVer) and a new empty `## Unreleased` is opened above it.
- **One line per PR, ≤350 characters:** each PR adds a **single line**, at most 350
  characters, stating **what** changed — never the how or the why (implementation details,
  rationale, and docs-framework mechanics stay out); reference the PR (e.g. `[PR#02](url)`).
  The line **may omit SPEC/PLAN additions** (tracked by their own files/git): if a PR only
  adds a SPEC/PLAN, summarize the feature they open.

## Unreleased

- Updated AYD-008: the AI assistant can create monthly recurring movements on wallets, with preview, confirmation and duplicate protection [PR#39](https://github.com/silvioubaldino/personal-finance-context/pull/39)
- Added PDR-002: a negative wallet balance no longer blocks payments, transfers or invoices; updated AYD-005, AYD-007 and AYD-011 accordingly, and defined the planning write rules the web needs on v2 [PR#37](https://github.com/silvioubaldino/personal-finance-context/pull/37)
- Updated AYD-008: OAuth authorization responses identify the issuer (`iss`, RFC 9207), so ChatGPT can use its stable callback [PR#36](https://github.com/silvioubaldino/personal-finance-context/pull/36)
- Updated AYD-008: on credit card movements the AI assistant takes the direction from the `amount` sign, so refunds read as income and keep their direction when edited [PR#35](https://github.com/silvioubaldino/personal-finance-context/pull/35)
- Added AYD-014: money becomes integer cents in the database, API, web and mobile; every money field gains a `_cents` pair, current fields stay for installed apps, and AI assistants keep amounts in reais [PR#34](https://github.com/silvioubaldino/personal-finance-context/pull/34)
- Updated AYD-013: invoice refunds stay in expense categories (app and AI assistant), statement suggestions that contradict the line direction are dropped, `classify` accepts an optional `source_type`, and the sign diagnosis is recorded [PR#32](https://github.com/silvioubaldino/personal-finance-context/pull/32)
- Updated AYD-012: the import confirm no longer holds the review screen, web and mobile announce the outcome with a global notice, and a new import waits for the one being sent [PR#31](https://github.com/silvioubaldino/personal-finance-context/pull/31)
- Updated AYD-011: cards with a negative limit stay editable and the mobile card list stops discounting the invoice twice [PR#30](https://github.com/silvioubaldino/personal-finance-context/pull/30)
- Added AYD-009 to AYD-013, import fixes: idempotent and atomic confirm for invoices and statements, batch writes, card limit and wallet balance no longer block imports, web and mobile handle an unanswered confirm safely, credits keep their direction [PR#27](https://github.com/silvioubaldino/personal-finance-context/pull/27)
- Updated AYD-008: AI connections use the same plan as the app (Firebase `plan` claim, 1-minute cache) instead of the active subscription record [PR#26](https://github.com/silvioubaldino/personal-finance-context/pull/26)
- Started AYD-008 phase 5: AI assistants import bank statements and card invoices the user attaches in the chat; the app's import rules apply (duplicates skipped, category from history, invoice and installment rules), with a line-by-line preview, all or nothing [PR#25](https://github.com/silvioubaldino/personal-finance-context/pull/25)
- Started AYD-008 phase 4: AI connections open to every user; "Connect your AI" guide on web settings, a public page and mobile; public connect info endpoint; explicit tool hints; no plan upsell in AI answers; directory listing kit; privacy policy covers AI connections [PR#24](https://github.com/silvioubaldino/personal-finance-context/pull/24)
- Started AYD-008 phase 3: 30 s refresh grace, recent login (5 min) to approve, push per new connection, Origin check, CORS, per-IP rate limits (IPv6 per /64, 20 unused clients); disconnected assistants with activity listed for 12 months; daily write quota holds under simultaneous confirms; overdue previews marked expired [PR#23](https://github.com/silvioubaldino/personal-finance-context/pull/23)
- Started AYD-008 phase 2: AI assistants add and edit movements, internal transfers and estimates with a server-written preview and explicit confirmation, under daily quotas; users see each connection's write activity in the web and mobile apps; every phase ships to production behind the beta flag; without a wallet, writes use the user's only wallet (a stored default wallet is open question Q8); installments split the total evenly with a warning when cents do not add up; phase 3 lists disconnected assistants with their activity [PR#22](https://github.com/silvioubaldino/personal-finance-context/pull/22)
- Started AYD-008 phase 1: AI assistants connect through OAuth with a consent screen on the web app and read the user's finances; access is beta-gated per user and connections are revocable [PR#21](https://github.com/silvioubaldino/personal-finance-context/pull/21)
- Added AYD-008: users connect Personal Finance to their own AI assistant (Claude, ChatGPT, Gemini) to read, add and edit their finances; every write is previewed and only applied after explicit confirmation, nothing is deleted, and connections and their activity are reviewable and revocable in the app; added RF-15.
- Updated AYD-007: the card invoice import tells the previous invoice payment from an advance by the amount effectively paid of the previous invoice in the app, no longer by date [PR#18](https://github.com/silvioubaldino/personal-finance-context/pull/18)
- Added AYD-007: credit card invoice advance payments (paying part of an open invoice before
  settling it), covering api, web and mobile; card payments in a bank statement import become
  the invoice's payment, and the card invoice import filters every payment line.
- Added SPEC-001 in api, web and mobile for AYD-004 (invoice import), now covering the whole design: the api extracts and persists a credit card invoice reusing the existing invoice rules, the previous invoice's payment and installments belonging to later invoices are flagged instead of silently dropped, and installments already registered in the app are linked and repriced instead of duplicated; web and mobile review the extracted items, show the invoice metadata and every non-fatal warning, and let the user reinclude a flagged item or accept, undo and set an installment link by hand. AYD-004 also gained the optional `credit_card_id` on `/extract` (without it the server cannot derive the invoice period or search existing series, so the enrichment degrades and `confirm-invoice` reapplies the rules defensively), restricted the future-competence rule to installments so an ordinary purchase dated after the closing day still reaches the next invoice, and corrected the credit-limit error name. Open items found while reading the code — a positive refund classified as income, plan limits not applied to invoice import, `invoice_id` overriding date-based invoice resolution, a paid invoice aborting the import midway, correction reimports and the interaction with invoice payment in AYD-003 — are recorded as questions, not implemented.
- Updated AYD-003 (financial analytics): the client-side actions of the 24/Aug/2026
  divergence are done on web and mobile — positive categories no longer render as spending
  bars and the card total comes from the expense KPI; only the api action is still open.
- Added AYD-006 (import fallback category): uncategorized inflows from a statement import no
  longer land in an expense category — the fallback now has an income flavor, chosen by sign
  at write time, plus a backfill for the rows already stored. User-facing numbers change.
- Updated AYD-003 (financial analytics): recorded the category-total divergence — the client
  totals expenses from the KPI instead of the drawn bars, and signals categories omitted for
  closing positive.
- Updated AYD-003 (financial analytics): pinned the payload's reconciliation invariants —
  expenses by category, the monthly series and the KPIs must add up to the same totals, and a
  category whose period closes positive stays in the array.
- Updated AYD-003 (financial analytics): the money aggregates now use AYD-005's canonical
  realized cut — the credit card is counted once, itemized by its real categories, and
  "Realizado" is the plain paid sum. User-facing numbers change.
- Updated AYD-003 (financial analytics): recorded the web as implemented and restated the
  screen as five visualizations plus KPIs in the shipped order.
- Updated AYD-005 (planning): fixed two claims that did not match the server — a card item
  counts in its Invoice's due-date month and is born unpaid.
- Added AYD-005: internal transfer between wallets design, covering api, web and mobile.
- Updated AYD-003 (financial analytics): added a Month option to the period scope toggle.
- Updated AYD-003 (financial analytics): documented the Year/Quarter scope toggle.
- Updated AYD-003 (financial analytics): added a yearly expense-by-category breakdown.
- Updated AYD-003 (financial analytics): replaced the period KPIs with total income/expense,
  added credit card invoice totals by card and an expense distribution by weekday, and
  added currency axes to the money charts.
- Updated AYD-002 and ARCH (observability): unified web and mobile telemetry onto a single
  ingestion contract and updated the architecture diagram.
- Added AYD-004: credit card invoice import design, covering api, web and mobile.
- Added AYD-003: financial analytics design, covering api, web and mobile.
- Added AYD-002: monitoring and observability design, covering api, web and mobile.
- Filled in GLO, PROD-001, REQ-001 and ARCH from product and code analysis.
- Documentation initialized from the scaffold.

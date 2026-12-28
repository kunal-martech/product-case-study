# Product requirements: AI Search Visibility Auditor

**Owner:** Kunal Yadav · **Status:** v2.1 shipped · **Last updated:** November 2026

## Problem

Agency marketers can't easily tell whether search engines and AI assistants (ChatGPT search, Perplexity, Claude, Google's AI answers) can reach and read their clients' websites. Firewall defaults can block AI crawlers without anyone choosing to, and standard audits miss this because they only read the site's rules file.

## Goals

1. Tell a non-technical marketer, in under a minute, which client sites have a visibility problem and what to ask the developer to change.
2. Catch new problems on client sites before the client does.
3. Give the agency a credible reason to contact prospects.

## Non-goals (this release)

- Crawling every page of a site
- Ranking positions or keyword tracking
- A hosted, multi-user version
- Fixing problems automatically

## Users

| User | Need | Success looks like |
|---|---|---|
| Agency marketer | Daily answer: which sites need attention, and why | Opens the alert, understands it, forwards the fix without asking anyone |
| Agency owner / sales | A reason to call a prospect | A ranked list with a pitch they would actually send |

## User stories and acceptance criteria

| # | Story | Acceptance criteria |
|---|---|---|
| 1 | As a marketer, I paste a list of sites and see which need help. | Sites typed in different ways (www, http, capitals, trailing slash) are checked once. Results sorted worst first. Each site shows a Google score and an AI-search score. |
| 2 | As a marketer, I understand each problem without technical knowledge. | Every failed check has a plain "what to do" sentence. No error message shows code or a technical exception. |
| 3 | As a marketer, I trust the results. | Pages behind bot protection are reported as "could not be read" and never scored. Crawler rules are read the way Google documents them. Only crawlers that affect visibility change the score. |
| 4 | As a marketer, I'm told when something changes, and only then. | Each run compares with the previous run; an alert fires when a site can't be reached, a check gets worse, or the score drops by 5 or more. Response time alone never alerts. |
| 5 | As a salesperson, I can contact a prospect with specifics. | A pitch email built from the site's top issues, worded for the number of issues found; no pitch when nothing needs fixing. |
| 6 | As an agency, client data stays private. | Runs on the agency's own computer; nothing is uploaded; the app refuses requests from other websites and private network addresses. |

## Requirements

**Must have (shipped):** 26 scored checks across Google basics and AI search; live per-crawler test; crawler roles per vendor documentation; bot-protection detection; monitor with alert rules (daily schedule built, not switched on yet); CSV export; pitch email; plain-language messages; automated tests.

**Should have (shipped):** local API for automation (n8n email alerts); score history per site.

**Could have (deferred):** real-user speed data from Google (needs an API key); several pages per site; PDF client report.

## Success metrics

See [metrics.md](metrics.md). Launch bar: zero open critical or high findings, every live alert confirmed true by hand.

## Risks

| Risk | Mitigation |
|---|---|
| Wrong finding reaches a client or prospect | Refuse unreadable pages; verify against official docs; label estimates as estimates |
| Alert fatigue | Ignore noisy signals (response time); alert only on change |
| Crawler test from one computer differs from real crawler traffic | Say so in every result; confirm by hand before acting |
| Vendors change crawler names | Crawler list kept in one place with links to each vendor's page |

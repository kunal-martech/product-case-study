# Metrics

## North star

**Client problems caught before the client noticed.** It measures the job the product is hired for: protecting the agency's clients and reputation. Counted when an alert leads to a confirmed problem that the client had not reported.

| Period | Value | Evidence |
|---|---|---|
| Re-run six days after a clean check | 2 | Two client sites refusing Perplexity's crawler; both confirmed by hand |

## Input metrics (what drives the north star)

| Metric | Definition | Now | Target |
|---|---|---|---|
| Sites monitored | Client sites in the watchlist | 16 | All 22 clients (6 websites still to add) |
| Run time | Time for a full check of every monitored site | 18 seconds for 16 sites | Under 60 seconds at 50 sites |
| Coverage | Scored checks per site | 26 | Add several pages per site |
| Alert-to-fix rate | Share of alerts that lead to a fix within 7 days | Not measured yet | 50% |

## Quality and guardrail metrics

| Metric | Why it matters | Now |
|---|---|---|
| Alert precision | A false alert teaches the user to ignore the tool | One false "can't reach site" alert in early testing (a one-off empty response), fixed with an automatic retry; every alert since confirmed true |
| False alarms | Alert fatigue | 0 in the 3 runs since response time was removed from alerts |
| Unreadable pages scored | A wrong score is worse than no score | 0: refused by design and covered by tests |
| Open critical/high defects | Release bar | 0 at v2.1 |
| Automated tests | Protects fixed behaviour | 54 today (49 at v2.1) |

## Business metrics (next)

| Metric | Plan |
|---|---|
| Reply rate on audit-based pitches | Send 20, compare with our usual cold email |
| Weekly active users | After validation with marketers outside the agency |

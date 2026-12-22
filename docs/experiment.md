# Experiment I would run: audit-based pitches vs our usual cold email

> **Status: plan only. This experiment has not been run, and no results exist yet.** It is the next step listed in section 8 of the [case study](../README.md).

## Question

Does a pitch built on a prospect's own audit findings get more replies than the agency's usual cold email? This decides whether lead generation is worth building out (team version, more checks) or whether the product should stay a client-monitoring tool.

## Hypothesis

A cold email that names 2-3 specific, verified problems from the prospect's own website (for example "Perplexity's crawler is turned away by your firewall") will get a higher positive-reply rate than our standard cold email, because it shows the work before asking for anything.

- **H0:** positive-reply rate is the same for both emails.
- **H1:** the audit-based email has a higher positive-reply rate.

## Metrics

| Type | Metric | Definition |
|---|---|---|
| Primary | Positive-reply rate | Replies asking for a call, a quote or the full report, divided by emails delivered, counted 14 days after sending |
| Secondary | Any-reply rate | All human replies (including "no thanks") / delivered |
| Secondary | Meetings booked | Calls held within 30 days |
| Secondary | Prep time per email | Minutes to prepare each email, to price the extra effort |

## Design

- **Unit:** one prospect business (one website).
- **Population:** prospects from the tool's lead list that the agency would contact anyway. Exclude sites the tool could not read (bot protection), so every audit email is based on a real, scored page.
- **Assignment:** randomise prospects 50/50 into control (usual cold email) and treatment (audit-based email). Stratify by industry and by the tool's lead score, so both groups get a similar mix of "needs a lot of help" and "nearly fine" sites.
- **Same everything else:** same sender, subject-line style, send window (weekday mornings), one follow-up after 5 days for both groups.
- **Size:** the first batch is 20 emails (10 per group), as stated in the case study. That is a **pilot**: it checks the process and catches embarrassing errors, but it is far too small to detect a realistic difference. A rough power calculation (5% two-sided significance, 80% power) shows that detecting a lift from 3% to 9% positive replies needs roughly 250 prospects per group. So the plan is: pilot with 20, then run the full test only if the pilot shows no quality problems and enough prospects exist.
- **Analysis:** two-proportion test on the primary metric; report the difference with a confidence interval, not just a p-value. Decide before sending that the result is read once, at the planned sample size, with no early stopping.

## Guardrails

| Guardrail | Threshold that stops or pauses the test |
|---|---|
| Wrong finding in a sent email | Any single confirmed wrong claim pauses the test. Every audit email is checked by hand against the live site before sending, because credibility is the real cost (see Rule 2 in the case study) |
| Unsubscribe or spam complaints | More than 1 complaint in a batch, or any rise in the sending domain's spam rate |
| Bounce rate | Above 5%, which would suggest a bad prospect list rather than a bad email |
| Prospect data | Audit results are not shared with anyone except the prospect they describe |

## Decision rule (agreed before running)

- **Treatment clearly better** (confidence interval for the lift is above zero): invest in the lead-generation job next: better pitch templates and multi-page checks.
- **No clear difference:** keep the product focused on client monitoring; the extra prep time is not worth it.
- **Treatment worse, or a guardrail is hit:** stop audit-based pitching and review the email content.

## Risks to validity

- **Small sample:** handled by treating the first 20 as a pilot only.
- **Writer effect:** the same person writes both emails; templates are fixed in advance so effort does not differ by group.
- **Seasonality:** both groups are sent in the same weeks, so seasonal effects hit them equally.

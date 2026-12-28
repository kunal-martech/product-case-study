# Product Case Study: AI Search Visibility Auditor

**How I found a problem agencies couldn't see, shipped a tool that solves it, and used two review rounds, each from three viewpoints, to decide what to fix first.**

Kunal Yadav · Mumbai · [Source code on GitHub](https://github.com/kunal-martech/ai-search-visibility-auditor) · November 2026

---

## Summary

| | |
|---|---|
| **Problem** | Marketing agencies can't easily tell whether ChatGPT, Perplexity, Claude and Google's AI answers can read their clients' websites. Since Cloudflare began blocking AI crawlers by default for new sites in July 2025, a site can disappear from AI answers without anyone noticing. |
| **User** | An agency marketer responsible for many client websites: me, at an agency with 22 clients. |
| **Product** | A local tool that scores any list of websites for Google and AI-search readiness, explains each fix in plain language, ranks sites as sales leads, and is designed to re-check client sites daily (schedule not switched on yet). |
| **My role** | Product owner end to end: problem framing, scope, prioritisation, acceptance testing and launch. Built with AI coding assistance. |

### Results

- **Caught 2 client websites silently blocking Perplexity's AI crawler** by re-running it on 16 client websites six days after a clean check, by adding a live "knock on the door as each crawler" check that I prioritised over a robots.txt-only approach.
- **Cut a full visibility check of 16 client websites to 18 seconds**, covering 26 scored checks per site, by scoping the product as a single-command, zero-install tool.
- **Turned about 100 review findings into a release with every critical and high defect closed**, locked in by 49 automated tests (54 today), by triaging on "does this give a user a wrong answer?" before anything cosmetic.
- **Stopped the product recommending the wrong sales leads**, after version 1 ranked a bot-protection page as the top prospect, by deciding that unreadable pages are refused, never scored.

---

![The tool's results view: five example websites, each with a Google score, an AI-search score and its top issues](docs/overview.png)

*The shipped product. [Source code](https://github.com/kunal-martech/ai-search-visibility-auditor).*

---

## 1. The problem

**What I noticed.** Our agency checks client websites by hand: titles, headings, speed. Nobody was checking the new channel clients ask about: *"Why doesn't ChatGPT mention us?"*

**Why now.**
- AI companies now run separate crawlers for **search** (decides whether a site can appear in answers) and for **training** (no effect on visibility). Blocking the wrong one costs visibility; blocking the right one costs nothing. Most site owners don't know the difference. ([OpenAI](https://developers.openai.com/api/docs/bots), [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler), [Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers))
- Cloudflare changed its default to block AI crawlers in July 2025 ([Cloudflare](https://blog.cloudflare.com/content-independence-day-no-ai-crawl-without-compensation/)). The block happens at the firewall, so the site's rules file still says "allowed". Standard audits read only the rules file and report everything as fine.

**Problem statement.** *An agency marketer looking after many client sites needs to know, every day and without technical knowledge, whether search engines and AI assistants can reach each site, so they can fix problems before the client notices, and use the findings to win new clients.*

## 2. Users and their jobs

| User | Job to be done | What they need from the product |
|---|---|---|
| **Agency marketer** (primary) | "Tell me which client sites have a problem today, and what to tell the developer." | Daily check, plain-language fixes, alerts only when something changes |
| **Agency owner / sales** | "Give me a reason to call a prospect." | Ranked list of prospects with a ready pitch |
| **Client's developer** (indirect) | "Tell me exactly what to change." | Specific, verifiable findings, not scores alone |

What I deliberately did **not** build for: in-house enterprise teams (they buy enterprise suites) and developers (they don't need plain-language explanations).

## 3. Discovery: how I tested what mattered

I had no budget for formal research, so I used two sources of evidence.

1. **Real usage.** I ran and re-ran the product on our 16 live client websites and checked every finding by hand against the real site.
2. **Three structured reviews per version**, each from one viewpoint:
   - a **first-time customer** (a marketer using it with messy real inputs),
   - a **senior developer** (does it break or give wrong answers?),
   - an **accuracy reviewer** (are the claims true, checked against Google's and the AI companies' own documentation and against 41 real websites).

| Round | Findings | Critical | High | Outcome |
|---|---|---|---|---|
| Version 1 review | about 70 (some overlapping) | 4 | 17 | Rebuilt the engine as version 2 |
| Version 2 review | 32 | 2 | 5 | All critical and high fixed in version 2.1 |

**The three findings that changed the product most:**
1. **Version 1 scored bot-protection pages as if they were real websites.** Amazon's "verify you're human" page was ranked the #1 sales lead, with a pitch email claiming the page had no title. Sent to a real prospect, that email would have cost us credibility.
2. **Its "AI crawlers allowed" check was wrong in both directions**, because it used a simplified rules reader. This was the highest-weighted check.
3. **It treated all AI crawlers alike**, telling clients to "fix" blocks on training crawlers that have no effect on visibility.

## 4. What I shipped, and what I cut

| Version | Scope | Why |
|---|---|---|
| **v1** (day 1) | 24 checks, scores, lead ranking, pitch email, monitor with a daily schedule (built, not switched on) | Prove the core idea on real client sites quickly |
| **v2** | Rebuilt checks to vendor documentation, crawler roles, live crawler test, security, plain-language errors | Version 1 gave wrong answers; trust comes before features |
| **v2.1** | Closed every critical and high finding from the second review; 49 tests | Ship-quality bar |
| **v2.1 + API** | Local API so an n8n workflow can run it daily and email alerts | Fit into tools the agency already uses |

**Cut or deferred, on purpose:**
- **Full-site crawling.** One page per site answers "is this site visible?"; crawling 500 pages would add hours and noise for little extra decision value.
- **Google PageSpeed data.** Built, but Google's shared free quota is exhausted, so it stays optional until a key is added. Not worth blocking launch.
- **A hosted web version.** Client data stays on the agency's own computer, which removes a privacy conversation with every client.
- **Automatic installation of the daily schedule.** It changes the user's computer, so the user switches it on themselves.

## 5. How I prioritised

**Rule 1: wrong answers before missing features.** A finding was ranked by *"would a user act on something untrue?"*, then by how many users it touches, then by effort. Cosmetic issues waited.

**Rule 2: protect the user's credibility.** Anything that could end up in a pitch email to a prospect was treated as critical, because the agency's reputation is the real cost.

**Rule 3: evidence over convention.** Where common practice disagreed with official documentation, the documentation won. For example, llms.txt files and FAQ markup were removed from the score after confirming in Google's documentation that it does not use llms.txt for Search and no longer shows FAQ rich results (see Sources).

The full triage and the scored roadmap are in [docs/prioritisation.md](docs/prioritisation.md).

## 6. Key decisions and trade-offs

| Decision | Trade-off accepted |
|---|---|
| Refuse to score pages behind bot protection | Some sites can't be audited at all; better than a confident wrong answer |
| Score only *search* crawlers; show training crawlers as a policy choice | A lower-looking "issue count", but every issue is one that actually affects visibility |
| Add a live crawler test, not just a rules-file check | Results depend on the computer running the test, and the tool says so |
| Response time never triggers an alert on its own | Slow-site alerts arrive later, but false alarms stopped; alert fatigue kills monitoring tools |
| Plain language everywhere ("Google score", not jargon) | Less precise for experts; usable by the actual user |
| Local, zero-install, no client data online | No team sharing yet |

Full reasoning for each: [docs/decision-log.md](docs/decision-log.md).

## 7. Metrics

| Type | Metric | Now |
|---|---|---|
| **North star** | Client problems caught before the client noticed | 2 (Perplexity blocks, re-run after six days) |
| Input | Client sites in the watchlist | 16 |
| Input | Time for a full check of all sites | 18 seconds |
| Quality | Alerts confirmed true when checked by hand | Every alert since the retry fix; one earlier false "can't reach site" alert, from a one-off empty response, led to an automatic retry |
| Guardrail | False alarms | 0 in the 3 monitoring runs since response time was removed from alerts |
| Business | Prospects pitched from the lead list | Not yet measured: next step |

Definitions and targets: [docs/metrics.md](docs/metrics.md).

## 8. What I'd do next

1. **Validate with 5 agency marketers outside my agency** using the interview guide in [docs/research-plan.md](docs/research-plan.md). Success means 3 of 5 say they would run it weekly.
2. **Switch on email alerts** (built in n8n, waiting on an email login) and measure how many alerts lead to a fix.
3. **Test the lead-generation job:** send 20 audit-based pitches and measure replies against our usual cold email. Full design, metrics and guardrails: [docs/experiment.md](docs/experiment.md).
4. **Then decide** between a hosted team version and deeper checks, based on which job users value more.

## 9. What I learned

- **Trust is the product.** One wrong finding in a client email costs more than ten missing features. That shaped every prioritisation call.
- **Reviewing from several viewpoints finds different problems.** The customer view found confusing wording, the developer view found data loss, and the accuracy view found that the core check was wrong.
- **Defaults hide problems.** The most valuable finding came from a default setting (Cloudflare's) that nobody had chosen.

---

## Sources

Vendor documentation the product's checks and this case study rely on. All links checked on 23 December 2026.

- OpenAI, [Overview of OpenAI crawlers](https://developers.openai.com/api/docs/bots) (OAI-SearchBot, ChatGPT-User, GPTBot)
- Anthropic, [Does Anthropic crawl data from the web, and how can site owners block the crawler?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) (Claude-SearchBot, Claude-User, ClaudeBot)
- Perplexity, [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers) (PerplexityBot, Perplexity-User)
- Cloudflare, [Content Independence Day: no AI crawl without compensation](https://blog.cloudflare.com/content-independence-day-no-ai-crawl-without-compensation/) (default AI-crawler blocking, July 2025)
- Google Search Central, [AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) (no special files or markup needed; llms.txt not used by Google Search)
- Google Search Central, [Latest updates: removing the FAQ rich result](https://developers.google.com/search/updates#removing-faq-rich-result) (FAQ rich results no longer shown, announced May 2026)

---

Documents: [Product requirements](docs/prd.md) · [Prioritisation](docs/prioritisation.md) · [Decision log](docs/decision-log.md) · [Metrics](docs/metrics.md) · [Research plan](docs/research-plan.md) · [Experiment plan](docs/experiment.md)

## Licence

This case study (text and images) is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Copyright 2026 Kunal Yadav. See [LICENSE](LICENSE). The tool's source code is MIT-licensed in [its own repository](https://github.com/kunal-martech/ai-search-visibility-auditor).

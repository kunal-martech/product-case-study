# Prioritisation

## How findings were triaged

Each review finding was placed by asking three questions in order:

1. **Does it give the user a wrong answer?** A wrong score, a false alarm, or a claim in a pitch email that isn't true. If yes, it is critical or high.
2. **Can it damage the user's reputation or data?** Anything that could reach a client or prospect, or lose saved results, moves up.
3. **How many users hit it, and how hard is the fix?** This orders everything else.

### Triage by round

| Round | Findings | Critical | High | Medium | Low | Fixed before next release |
|---|---|---|---|---|---|---|
| Version 1 (3 reviewers) | about 70, some overlapping | 4 | 17 | 28 | about 21 | All critical and high, most medium |
| Version 2 (independent re-check) | 32 | 2 | 5 | 12 | 13 | All critical and high; known lows documented |

### Examples of the call

| Finding | Class | Why |
|---|---|---|
| Bot-protection page scored and ranked as the top lead | Critical | The pitch email would make false claims to a real prospect |
| Crawler rules misread in both directions | Critical | The highest-weighted check gave wrong answers |
| Monitor silent when a client site goes down | High | The one moment the user most needs an alert |
| Any website could wipe saved results through the local app | High | Data loss, triggered by simply visiting a web page |
| Response-time wobble raising "got worse" alerts | Medium, fixed early | Alert fatigue makes users ignore the tool |
| Duplicate typing of a site audited 3 times | Medium | Wasted time and confusing history, but no wrong answer |
| Favicon missing in the browser console | Low | Invisible to users |

## Roadmap: scored with RICE

RICE = Reach × Impact × Confidence ÷ Effort. These are my estimates for an agency of our size, to be revisited after user interviews.

| Item | Reach (sites per month) | Impact (1–3) | Confidence | Effort (days) | Score | Order |
|---|---|---|---|---|---|---|
| Switch on email alerts | 16 | 3 | 100% | 0.5 | 96 | 1 |
| Lead-pitch test (20 prospects) | 20 | 2 | 50% | 2 | 10 | 2 |
| Several pages per site (from the sitemap) | 16 | 2 | 80% | 4 | 6.4 | 3 |
| Real-user speed data from Google | 16 | 1 | 80% | 1 | 12.8 | after an API key |
| Client-ready PDF report | 16 | 2 | 50% | 3 | 5.3 | 4 |
| Check whether AI assistants actually mention the brand | 16 | 3 | 30% | 8 | 1.8 | research first |
| Hosted team version | 16 | 2 | 30% | 15 | 0.6 | only if interviews ask for it |

The speed-data item scores higher than its position because it is blocked on getting a key, not on effort.

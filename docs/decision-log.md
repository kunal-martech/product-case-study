# Decision log

Each entry: the decision, the options considered, the evidence, and what was given up.

### 1. Score only the crawlers that affect visibility
- **Options:** treat every AI crawler the same · score search crawlers and show training crawlers as information
- **Evidence:** OpenAI, Anthropic and Perplexity each document separate crawlers for search, for answering a user's request, and for model training. Google states its Google-Extended token "does not impact a site's inclusion in Google Search".
- **Decision:** blocking a search crawler fails the check; blocking a user-request crawler is a small warning; training crawlers are shown, not scored.
- **Given up:** a simpler "AI bots blocked: yes/no" story.

### 2. Test the server, not just the rules file
- **Options:** read robots.txt only (what most audits do) · also send a request as each AI search crawler
- **Evidence:** on our own client sites, the rules file allowed crawlers while the firewall refused them.
- **Decision:** add a live request per crawler, and label the result as tested from one computer.
- **Given up:** results that are identical everywhere; a firewall may treat real crawler traffic differently.

### 3. Refuse to score pages we can't really read
- **Options:** score whatever comes back · detect bot-protection pages and refuse
- **Evidence:** version 1 ranked a "verify you're human" page as the best sales lead.
- **Decision:** refuse, and say why in plain words.
- **Given up:** some sites can't be audited at all.

### 4. Remove llms.txt and FAQ markup from the score
- **Evidence:** Google documents that no special files or markup are needed for its AI features ([AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)), and that FAQ rich results are no longer shown in Google Search, announced May 2026 ([Search Central updates](https://developers.google.com/search/updates#removing-faq-rich-result)).
- **Decision:** shown as information only.
- **Given up:** a few "easy wins" that other tools still sell.

### 5. Response time never alerts on its own
- **Evidence:** in testing, response time varied by more than a second between runs on the same site, producing false "got worse" alerts.
- **Decision:** compare runs on a score that leaves out noisy checks.
- **Given up:** instant alerts for a site that becomes slow.

### 6. Local and zero-install
- **Options:** hosted web app · local tool using only standard Python
- **Evidence:** client lists and audit results are confidential; agency staff can't install developer tools.
- **Decision:** runs on the user's computer, nothing uploaded, nothing to install.
- **Given up:** team sharing and access from a phone.

### 7. Plain language over precision
- **Evidence:** the user is a marketer; the first customer review found technical error messages and jargon.
- **Decision:** every message says what happened and what to do; scores are labelled "Google" and "AI search".
- **Given up:** some precision for expert users.

### 8. Fit into existing automation instead of building scheduling and email
- **Options:** build email sending into the tool · expose a local API and use n8n, which the agency already runs
- **Decision:** local API plus an n8n workflow.
- **Given up:** a one-box product; the user needs n8n running.

### 9. Don't install the daily schedule automatically
- **Evidence:** it changes the user's computer to run unattended.
- **Decision:** a one-line installer the user runs themselves.
- **Given up:** a slightly smoother first run.

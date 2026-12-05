# Listing Support Lab

Independent AI-assisted portfolio prototype for real estate SaaS customer solutions. All data is synthetic; no affiliation with Perchwell, live MLS or external AI service.

## Run locally
Download index.html and open in a browser. No installation or API key required. Ticket and knowledge edits persist in browser local storage.

## Five-minute walkthrough
1. Select ticket 101 and inspect listing L101. Compare source/index price and timestamps; the mock upstream feed returns 503.
2. Generate troubleshooting guidance and evaluate it. Try an unsafe response such as `Send your password` to see a failed check.
3. Assign the case, mark it escalated and export a JSON engineering report.
4. Edit the knowledge article and run the regression suite. Review failed tests before using updated guidance.
5. Review issue counts and unresolved cases; resolve a ticket and observe changes.

## Architecture and limitations
Single-page HTML/CSS/JavaScript. Keyword retrieval selects an editable knowledge article; rule-based evaluation checks routing, next-step coverage and selected unsafe phrases. This is a simulation of support AI workflows, not a trained language model or comprehensive safety evaluation. Mock listing records model stale data and permission problems. No backend, authentication or production data. The regression suite is available in the UI; results are computed at runtime. For production use, add authenticated APIs, semantic retrieval, human-labeled evaluation, monitoring and access controls.

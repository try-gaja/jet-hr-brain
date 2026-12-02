---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-25 | company | site pages, server-rendered | Exa fetch, several URLs per call | none |
| 2026-11-25 | company | FAQ accordions on the About and security pages | Playwright, answers clicked open | Exa returned the answers closed |
| 2026-11-25 | company | navigation, every menu | Playwright | none |
| 2026-11-25 | company | LinkedIn, founders, press | Exa search | none; Firecrawl out of daily credits, not called |
| 2026-11-25 | competitors | competitor sites, server-rendered, and third-party reviews | Exa fetch and Exa search | 2 guessed URLs not found and 1 LinkedIn slug of another company, all replaced |
| 2026-11-25 | competitors | a pricing FAQ in accordions, a price calculator, a store cart | Playwright, the calculator read at each size | Exa returned the FAQ closed and the calculator empty; Firecrawl out of credits, not called |
| 2026-11-25 | audience | segment, industry and customer-story pages, job ads | Exa fetch, several URLs per call | none |
| 2026-11-25 | audience | the customer-stories grid with its size and sector filters, the home testimonial ticker, the open positions list | Playwright, read from the DOM | Exa returned the grid without the case names and cut the positions list |
| 2026-11-25 | audience | LinkedIn posts, interviews, a podcast transcript, third-party reviews | Exa search and advanced search | none; Firecrawl out of monthly credits, not called |
| 2026-11-25 | narrative | site pages, a PDF, Trustpilot and LinkedIn pages | Exa fetch, several URLs per call | /demo and join.jethr.com returned empty |
| 2026-11-25 | narrative | the forms of the savings analysis, the demo and the gated guides, read in the site's form code; the LinkedIn and Meta ad libraries | Playwright | headless forms never hydrated, read from the code; the LinkedIn ad library and company page in the browser hit a Cloudflare 403; a bit.ly link answered 503 |
| 2026-11-25 | narrative | press, founder posts, reviews, competitor pages | Exa search | none; Firecrawl out of monthly credits, not called |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_

---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-25
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.75 | source: https://www.jethr.com/clienti · https://www.jethr.com/prezzi · 05-projects/complete-your-brain/history.md -->

**How well an account fits Jet HR, from 0 to 100, read from LinkedIn, job boards and the company register before anyone calls.** The weights are our reading of the 53 public customer stories and the [[01-foundations/02-audience/01-icp/icp.md|ICP]], written on 2026-11-25 with no closed deal behind them, and they are re-derived after the first 50 closed deals, won and lost.

## The rows

Business model and their customers are out: the stories run B2B and B2C alike, so neither separates accounts. Industry is the row added. Every row is `[HYPOTHESIS]`, our weights read from the stories.

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Headquarters in Italy, every employee on the Italian payroll, **5** | The Italian branch of a foreign group, or an Italian company with entities abroad: Oliver James had to leave the group's framework, **3** | None: an account with no Italian payroll is killed by the gate |
| 2 | Industry | The sweet spot of the Industry row of the [[01-foundations/02-audience/01-icp/icp.md|ICP]]: communication and advertising agencies, startups and software, manufacturing, restaurants, **15** | Its acceptable range: hospitality, retail, health, energy, wholesale, travel, and business services and education, which carry a few stories, **8** | A sector with no page and no story, **0** |
| 3 | Size | One line per segment, below, **25** | **13** | **0** |
| 4 | The role that opens the door | One line per segment, below, **10** | **5** | **0** |
| 5 | The technographic tell | A job ad whose duties include the relationship with the labour consultant or the collection of attendance for payroll ("rapporti con il consulente del lavoro", "raccolta presenze"): the outsourced, hand-fed payroll Jet HR replaces, **20** | An HR or clock-in tool that the payroll never sees, named in their job ads or on a review site: "un gestionale per la gestione di ferie, permessi e timbrature... non è integrato con il consulente del lavoro", Gruppo Ferri, **10** | None read, **0** |
| 6 | Funding or momentum | Headcount up by half or more in twelve months, the Hiring pace row of the ICP, or a round in the last six, **15** | Headcount up by a fifth in twelve months, or a round in the last twelve, **8** | Flat headcount and no round, **0** |
| 7 | Hiring | Several roles open, or one administrative or HR role open, the hire Jet HR stands in for: "tu non hai bisogno di assumere una persona amministrativa", **10** | One role open, **5** | None, **0** |

**Size, per segment.** The segment is set by headcount, so the row reads where the stories sit inside it.
- Founder-run HR: 11 to 50 employees, 30 of the 53 stories, **25**. 1 to 10, 6 stories, **13**. No zero: a company with no hire planned is killed by the gate.
- Stretched HR team: 51 to 250 employees, 13 stories, **25**. No finer band is read from the stories, so every account in it scores 25.
- Group-scale payroll: 251 to 1,000 employees, 4 stories, **25**. More than 1,000, said on the pricing page with no story behind it, **13**.

**The role that opens the door, per segment.**
- Founder-run HR: a finance or operations lead besides the founder, as Morsy's Chief Financial & Staff Officer and Restworld's co-founder and CFO, **10**. The founder alone, **5**. No zero: the founder is always there.
- Stretched HR team: an HR or people manager who arrived in the last twelve months, the one who brings tools from a previous job, as Rattix's Country HR Manager did, **10**. One in post for longer, **5**. No HR title at the company, **0**.
- Group-scale payroll: a CFO or an HR Director who arrived in the last twelve months, as Welcome's CFO asking for reports in April 2024, **10**. One in post for longer, **5**. Neither title at the company, **0**.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The headquarters country on the LinkedIn company page or in the company register, the offices abroad on the site |
| Industry | The industry field of the LinkedIn company page, or the ATECO code in the company register |
| Size | The LinkedIn headcount, checked against the employee count in the company register when they differ by more than a band |
| The role that opens the door | A LinkedIn people search at the company, filtered by title and start date |
| The technographic tell | The company's job ads on LinkedIn Jobs, Indeed, InfoJobs and its careers page, read for the duties; the HR tool named in them or on a review site |
| Funding or momentum | The LinkedIn headcount growth over twelve months, and a round in a funding database or the press |
| Hiring | The open roles on LinkedIn Jobs and the careers page |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read: without size there is no segment, and rows 3 and 4 read by segment.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 5

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)

---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Does Jet HR cover every collective agreement except construction and agriculture?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Does your team already read a job ad naming the labour consultant as a buying signal?

### [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]]

- [ ] Is a first HR manager hired the signal your won deals showed most often?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Does the free savings analysis need the legal representative's delegation to read the INPS records?

### [[02-wiki/02-demand-generation/01-context/01-motion/account-prioritization.md]]

- [ ] Do your account executives aim to sign by October for a January payroll start?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are your sales teams split by vertical, restaurants and manufacturing first, inside SMB, MidMarket and Enterprise?
- [ ] Does a deal under 50 employees close within one month of the first demo?
- [ ] Do companies of up to 50 employees bring more than half of your recurring revenue?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is Essential the €30 plan, with Standard and Advanced priced higher per employee?
- [ ] Are the add-on modules priced per employee per month, like the plans?
- [ ] Is the subscription billed monthly, with no minimum contract length?
- [ ] Is onboarding free, with no setup or activation fee?
- [ ] Does the price stay fixed at renewal, with no yearly uplift in the contract?
- [ ] Is the price list reviewed once a year?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Does Marco Ogliengo own direction, fundraising and the board, and Francesco Scalambrino the product?

### [[02-wiki/01-product-marketing/01-context/01-messaging/faq.md]]

- [ ] Can a company keep its own labour consultant on a plan with payroll?
- [ ] Does a switch to Jet HR take about one month, up to the first payroll cycle?

### [[02-wiki/02-demand-generation/01-context/01-motion/prospect-experience.md]]

- [ ] Are your deal stages demo, scope validation, proposal and won, as the prospect experience names them?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Zucchetti, TeamSystem and Factorial the competitors you meet, with no other to research?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)

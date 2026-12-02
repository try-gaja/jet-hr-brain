---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-11-25
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-11-25 | status: active | trust: trusted | weight: 0.9 | source: https://cdn.prod.website-files.com/640f31fdbc9b4615e81b9422/css/jethr.webflow.65293217cd18e3e8b8042221.f93c1f643.opt.min.css · 05-projects/complete-your-brain/history.md -->
**Jet HR publishes in near-black #11150a on white, with a lime-yellow brand scale kept for accents, headings in Mona Sans Brand ExtraBold and text in Wix Madefor Display, under a wordmark drawn in the site header.** It sounds like one person telling another, in plain Italian, what the paperwork costs: a polite word struck through and the true one written after it, a dare in the first line, the amount in euros.

## Logo

<!-- source: https://www.jethr.com/ · https://www.jethr.com/press -->
The mark is a wordmark drawn inline as SVG in the site header, 113 by 31, with no file behind it; the white file for dark grounds is https://cdn.prod.website-files.com/640f31fdbc9b4615e81b9422/645ccce4b7db250a5469a19a_Jet-HR-Logo-White.svg, the image for link previews is https://cdn.prod.website-files.com/640f31fdbc9b4615e81b9422/6908991bd9e8c75d896048a0_jethr-og-logo.png, and the press kit at https://www.jethr.com/press offers the logo files for download.

## Colours

| Name | Hex | Used for |
|---|---|---|
| Dark primary | #11150a | Headings, body text and the background of every button; in its transparencies, the borders and overlays. About 184 of the 529 colour values of the stylesheet are this colour |
| White | #ffffff | The page background and the text of the buttons |
| Text default | #59615f | Paragraph text on the inner pages, such as pricing |
| Brand yellow | #dfeb57 | The core of the brand scale, ten steps with #fbfcee the lightest and #545212 the darkest, called 80 times in the stylesheet. No button and no text checked on the home and pricing pages wears it: it marks accents |
| Yellow light | #f6f9cf | The light step of the brand scale, for tinted surfaces |
| Fill base | #f1f4f1 | The grey-green fill of cards and sections |
| Border base | #e0e6dc | Borders |

The stylesheet carries the company's own token set, in three collections named `_ref`, `_sys` and `_semanthic`, with role names in the Material 3 pattern ("surface-container-high", "on-primary") pointing at its own scales.

## Typefaces

<!-- source: https://cdn.prod.website-files.com/640f31fdbc9b4615e81b9422/css/jethr.webflow.shared.c245e0d48.min.css -->
Headings in Mona Sans Brand at 800, with 600 for the semi-bold headings; body text and buttons in Wix Madefor Display, 400 for text and 500 for buttons, with 600 and 700 also loaded. Both are hosted on the site, with no Google Fonts.

## Do and do not

<!-- source: https://www.jethr.com/ · https://www.jethr.com/prezzi -->
`[HYPOTHESIS]` Read off the site, which repeats these choices on every page read; the company publishes no rule of its own.

| Do | Do not |
|---|---|
| Set every heading in Mona Sans Brand at 800 | Add a second display face |
| Set buttons near-black #11150a with white text, in Wix Madefor Display 500 | Fill a button with the brand yellow, which no page read uses for one |
| Put the white logo file on the dark footer band | Put the dark wordmark on #11150a |
| Keep body text in #11150a or #59615f on white | Set text in the brand yellow |

## Voice principles

<!-- weight: 0.75 | source: https://www.jethr.com/newsletter · https://www.jethr.com/chi-siamo · https://it.linkedin.com/posts/jethr_tutti-i-webinar-sono-noiosi-provami-il-activity-7476212443963191296-VoaZ · https://it.linkedin.com/posts/jethr_jet-hr-enterprises-activity-7452289024741920768-bzSL · https://exa.ai/library/podcast/pynj10zfm14/episode/z1tdk5z08kk -->
`[HYPOTHESIS]` The five principles are our reading of the site, the newsletter and the posts of the company and its founders.

1. **Zero fuffa.** Every sentence carries something the reader can use this month, a rule, a deadline or an amount, which is what the newsletter promises: "Zero marketing, zero fuffa."
2. **One person to one person.** The company writes to one reader in the second person singular and turns "il burocratese" into the words that reader uses at work, the way the CEO describes it: talking to one person at the bar.
3. **The word struck through.** A headline writes the polite word, strikes it and puts the true one after it: "nel ~~cesso~~ cuneo fiscale", "la ~~gestiamo~~ annientiamo".
4. **Bureaucracy is the enemy, euros are the proof.** A post names the cost, "1.521€ a dipendente", "30€ a dipendente, al mese", where another company would write an adjective.
5. **The dare and the irony.** Posts open on a challenge, "Tutti i webinar sono noiosi. Provami il contrario.", and laugh at corporate phrasing, their own included: "Siamo lieti di annunciare… Trovate l'intruso".

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses

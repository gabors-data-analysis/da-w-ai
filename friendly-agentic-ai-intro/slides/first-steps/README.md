# Class slides: overview, setup and first steps

Slides for the class of the Friendly Introduction to Agentic AI: one slide per section of
the overview, what we have and where, key terms, setup, and Part 2 (the four ideas, then
the five tasks). The course pages stay the reference: every prompt to copy is there.

Online, after a push: https://gabors-data-analysis.com/ai-course/friendly-agentic-ai-intro/slides/first-steps/

## Edit

Everything you see is in `index.qmd`.

- One slide = one `## Title`. Write the title as a claim.
- Two to four short lines per slide. What you want to say goes in the `::: {.notes}` block.
- Never use `###` inside a slide: it breaks the slide. Use `[Text]{.ph}` for a small heading.
- Useful pieces: `::: {.prose}` text, `::: {.prompt}` a prompt box, `[Step 2.2 · playtime]{.tag}`,
  `[Allow once]{.btnchip .allow}`, `::: {.claims}` a numbered list, `::: {.stats}` cards.
- Colours and fonts are in `theme/deck.scss` (the course's poster palette).
- `{visibility="uncounted"}` keeps appendix slides out of the count.

The class plan, slide by slide, is in `plan.md`.

## Render and present

From the repository root:

```
quarto render friendly-agentic-ai-intro/slides/first-steps/index.qmd
```

The deck is part of the website, so it is written to
`_site/friendly-agentic-ai-intro/slides/first-steps/index.html`, and the site deploy
publishes it. Open that file in a browser.

Keys: **S** speaker view with notes, **F** full screen, **O** overview, **E** print view
(then print to PDF, landscape, no margins).

## Check

`python shoot_chrome.py` screenshots every slide into `_shots/` (not committed) and
prints any console errors. It finds Chrome in its usual place on Windows or a Mac;
set `CHROME=` to point elsewhere.

## Notes

- `_metadata.yml` switches off the course pages' look for this folder.
- The fonts load from Google Fonts; offline, the deck falls back to system fonts.
- The appendix slide with the animation loads `../../assets/first-steps-in-a-minute.html`.

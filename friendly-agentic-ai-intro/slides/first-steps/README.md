# Class slides: overview, setup and first steps

Slides for the class of the Friendly Introduction to Agentic AI: the overview, what we have
and where, key terms, setup, and Part 2 (the four ideas, then the five tasks). The course
pages stay the reference: every prompt to copy is there.

Online, after a push: https://gabors-data-analysis.com/ai-course/friendly-agentic-ai-intro/slides/first-steps/

The deck is **one self-contained file**, `index.html`: fonts, scripts and styles are inside
it. Share the link, or send the file itself. It opens in any browser, offline too.

## Edit

Everything you see is in `index.qmd`.

- One slide = one `## Title`. Write the title as a claim.
- Two to four short lines per slide. What you want to say goes in the `::: {.notes}` block.
- Never use `###` inside a slide: it breaks the slide. Use `[Text]{.ph}` for a small heading.
- Useful pieces: `::: {.prose}` text, `::: {.prompt}` a prompt box, `[Task 2]{.tag}`,
  `[Allow once]{.btnchip .allow}`, `::: {.claims}` a numbered list, `::: {.stats}` cards,
  `[...]{.note}` a quiet side remark.
- A section break: `## Setup {.divider .center background-color="#15120F" eyebrow="Part 1 of 7" no="1" here="1"}`.
  `eyebrow` is the small line above the title, `no` the big part number, `here` the part lit
  on the course map (`0` is the overview). All three are optional. The closing slide uses
  `.poster` for the same look without the map.
- `{visibility="uncounted"}` keeps appendix slides out of the count.
- **When you change the deck,** bump the version in three places: the `footer` in the YAML,
  the Date stamp slide, and the comment block at the end of `index.qmd`.

## The format

The site's look, with the habits of the course's other decks (da-w-ai-slides):

- From the site: the poster cover (night ground, ember glow, thin amber frame, amber
  capitals) on the title slide, the section breaks and the closing slide; the part-number
  tile and the course map of the overview page; the dark number badges of the steps;
  Alegreya titles and Source Serif text; prompt boxes; the app's buttons as chips.
- From the other decks: a footer with course, topic, date and version; slide numbers; the
  menu (bottom left) with a list of slides; a rule under each title; full-colour section
  breaks (here in the poster look); an opening slide that points to the course pages; a date stamp at the end.

Colours and fonts are in `theme/deck.scss`; the font links are in `theme/fonts.html`; the
course map is drawn by `theme/coursemap.html` (edit its list if the parts change).

## Render

From this folder:

```
quarto render index.qmd
```

This folder is its own small Quarto project (`_quarto.yml`), so the deck renders on its own
into `index.html`, next to `index.qmd`. **Commit `index.html` with your change.** The website
does not render this folder (see the `render` list in the root `_quarto.yml`); it copies the
finished file (see `resources` in `first-steps.qmd`).

Keys: **S** speaker view with notes, **F** full screen, **O** overview, **M** the menu,
**E** print view (then print to PDF, landscape, no margins).

## Check

`python shoot_chrome.py` screenshots every slide into `_shots/` (not committed) and prints
any console errors. It finds Chrome in its usual place on Windows or a Mac; set `CHROME=`
to point elsewhere.

The class plan, slide by slide, is in `plan.md`.

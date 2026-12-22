---
layout: page
title: "kenrei"
permalink: /projects/kenrei/
description: "kenrei: write the sentence, find the citation. A local, LLM-free claim library with a writing space and slide decks that cite and animate."
redirect_from:
  - /projects/kenkyu/
  - /Project-Pages/kenrei
---

> **Write the sentence, find the citation.**

![A kenrei deck playing: titles glide between slides, circles morph into a bar chart, an arrow draws in and the camera flies onto one bar](/utils/Attachments/kenrei/deck-export.gif)

*This GIF came straight out of kenrei: **Export → GIF** on the deck in the screenshots below.*

[GitHub](https://github.com/ShashankRaoCoding/kenrei) · [Download](https://github.com/ShashankRaoCoding/kenrei/releases) · free and open source (Apache 2.0)

---

## The problem

Finding papers is fast now. Writing *with* them is not.

The slow part of a literature review is the loop: read a paper, add it to your reference manager, write a sentence, go back and hunt for the paper that backs it, then cite it. Every sentence repeats it, and by the time you make slides for the talk you do it all again.

## What kenrei does

kenrei organises **claims**, not papers: the things papers let you say.

- **A claim library.** Annotate each paper with the claims it supports. Every link records whether the paper **supports**, **partially supports** or **contradicts** the claim, so one claim can rest on five papers and one paper can back twenty claims.
- **Citations while you write.** Finish a sentence and the claims that back it appear beside it. Click a paper and the citation goes in, in APA, Harvard, Vancouver or NLM, with the reference list building itself.
- **Argument checks.** As you write, kenrei underlines a sentence that cites a paper your library says *contradicts* it, strong wording (*proves*, *demonstrates*) resting on a paper that only partly supports it, and claims that are contested where your sentence doesn't say so.
- **Decks.** Turn the draft into slides that keep their citations and animate.

No LLM and no account. kenrei is one program on your own computer, and your library is one file. Search is plain BM25 over your claims, so every suggestion can be explained.

## Decks: slides that cite and animate

Decks live in the library beside your drafts and cite papers with the same `[@Smith2020]` keys.

![The kenrei deck editor: slide list on the left, a bar chart slide in the middle with the green bar selected, and its shape, morph id and animation settings on the right](/utils/Attachments/kenrei/editor.png)

### Make slides from a draft

**Make slides** on a draft gives you one slide per heading. The **Draft** panel lists the draft's cited sentences and figures: drag one onto a slide and its citations come with it.

![The deck editor with the Draft panel open, listing each section's cited sentences with an Add button beside each](/utils/Attachments/kenrei/editor-draft.png)

### Morph, builds and a camera

- **Morph.** Duplicate a slide and change things on the copy. Objects with the same id morph into each other (move, resize, recolour, even a circle into a bar), and the rest fade.
- **Builds.** Give an object a step and it appears on that click, drawing in, growing, rising or counting up.
- **Camera.** Each slide has its own camera, so a slide can fly into one panel of a figure.
- **Charts and shapes.** Text with Markdown emphasis and bullets, boxes and circles, arrows that draw themselves in, pie and bar charts that morph value by value, pictures, figures linked to your analysis, and reference lists.

![Previewing the deck inside the editor](/utils/Attachments/kenrei/editor-preview.gif)

### Citations that keep up

Pick a reference style for the whole deck. Numeric styles number papers in the order the audience sees them, and a reference list can show just the current slide's papers as a footer or the whole deck's. Citations to papers you haven't added yet are flagged before you present.

### Present and share

**Present** (F5) opens the deck full screen. Click or press → for the next step, ← to step back, and open a presenter view with your notes and the next slide.

![Presenting: a build step has drawn an arrow onto the tallest bar, with a cited note](/utils/Attachments/kenrei/present-build.png)

![Presenting: the camera has zoomed in on the bars and a donut chart has counted in beside them](/utils/Attachments/kenrei/present-zoom.png)

Export a deck as a single `.html` file that presents offline with its animations, as a PDF, as an MP4 or WebM video, or as a GIF like the one at the top of this page. A slide can also go into a draft as a picture that follows the deck as it changes.

## Also in kenrei

- **Add papers your way:** import a Mendeley BibTeX export, paste a DOI or link, or click the **+ kenrei** bookmark on the paper you're reading.
- **Import a Word draft:** Mendeley and Zotero citations become kenrei citations.
- **Evidence against a claim:** search PubMed for papers that push back on it.
- **Count keywords** across PubMed queries.
- **Flows:** figures in a draft stay linked to the Python analysis that made them.

## Get it

Download the program for your system from [Releases](https://github.com/ShashankRaoCoding/kenrei/releases) and run it. It opens in your browser at `http://127.0.0.1:8406` and works offline; only adding a paper from a link, looking for evidence against a claim and counting keywords go online, and only when you use them.

kenrei is a personal project and still moving quickly. If you try it, I'd love to hear how it goes: [open an issue](https://github.com/ShashankRaoCoding/kenrei/issues) or [get in touch](mailto:shashank.jrao@outlook.com).

<sub>The deck in these pictures is a demo. Its citations are real papers; the numbers in the charts are made up for illustration.</sub>

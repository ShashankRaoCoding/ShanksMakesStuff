---
layout: page
title: "kenrei"
permalink: /projects/kenrei/
description: "kenrei: write the sentence, find the citation. A free literature review tool that suggests citations as you write, then turns the draft into slides and figures."
redirect_from:
  - /projects/kenkyu/
  - /Project-Pages/kenrei
---

<style>
body{overflow-x:hidden}
.kr{--ink:#2b2925;--muted:#6f695e;--paper:#fbf9f4;--line:#e6e0d4;--accent:#a83a2a}
.kr-wide{width:min(1120px,calc(100vw - 32px));position:relative;left:50%;transform:translateX(-50%)}
.kr-hero{display:grid;grid-template-columns:minmax(0,4fr) minmax(0,7fr);gap:40px;align-items:center;margin:8px 0 44px}
.kr-hero h2{font-size:40px;line-height:1.08;letter-spacing:-1px;margin:0 0 16px;color:var(--ink)}
.kr-hero p{font-size:18px;color:var(--muted);margin:0 0 22px}
.kr-btns{display:flex;flex-wrap:wrap;gap:10px}
.kr-btns a{display:inline-block;padding:10px 18px;border-radius:6px;font-weight:600;text-decoration:none!important;border:1px solid var(--accent)}
.kr-btns a.primary{background:var(--accent);color:#fff}
.kr-btns a.ghost{color:var(--accent)}
.kr figure{margin:0}
.kr img{display:block;width:100%;height:auto;border-radius:8px;border:1px solid var(--line);box-shadow:0 10px 30px rgba(43,41,37,.12)}
.kr figcaption{font-size:14px;color:var(--muted);margin-top:8px}
.kr-band{background:var(--paper);border-top:1px solid var(--line);border-bottom:1px solid var(--line);padding:28px 0;margin:0 0 56px}
.kr-band .in{max-width:760px;margin:0 auto;padding:0 16px}
.kr-band p{margin:0;font-size:18px;color:var(--ink)}
.kr-band b{color:var(--accent)}
.kr-part{font-size:14px;font-weight:600;color:var(--accent);margin:0 0 4px}
.kr-h{font-size:30px;line-height:1.1;margin:0 0 28px;color:var(--ink)}
.kr-row{display:grid;grid-template-columns:minmax(0,4fr) minmax(0,7fr);gap:40px;align-items:center;margin:0 0 60px}
.kr-row.flip{grid-template-columns:minmax(0,7fr) minmax(0,4fr)}
.kr-row.flip .txt{order:2}
.kr-row h3{font-size:24px;line-height:1.15;margin:0 0 12px;color:var(--ink)}
.kr-row p,.kr-row li{color:var(--ink)}
.kr-row p{margin:0 0 12px}
.kr-row ul{margin:0 0 12px;padding-left:20px}
.kr-facts{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:24px;margin:0 0 60px}
.kr-facts div{border-top:3px solid var(--ink);padding-top:12px}
.kr-facts h4{margin:0 0 6px;font-size:17px}
.kr-facts p{margin:0;font-size:15px;color:var(--muted)}
.kr-more{border-top:1px solid var(--line);padding-top:28px;margin:0 0 48px}
.kr-more h3{font-size:22px;margin:0 0 14px}
.kr-more .pair{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:40px}
.kr-more .pair p{margin:0;color:var(--muted)}
.kr-get{background:var(--ink);color:#f3efe6;border-radius:10px;padding:32px;margin:0 0 24px}
.kr-get h3{color:#fff;margin:0 0 10px;font-size:26px}
.kr-get p{color:#d9d3c7}
.kr-get a{color:#fff;text-decoration:underline}
.kr-get .kr-btns a.primary{background:#fff;color:var(--ink);border-color:#fff;text-decoration:none}
.kr small{color:var(--muted)}
.kr-get code{background:transparent;color:#fff;border-color:#6f695e}
@media(max-width:800px){.kr-hero,.kr-row,.kr-row.flip,.kr-more .pair{grid-template-columns:minmax(0,1fr);gap:20px}.kr-row.flip .txt{order:0}.kr-facts{grid-template-columns:minmax(0,1fr)}.kr-hero h2{font-size:32px}}
</style>

<div class="kr">

<section class="kr-hero kr-wide">
  <div>
    <h2>Write the sentence, find the citation.</h2>
    <p>kenrei is a free literature review tool that runs on your own computer. Save the claims each paper supports. Then, as you finish each sentence of your draft, the papers that back it appear beside it, one click from cited.</p>
    <div class="kr-btns">
      <a class="primary" href="https://github.com/ShashankRaoCoding/kenrei/releases">Download</a>
      <a class="ghost" href="https://github.com/ShashankRaoCoding/kenrei">GitHub</a>
    </div>
  </div>
  <figure>
    <img src="/utils/Attachments/kenrei/write-cite.gif" alt="Typing a sentence in kenrei's Write page. When the full stop goes in, the matching claims appear in the Suggestions panel; clicking a paper adds its citation before the full stop and to the reference list.">
    <figcaption>Finish a sentence, click a paper, and it's cited.</figcaption>
  </figure>
</section>

<section class="kr-band kr-wide">
  <div class="in">
    <p>Finding papers is fast now. Writing <i>with</i> them is slow: read a paper, add it to your reference manager, write a sentence, then go back and hunt for the paper that backs it. <b>kenrei cuts out the hunting.</b></p>
  </div>
</section>

<section class="kr-wide">
  <p class="kr-part">Write</p>
  <h2 class="kr-h">A writing space that knows your evidence</h2>

  <div class="kr-row">
    <div class="txt">
      <h3>A library of claims, not just papers</h3>
      <p>While you read, note the claims each paper lets you make. Every link records whether the paper <b>supports</b>, <b>partially supports</b> or <b>contradicts</b> the claim, so one claim can rest on five papers and one paper can back twenty claims.</p>
      <p>When you write, kenrei matches each finished sentence against those claims, so a paper can turn up even when your wording is nothing like its abstract.</p>
    </div>
    <div class="txt">
      <ul>
        <li>Cite with <code>[@Smith2020]</code>, or click a suggestion</li>
        <li>APA, Harvard, Vancouver or NLM, shown live as you type</li>
        <li>The reference list builds itself</li>
        <li>Word counts per section, with and without citations</li>
        <li>Export to Word, PDF or Markdown</li>
      </ul>
    </div>
  </div>

  <div class="kr-row flip">
    <figure>
      <img src="/utils/Attachments/kenrei/write-checks.gif" alt="Two sentences get underlined as they are typed: one says MR-Egger proves something while its cited paper only partially supports the claim; the other cites a paper that the library records as contradicting it. Hovering shows the reason.">
    </figure>
    <div class="txt">
      <h3>Argument checks as you write</h3>
      <p>kenrei reads every cited sentence against your library and underlines what doesn't hold up:</p>
      <ul>
        <li>citing a paper that <b>contradicts</b> what you wrote</li>
        <li>strong words like <i>proves</i> resting on a paper that only partly supports the claim</li>
        <li>a contested claim stated as if it were settled</li>
      </ul>
      <p>Hover an underline for the reason. Every check is a word list or a count, so each warning says exactly why it's there.</p>
    </div>
  </div>
</section>

<section class="kr-wide">
  <p class="kr-part">Decks</p>
  <h2 class="kr-h">From draft to slides, citations included</h2>
  <div class="kr-row">
    <div class="txt">
      <h3>Make slides from your draft</h3>
      <p><b>Make slides</b> turns each heading into a slide. The Draft panel lists your cited sentences and figures: add one to a slide and its citations come with it, formatted in the deck's reference style.</p>
      <p>Objects with the same id morph between slides, builds reveal things click by click, and a deck exports as an offline presentation, PDF, video or GIF.</p>
    </div>
    <figure>
      <img src="/utils/Attachments/kenrei/deck-from-draft.gif" alt="Clicking Make slides on the draft, opening the Draft panel, adding a cited sentence and a figure to the Estimators slide, arranging them, then previewing the deck.">
    </figure>
    <figure>
      <img src="/utils/Attachments/kenrei/deck-graphs.gif" alt="Graphs are animated.">
    </figure>
  </div>
</section>

<section class="kr-wide">
  <p class="kr-part">Flow</p>
  <h2 class="kr-h">Figures that stay tied to the analysis</h2>
  <div class="kr-row flip">
    <figure>
      <img src="/utils/Attachments/kenrei/flow-figure.gif" alt="Typing /figure in the draft opens a Flow panel. A new flow gets two nodes, simulate variants and scatter plot, wired together; selecting the plot node and pressing Insert figure puts the plot into the draft.">
    </figure>
    <div class="txt">
      <h3>Your Python functions, as nodes</h3>
      <p>Write ordinary type-hinted Python functions and wire them together on a canvas beside your draft. Type <code>/figure</code>, pick the node that draws the plot, and it goes into the document.</p>
      <p>The figure follows the flow: change a setting or the code and it's redrawn. <b>Pin</b> it to freeze a version for submission.</p>
    </div>
  </div>
</section>

<section class="kr-facts kr-wide">
  <div><h4>No LLM, no account</h4><p>Suggestions come from plain keyword search over your own claims, so every one can be explained.</p></div>
  <div><h4>Runs on your computer</h4><p>One program, opened in your browser. Your whole library is one file, and it works offline.</p></div>
  <div><h4>Fits how you already work</h4><p>Import a Mendeley BibTeX export or a Word draft; add papers from a DOI, a link or a bookmark button.</p></div>
</section>

<section class="kr-more kr-wide">
  <h3>Also in kenrei</h3>
  <div class="pair">
    <p><b>Evidence against a claim:</b> search PubMed for papers that push back on it, ranked by the sentence that disagrees most.</p>
    <p><b>Count keywords:</b> see what share of a PubMed query's papers mention each method or term.</p>
  </div>
</section>

<section class="kr-get kr-wide">
  <h3>Get kenrei</h3>
  <p>Download the program for Windows, macOS or Linux from <a href="https://github.com/ShashankRaoCoding/kenrei/releases">Releases</a> and run it; it opens at <code>http://127.0.0.1:8406</code>. Free and open source under Apache 2.0. Only adding a paper from a link, looking for evidence against a claim and counting keywords go online, and only when you use them.</p>
  <div class="kr-btns">
    <a class="primary" href="https://github.com/ShashankRaoCoding/kenrei/releases">Download</a>
    <a href="https://github.com/ShashankRaoCoding/kenrei/issues">Report an issue</a>
  </div>
</section>

<p><small>The recordings use a demo library about Mendelian randomisation. The papers are real; the data in the figure are simulated.</small></p>

</div>

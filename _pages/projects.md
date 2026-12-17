---
layout: page
title: research
permalink: /research/
description: Selected research projects.
nav: true
nav_order: 1
---

<style>
.research-list { --muted: #565656; --rule: #d6d6d6; color: #191919; line-height: 1.6; }
html[data-theme="dark"] .research-list { --muted: #bdbdbd; --rule: #555; color: #eee; }
.research-list :is(h2,h3,p,li,strong,a) { color: inherit; }
.research-list strong { font-weight: 600; }
.research-list a { text-decoration: underline; text-underline-offset: .16em; }
.research-list h2 { font-size: 1.6rem; font-weight: 500; margin: 0; }
.research-list h3 { font-family: Georgia, "Times New Roman", serif; font-size: clamp(1.2rem, 2.1vw, 1.45rem); line-height: 1.35; font-weight: 400; margin: 0 0 .5rem; text-wrap: balance; }
.research-list .work-head { display: flex; align-items: center; justify-content: space-between; gap: 1rem; margin: 2rem 0 1.25rem; }
.research-list .logos { display: flex; align-items: center; gap: 5%; width: min(55%, 410px); background: white; border-radius: 4px; }
.research-list .logos img { display: block; width: 27%; height: auto; }
.research-list .logos .mgh { width: 36%; aspect-ratio: 4.4; object-fit: cover; }
html[data-theme="dark"] .research-list .logos { padding: .5rem; }
.research-list section { margin: 1.6rem 0; padding-top: 1.5rem; border-top: 1px solid var(--rule); }
.research-list .byline { font-size: .95rem; color: var(--muted); line-height: 1.5; margin: 0 0 .85rem; }
.research-list p:not(.byline), .research-list li { hyphenate-limit-chars: 8 4 4; text-align: justify; -webkit-hyphens: auto; hyphens: auto; }
.research-list ul { padding-left: 1.3rem; list-style: disc; }
.research-list li { margin-bottom: .35rem; }
.research-list .applications { margin-bottom: .5rem; }
.research-list details { margin: 2.5rem 0 1.8rem; border-top: 2px solid currentColor; border-bottom: 1px solid var(--rule); }
.research-list summary { cursor: pointer; list-style: none; padding: 1.2rem 0; }
.research-list summary::-webkit-details-marker { display: none; }
.research-list summary h2 { display: flex; align-items: center; justify-content: space-between; }
.research-list summary h2::after { content: ""; width: .55em; height: .55em; border: solid currentColor; border-width: 0 2px 2px 0; transform: rotate(45deg); margin: 0 .35em .24em; }
.research-list details[open] summary h2::after { transform: rotate(225deg); margin-top: .42em; }
.research-list details section:first-of-type { margin-top: 0; }
.research-list #code--repositories { font-size: 1.2rem; margin-bottom: .5rem; }
@media (max-width: 580px) {
  .research-list .applications + ul li, .research-list #code--repositories + p { text-align: left; }
  .research-list .work-head { flex-direction: column; align-items: flex-start; }
  .research-list .logos { width: min(100%, 390px); }
}
</style>

<div class="research-list" lang="en">
  <div class="work-head">
  <h2 id="current-work">Current Work</h2>
  <div class="logos">
    <img width="144" src="{{ '/assets/img/research/HMS_horizontal.png' | relative_url }}" alt="Harvard Medical School">
    <img width="143" src="{{ '/assets/img/research/Broad_horizontal.png' | relative_url }}" alt="Broad Institute of MIT and Harvard">
    <img class="mgh" src="{{ '/assets/img/research/MGH_horizontal.png' | relative_url }}" alt="Massachusetts General Hospital">
  </div>
  </div>
  <p>In Dr. Bo Xia’s lab at the Broad Institute of MIT and Harvard, I use statistical modeling and deep learning to study how cells’ past experiences shape their future fate and how we might reprogram these lasting effects.</p>

  <section>
    <h3>Can one model capture motif-associated variation across epigenomic signals?</h3>
    <p class="byline"><strong>chroMEA</strong> · Epigenomic Modeling</p>
    <p>I developed <strong>chroMEA</strong> to move beyond locus-by-locus inspection and systematically quantify cell-to-cell variation in motif-associated epigenomic signals. Its statistically interpretable framework accommodates diverse signals, from narrow ATAC-seq peaks to broad histone modification domains.</p>
    <p class="applications">I am applying chroMEA to investigate:</p>
    <ul>
      <li><strong>Drug tolerance</strong> in triple-negative breast cancer (FOSL1)</li>
      <li><strong>Cell-state plasticity</strong> in Ewing sarcoma (TWIST1)</li>
      <li><strong>Cell identity</strong> across stem and progenitor cell populations (AP1)</li>
    </ul>
  </section>

  <section>
    <h3>How can we find regulators that restore function in aged T cells? How do we interpret screen hits?</h3>
    <p class="byline"><strong>Chromnitron</strong> · In collaboration with Dr. Debattama Sen’s lab at MGH</p>
    <p>I explored two complementary approaches to prioritize regulators for a combinatorial CRISPR screen in aged CD8⁺ T cells:</p>
    <ul>
      <li><strong>Genomic evidence</strong> — I used Chromnitron’s multimodal protein–DNA binding predictions to prioritize <strong>~60 candidates</strong>.</li>
      <li><strong>Literature evidence</strong> — I built an AI-agent workflow to review over 100,000 publications and prioritize <strong>~60 candidates</strong>.</li>
    </ul>
    <p class="applications">To help interpret screen hits, I examined how regulators might act together:</p>
    <ul>
      <li><strong>Adapted LDA</strong> (latent Dirichlet allocation) to identify groups of regulators predicted to bind the same chromatin regions. I compared these programs across age groups in four CD8⁺ T-cell states.</li>
    </ul>
  </section>

  <details>
    <summary><h2 id="other-research">Other Research</h2></summary>
  <section>
    <h3>Can a transposable element contribute to brain evolution?</h3>
    <p class="byline"><strong>Developmental &amp; Evolutionary Biology</strong><br>Supervised by Dr. Bo Xia, in collaboration with Dr. Aryeh Warmflash’s lab.</p>
    <p>I use comparative genomics and protein structure prediction to investigate how Alu-mediated alternative splicing of <em>WNT8A</em> may contribute to forebrain evolution in great apes.</p>
  </section>

  <section>
    <h3>How does an antimicrobial peptide reshape bacterial gene expression?</h3>
    <p class="byline"><strong>Microbial Transcriptomics</strong><br>Supervised by Dr. Chongde Wu.</p>
    <p>I used RNA-seq to investigate the transcriptional response of <em>Listeria monocytogenes</em> to bacteriocin L14 and explore its antibacterial mechanisms.</p>
  </section>

  <section>
    <h3>Can childhood experiences influence disease risk decades later?</h3>
    <p class="byline"><strong>Epidemiology</strong><br>Supervised by Dr. Xuelei Ma.</p>
    <p class="applications">I investigated the relationship between early-life experiences, smoking, and long-term health outcomes through two complementary studies:</p>
    <ul>
      <li><strong>Disease risk</strong> — Examining childhood adversity and subsequent lung cancer risk using UK Biobank data.</li>
      <li><strong>Disease prevention</strong> — Comparing digital smoking-cessation interventions across 152 randomized controlled trials.</li>
    </ul>
  </section>
  </details>
  <h2 id="code--repositories">Code &amp; Repositories</h2>
  <p>Public code and repositories are available on <a href="https://github.com/SihengTao">GitHub</a>.</p>
</div>

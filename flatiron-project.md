---
layout: page
title: "Interactive Research Statement"
permalink: /flatiron/project/
sitemap: false
noindex: true
comments: false
---

<style>
  .fm-lead { font-size: 1.15em; line-height: 1.5; border-left: 5px solid #d12d88; padding: 4px 0 4px 16px; margin: 8px 0 28px; }
  .fm-card { border: 3px solid #1b1b1b; border-radius: 18px; box-shadow: 5px 5px 0 #1b1b1b; padding: 18px 22px 8px; margin: 0 0 30px; }
  .fm-card h3 { font: 400 clamp(17px, 2.3vw, 22px) 'Archivo Black', sans-serif; text-transform: uppercase; letter-spacing: .02em; margin: 0 0 4px; }
  .fm-papers { font: 400 13px 'Space Mono', monospace; color: #4a3a63; margin: 0 0 12px; }
  .fm-label { font: 700 12px 'Space Mono', monospace; text-transform: uppercase; letter-spacing: .08em; margin: 14px 0 4px; }
  .fm-card p, .fm-card li { line-height: 1.5; }
  .fm-card ul { margin-top: 4px; padding-left: 1.2em; }
  .fm-card li { margin-bottom: 8px; }
  .fm-bg { border: 2px dashed #6a4cb0; border-radius: 12px; padding: 8px 16px; margin: 4px 0 8px; background: rgba(255,255,255,.35); }
  .fm-bg summary { cursor: pointer; font: 700 13px 'Space Mono', monospace; text-transform: uppercase; letter-spacing: .06em; color: #4a3a63; }
  .fm-bg li { margin: 6px 0; line-height: 1.45; }
  .fm-map { display: flex; flex-wrap: wrap; gap: 14px; margin: 6px 0 10px; }
  .fm-step { flex: 1 1 calc(50% - 14px); min-width: 200px; border: 3px solid #1b1b1b; border-radius: 16px; box-shadow: 4px 4px 0 #1b1b1b; padding: 10px 12px 12px; }
  .fm-step .n { display:inline-block; background:#fff; border:2px solid #1b1b1b; border-radius:999px; padding:1px 10px; margin-bottom:4px; font: 400 13px 'Archivo Black', sans-serif; letter-spacing: .04em; }
  .fm-step .t { font: 700 14px/1.3 'Space Mono', monospace; margin: 2px 0 6px; }
  .fm-step svg { display: block; width: 100%; height: 64px; }
  .fm-step .d { font-size: .86em; line-height: 1.4; margin: 6px 0 0; }
  .fm-step.math { outline: 3px dashed #d12d88; outline-offset: 4px; }
  .fm-where { border-left: 5px solid #6a4cb0; padding: 6px 0 6px 14px; margin: 18px 0 26px; font-size: 1.02em; line-height: 1.5; }
  .fm-chips { margin: 0 0 6px; }
  .fm-chip { display: inline-block; font: 700 11px 'Space Mono', monospace; text-transform: uppercase; letter-spacing: .06em; border: 2px solid #1b1b1b; border-radius: 999px; padding: 2px 9px; margin: 0 4px 4px 0; }
  .fm-step { cursor: pointer; transition: transform .12s, box-shadow .12s; }
  .fm-step:hover, .fm-step:focus-visible { transform: translate(-2px,-2px); box-shadow: 6px 6px 0 #1b1b1b; outline: none; }
  .fm-step[aria-expanded="true"] { transform: translate(-2px,-2px); box-shadow: 6px 6px 0 #1b1b1b, 0 0 0 4px #fff inset; }
  .fm-step .more { font: 700 11px 'Space Mono', monospace; text-transform: uppercase; letter-spacing: .06em; margin-top: 8px; }
  .fm-hint { font: 400 13px 'Space Mono', monospace; color: #4a3a63; margin: 0 0 8px; }
  .fm-detail { border: 3px solid #1b1b1b; border-radius: 16px; box-shadow: 4px 4px 0 #1b1b1b; padding: 14px 20px 6px; margin: 4px 0 8px; background: rgba(255,255,255,.55); }
  .fm-detail h4 { font: 400 16px 'Archivo Black', sans-serif; text-transform: uppercase; margin: 0 0 8px; }
  .fm-detail p, .fm-detail li { line-height: 1.5; }
  .fm-detail .eq { font-family: 'Times New Roman', serif; font-size: 1.12em; text-align: center; margin: 10px 0; }
  @media (prefers-reduced-motion: reduce) { .fm-step { transition: none; } }
  .fm-qs { display: flex; flex-wrap: wrap; gap: 14px; margin: 10px 0 16px; }
  .fm-q { flex: 1 1 220px; border: 3px solid #1b1b1b; border-radius: 14px; box-shadow: 4px 4px 0 #1b1b1b; padding: 12px 16px; font-size: 1.08em; line-height: 1.4; }
  .fm-q b { font: 400 20px 'Archivo Black', sans-serif; margin-right: 6px; }
  .fm-goal { border: 3px solid #1b1b1b; border-radius: 18px; box-shadow: 5px 5px 0 #1b1b1b; background: #fff6b0; padding: 16px 22px; margin: 6px 0 26px; }
  .fm-goal h3 { font: 400 clamp(17px,2.3vw,22px) 'Archivo Black', sans-serif; text-transform: uppercase; margin: 0 0 6px; }
  .fm-goal p { line-height: 1.5; margin: 6px 0; }
  .fm-step .ans { display:inline-block; font: 700 11px 'Space Mono', monospace; text-transform: uppercase; letter-spacing:.05em; background:#fff; border:2px solid #1b1b1b; border-radius:999px; padding:1px 8px; margin-top:8px; }
  .fm-detail[hidden], .fm-detail section[hidden] { display: none !important; }
  .fm-map { position: relative; }
  .fm-map > .fm-detail { flex: 1 1 100%; position: relative; margin: 2px 0 6px; }
  .fm-map > .fm-detail::before { content: ""; position: absolute; top: -16px; left: calc(var(--notch-x, 50%) - 14px); border: 14px solid transparent; border-top: 0; border-bottom: 16px solid #1b1b1b; }
  .fm-map > .fm-detail::after { content: ""; position: absolute; top: -13px; left: calc(var(--notch-x, 50%) - 10px); border: 10px solid transparent; border-top: 0; border-bottom: 12px solid var(--panel-bg, #fff); }
  .fm-step[aria-expanded="true"] { outline: 3px solid #1b1b1b; outline-offset: 3px; }
  .fm-detail .fm-card { box-shadow: 3px 3px 0 #1b1b1b; margin: 6px 0 16px; }
  .fm-detail sub { vertical-align: sub; font-size: .72em; } .fm-detail sup { vertical-align: super; font-size: .72em; }
  .fm-legend { font: 400 13px/1.5 'Space Mono', monospace; background: rgba(255,255,255,.6); border: 2px solid #1b1b1b; border-radius: 10px; padding: 8px 12px; margin: 8px 0 0; }
  .fm-legend span { font-weight: 700; }
  .fm-flow { display:block; width:100%; height:auto; margin: 4px 0 18px; }
  .fm-qlist { list-style: none; padding: 0 0 0 16px; margin: 6px 0 14px; border-left: 4px solid #1b1b1b; }
  .fm-qlist li { font-size: 1.08em; line-height: 1.45; margin: 8px 0; display: flex; gap: 10px; align-items: baseline; }
  .fm-qlist .qn { flex: none; font: 400 13px 'Archivo Black', sans-serif; border: 2px solid #1b1b1b; border-radius: 50%; width: 24px; height: 24px; display: inline-flex; align-items: center; justify-content: center; }
  .fm-plain { line-height: 1.55; margin: 0 0 18px; }
  .fm-parts { list-style: none; padding: 0; margin: 8px 0 12px; }
  .fm-parts li { line-height: 1.55; margin: 0 0 12px; }
  .fm-parts .pill { display: inline-block; font: 400 12px 'Archivo Black', sans-serif; text-transform: uppercase; letter-spacing: .03em; border: 2px solid #1b1b1b; border-radius: 999px; padding: 1px 10px; margin-right: 4px; }
  .fm-evidence { border: 3px solid #1b1b1b; border-radius: 18px; box-shadow: 5px 5px 0 #1b1b1b; background: #fbd3f2; padding: 16px 22px 8px; margin: 10px 0 24px; }
  .fm-evidence h3 { font: 400 clamp(17px,2.3vw,22px) 'Archivo Black', sans-serif; text-transform: uppercase; margin: 0 0 8px; }
  .fm-evidence p, .fm-evidence li { line-height: 1.55; }
  .fm-part { border: 3px solid #1b1b1b; border-radius: 16px; box-shadow: 4px 4px 0 #1b1b1b; margin: 0 0 16px; background: var(--pastel); overflow: hidden; }
  .fm-part > summary { list-style: none; cursor: pointer; background: var(--neon); padding: 12px 16px; line-height: 1.5; }
  .fm-part > summary::-webkit-details-marker { display: none; }
  .fm-part > summary .pill { display: inline-block; font: 400 12px 'Archivo Black', sans-serif; text-transform: uppercase; border: 2px solid #1b1b1b; border-radius: 999px; padding: 1px 10px; margin-right: 4px; background: #fff; }
  .fm-part > summary .more { display: block; margin-top: 10px; }
  .fm-part > summary .more::after { content: "▸ Open: details, figures and the math"; display: inline-block; font: 700 12px 'Space Mono', monospace; text-transform: uppercase; letter-spacing: .05em; background: #1b1b1b; color: #fff; border-radius: 999px; padding: 5px 14px; box-shadow: 3px 3px 0 #fff; }
  .fm-part[open] > summary .more::after { content: "▾ Close"; background: #fff; color: #1b1b1b; box-shadow: none; outline: 2px solid #1b1b1b; }
  .fm-part > summary:hover .more::after { transform: translateY(-1px); }
  .fm-part > summary:hover { filter: brightness(1.04); }
  .fm-part-body { padding: 6px 20px 8px; border-top: 3px solid #1b1b1b; }
  .fm-part-body p, .fm-part-body li { line-height: 1.55; }
  .fm-part-body .eq { font-family: 'Times New Roman', serif; font-size: 1.12em; text-align: center; margin: 10px 0; }
  .fm-part-body sub { vertical-align: sub; font-size: .72em; } .fm-part-body sup { vertical-align: super; font-size: .72em; }
  .fm-part-body .fm-card { box-shadow: 3px 3px 0 #1b1b1b; margin: 6px 0 16px; }
  .fm-eqtable { width: 100%; border-collapse: collapse; margin: 6px 0 12px; }
  .fm-eqtable td { border-top: 1px solid rgba(27,27,27,.25); padding: 8px 6px; vertical-align: top; line-height: 1.45; }
  .fm-eqtable td.eqc { font-family: 'Times New Roman', serif; font-size: 1.05em; white-space: nowrap; width: 42%; }
  @media (max-width: 640px) { .fm-eqtable td { display: block; width: auto !important; white-space: normal !important; } }
  .fm-fold { display: block; width: 100%; max-width: 560px; height: auto; margin: 8px auto 6px; background: rgba(255,255,255,.55); border: 2px solid #1b1b1b; border-radius: 12px; }
  .fm-mathline { background: rgba(255,255,255,.7); border: 2px dashed #1b1b1b; border-radius: 10px; padding: 8px 12px; margin: 10px 0 12px; }
  .fm-qh { font: 400 15px 'Archivo Black', sans-serif; text-transform: none; color: #b8551c; margin: 26px 0 6px; }
  /* links to the parts: each in its part's color */
  a[href="#measure"]:not(svg a), a[href="#model"]:not(svg a), a[href="#fit"]:not(svg a), a[href="#combine"]:not(svg a), a[href="#explain"]:not(svg a) { color: #1b1b1b; text-decoration: none; font-weight: 700; padding: 0 5px; border-radius: 6px; border: 1.5px solid #1b1b1b; white-space: nowrap; }
  a[href="#measure"]:not(svg a) { background: #fbe919; }
  a[href="#model"]:not(svg a) { background: #ee5fd4; }
  a[href="#fit"]:not(svg a) { background: #7fd8e8; }
  a[href="#combine"]:not(svg a) { background: #c9a7ff; }
  a[href="#explain"]:not(svg a) { background: #ffa86b; }
  a[href="#measure"]:not(svg a):hover, a[href="#model"]:not(svg a):hover, a[href="#fit"]:not(svg a):hover, a[href="#combine"]:not(svg a):hover, a[href="#explain"]:not(svg a):hover { filter: brightness(1.08); text-decoration: underline; }
</style>

<p class="fm-lead">Chronic pain, irritable bowel syndrome, autoimmune disease, anxiety disorders and sensory over-responsivity are comorbid far beyond chance, yet each is diagnosed and treated as a separate condition. The hypothesis, which Luca Estinto and I developed together in our essay <a href="/biome/">Biome of Overstimulation</a>, is <b>one latent mechanism with many phenotypes</b>: a deficit in habituation, the nervous system’s failure to attenuate its response to a repeated stimulus. The project builds a latent-variable model of this comorbidity around two questions:</p>

<ol class="fm-qlist">
  <li><span class="qn" style="background:#ee5fd4">1</span>Is there a single shared latent state, rather than several independent mechanisms?</li>
  <li><span class="qn" style="background:#7fd8e8">2</span>What determines which phenotype it produces in a given person?</li>
</ol>

<p>The model should be predictive: from a small set of measurements, estimate each person’s latent severity and its organ-system loading, and forecast which diagnoses they will accrue. <b>If it holds, clinical trials can stratify patients by mechanism rather than by diagnosis.</b></p>

<div class="fm-evidence" id="why-one" style="scroll-margin-top:80px">
<h3>Why I think it is one thing</h3>
<p><b>The evidence so far is pairwise.</b> Each known link connects two conditions at a time, and each pair was found in a different population: autoimmune disease before mood disorders in 3.56 million Danes; stress-related disorders before autoimmune disease in 106,464 Swedes; sensory over-responsivity and anxiety before gut problems in autistic children. Putting the pairs together cannot distinguish one shared cause from several overlapping ones. That needs every condition measured in the same people, which is what this project builds toward.</p>
<iframe id="pairs-figure" class="biome-embed" src="/embeds/one-fault.html?act=0" title="Six conditions, with each known link coloured by the group of people it was found in" loading="lazy" allowtransparency="true" style="scroll-margin-top:80px;display:block;background:transparent;width:100%;height:580px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p><b>The strongest mechanistic clue.</b> In mice, keeping gut enterochromaffin cells active made the gut hypersensitive to stretch, and the hypersensitivity <i>outlasted the stimulus</i>; the same cells drove anxiety-like behavior, which went away when serotonin signalling was blocked (Bayrer et al., 2023). A sensitivity that persists after the stimulus is gone is exactly what this project proposes to measure, and it is measurable over time rather than asked about once in a questionnaire.</p>
</div>

<p class="fm-hint">How the parts connect:</p>
<svg class="fm-flow" viewBox="0 0 760 380" role="img" aria-label="Fit computes Model while keeping the correlations; Measure feeds each person's profile into Model; Combine joins studies through their overlapping tests; Explain gives the mechanism behind Model; Model's output is trials by mechanism">
  <defs><marker id="fa" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#1b1b1b"/></marker></defs>
  <g font-family="Space Mono, monospace" fill="#1b1b1b">
    <!-- Explain (top) -->
    <a href="#explain" style="cursor:pointer">
    <rect x="283" y="8" width="194" height="58" rx="12" fill="#1b1b1b"/><rect x="279" y="4" width="194" height="58" rx="12" fill="#ffa86b" stroke="#1b1b1b" stroke-width="3"/>
    <text x="376" y="28" text-anchor="middle" font-weight="700" font-size="15">EXPLAIN</text>
    <text x="376" y="48" text-anchor="middle" font-size="12.5">the mechanism behind it</text>
    </a>
    <!-- Measure (left) -->
    <a href="#measure" style="cursor:pointer">
    <rect x="13" y="136" width="170" height="70" rx="12" fill="#1b1b1b"/><rect x="9" y="132" width="170" height="70" rx="12" fill="#fbe919" stroke="#1b1b1b" stroke-width="3"/>
    <text x="94" y="156" text-anchor="middle" font-weight="700" font-size="15">MEASURE</text>
    <text x="94" y="176" text-anchor="middle" font-size="12.5">one slope per test,</text><text x="94" y="191" text-anchor="middle" font-size="12.5">per person</text>
    </a>
    <!-- Model (center) -->
    <a href="#model" style="cursor:pointer">
    <rect x="283" y="126" width="194" height="90" rx="14" fill="#1b1b1b"/><rect x="279" y="122" width="194" height="90" rx="14" fill="#ee5fd4" stroke="#1b1b1b" stroke-width="3"/>
    <text x="376" y="146" text-anchor="middle" font-weight="700" font-size="15">MODEL</text>
    <text x="376" y="167" text-anchor="middle" font-size="13.5">h = s × u, in groups</text>
    <text x="376" y="186" text-anchor="middle" font-size="12.5">answers both</text><text x="376" y="200" text-anchor="middle" font-size="12.5">questions</text>
    </a>
    <!-- Combine (bottom left) -->
    <a href="#combine" style="cursor:pointer">
    <rect x="13" y="312" width="170" height="58" rx="12" fill="#1b1b1b"/><rect x="9" y="308" width="170" height="58" rx="12" fill="#c9a7ff" stroke="#1b1b1b" stroke-width="3"/>
    <text x="94" y="328" text-anchor="middle" font-weight="700" font-size="15">COMBINE</text>
    <text x="94" y="348" text-anchor="middle" font-size="12.5">model how to</text><text x="94" y="361" text-anchor="middle" font-size="12.5">join the studies</text>
    </a>
    <!-- Trials (right) -->
    <rect x="585" y="136" width="166" height="70" rx="12" fill="#1b1b1b"/><rect x="581" y="132" width="166" height="70" rx="12" fill="#fff" stroke="#1b1b1b" stroke-width="3"/>
    <text x="664" y="156" text-anchor="middle" font-weight="700" font-size="15">TRIALS</text>
    <text x="664" y="176" text-anchor="middle" font-size="12.5">enroll by</text><text x="664" y="191" text-anchor="middle" font-size="12.5">mechanism</text>
    <!-- Fit (bottom center, under Model) -->
    <a href="#fit" style="cursor:pointer">
    <rect x="265" y="300" width="230" height="76" rx="14" fill="#1b1b1b"/><rect x="259" y="294" width="230" height="76" rx="14" fill="#7fd8e8" stroke="#1b1b1b" stroke-width="3.5"/>
    <text x="374" y="318" text-anchor="middle" font-weight="700" font-size="17">FIT</text>
    <text x="374" y="339" text-anchor="middle" font-size="12.5">the computation behind Model,</text><text x="374" y="355" text-anchor="middle" font-size="12.5">the core methods</text>
    </a>
    <!-- arrows -->
    <line x1="180" y1="167" x2="274" y2="167" stroke="#1b1b1b" stroke-width="2.5" marker-end="url(#fa)"/>
    <text x="227" y="158" text-anchor="middle" font-size="12">profile h</text>
    <line x1="474" y1="167" x2="576" y2="167" stroke="#1b1b1b" stroke-width="2.5" marker-end="url(#fa)"/>
    <text x="525" y="150" text-anchor="middle" font-size="12">severity,</text><text x="525" y="161" text-anchor="middle" font-size="12">phenotype</text>
    <line x1="376" y1="290" x2="376" y2="218" stroke="#1b1b1b" stroke-width="3" marker-end="url(#fa)"/>
    <text x="388" y="260" font-size="12">fits Model, keeps the correlations</text>
    <line x1="186" y1="312" x2="272" y2="218" stroke="#1b1b1b" stroke-width="2.5" marker-end="url(#fa)"/>
    <g transform="rotate(-47.5 229 265)"><text x="229" y="259" text-anchor="middle" font-size="11">more people,</text><text x="229" y="278" text-anchor="middle" font-size="11">more tests</text></g>
    <line x1="376" y1="67" x2="376" y2="115" stroke="#1b1b1b" stroke-width="2.5" stroke-dasharray="6 4" marker-end="url(#fa)"/>
    <text x="388" y="94" font-size="12">why the groups exist, why flares persist</text>
  </g>
</svg>
<div class="fm-plain">
<p>The proposed project has five main parts. Each one opens: press <b>▸ Open</b> on a part to see its details, figures and the math behind it.</p>
<details class="fm-part" id="measure" style="scroll-margin-top:80px;--neon:#fbe919;--pastel:#fff6b0">
<summary><span class="pill">Measure</span> <b>Re-analyze data that already exists.</b> Studies have already given people the same stimulus many times in a row and recorded every response. From those recordings I estimate, for each person and each test, how much their response <i>fails to fade</i>, with an error bar. The current score (the change between two blocks of trials) is too crude to settle the question; a slope fitted to every trial is not. <span class="more"></span></summary>
<div class="fm-part-body">
<p class="fm-mathline"><b>The math here:</b> Bayesian measurement models fitted to every trial: an ordinal model for pain ratings, a single-trial amplitude model for evoked potentials, and an event-rate model for skin responses.</p>
<iframe class="biome-embed" src="/embeds/one-fault.html?act=1" title="Response amplitude over ten identical stimuli, healthy versus non-habituating" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:360px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p>Reduced habituation is well replicated in chronic headache, but findings in other chronic pain conditions are mixed (van der Miesen et al., 2023). The first step needs no new experiment. A group in Zurich has already recorded pain ratings, evoked potentials and skin responses to every one of a series of identical heat pulses, in patients and healthy people. Michèle Hubli’s group at Balgrist retains the single-trial data and is interested in a more detailed analysis. Because clinical data cannot leave Balgrist, I would build and validate the model at CCM on simulated data, and run it on their recordings with her group. They scored it with a two-point measure: the percent change between the averages of two blocks of 15 to 20 identical stimuli, which the authors note may not capture the full curve. In patients, habituation was preserved, even with clinical signs of central sensitization; in healthy participants it varied widely, and the three readouts did not correlate (De Schoenmacker et al., 2024). Both results cut against the simple version of this idea, but neither settles it. Noisy single responses are set to zero, non-responders are dropped, and the index is capped. A null from an estimator like that is weak evidence, and three such scores failing to correlate cannot tell three phenomena from one hidden decrement seen through three noisy instruments.</p>
<p>Instead, one measurement model per channel, fitted to every trial, with the decrement as a latent quantity:</p>
<ul>
<li><b>Pain rating:</b> an ordinal response, with a person-specific scale and drift in where people anchor.</li>
<li><b>Evoked potential:</b> an amplitude with single-trial noise, whose early component habituates.</li>
<li><b>Skin (sympathetic) response:</b> an event that occurs at some rate.</li>
</ul>
<p>Each channel then reports the same quantity with a known distortion, and the agreement between channels becomes a parameter with a posterior instead of a correlation coefficient. For person <i>i</i> the output is a profile <i>h<sub>i</sub></i>, one slope per channel (skin, gut, evoked response, questionnaire …), each with an error bar. Run on the existing recordings, this decides early, and cheaply, whether the rest of the project is worth doing.</p>
<p class="fm-label" id="worms">Remark: a test run on worms</p>
<p style="color:#1f4fd1">I tried this first on open worm data: 135 strains, each with a mutation in a gene tied to autism, tapped 30 times and then once more after a five minute break <a href="#psr-mcdiarmid">[5]</a>. A few things went wrong, and each one says something about how to measure. A worm that barely reacts can’t get much calmer, so a weak reaction looked like weak habituation. The intensity of the response has to be measured on its own, and the fade relative to it. Most worms, even the unmutated ones, were still calming down at tap 30, and when you stop that early, a slow worm looks like it settles at a higher intensity of response than it really does (click through the figure below). So the taps have to go on until the response stops dropping. One tap after the break was too noisy to see how much came back, so it takes a few. And worms tested on the same day looked alike whatever their gene, so each strain should be compared with the healthy worms from its own day, and each patient with the healthy people from their own session.</p>
<iframe class="biome-embed" src="/embeds/fade-window.html" title="Why 30 taps are not enough: a slow fade looks like it settles higher when the experiment stops too early" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:560px;border:0;margin:1rem 0 1.2rem;"></iframe>
</div>
</details>
<details class="fm-part" id="model" style="scroll-margin-top:80px;--neon:#ee5fd4;--pastel:#fbd3f2">
<summary><span class="pill">Model</span> <b>Turn those numbers into a severity and a pattern.</b> Severity is how much of the deficit a person has; pattern is which systems it hits (gut, skin, mood). The model groups people by pattern and answers both questions: is it one shared state, and what decides the phenotype? <span class="more"></span></summary>
<div class="fm-part-body">
<p class="fm-mathline"><b>The math here:</b> a mixture of von Mises–Fisher distributions on the sphere, and Bayesian model comparison (one shared severity against one unrelated deficit per test).</p>
<p><b>What we measure.</b> For each person, <a href="#measure">Measure</a> gives one number per test: how much that person’s response <i>fails</i> to fade. The tests: a skin heat test, pain build-up with repetition, pain inhibition, a gut balloon test, brain responses, and a sensory questionnaire. Together these numbers form the person’s <b>profile</b>, <i>h</i>.</p>
<p><b>How the model reads a profile.</b> It splits it into two parts:</p>
<p class="eq"><i>h</i> = <i>s</i> × <i>u</i></p>
<ul>
<li><b><i>s</i>, severity:</b> how big the profile is, that is, how much of the deficit the person has.</li>
<li><b><i>u</i>, pattern:</b> the shape of the profile, which systems it hits most: gut, skin or mood.</li>
</ul>
<p>A person with the same <i>s</i> but <i>u</i> pointing toward the visceral channel presents as IBS, and one pointing toward the cutaneous channel presents as chronic pain. <b>The claim is that <i>s</i> separates people with these conditions from people without them, and <i>u</i> predicts which diagnoses they collect.</b></p>
<p>Drag the point to move one person around: the corners are skin, gut and brain, and where the point sits is that person’s pattern.</p>
<iframe class="biome-embed" src="/embeds/one-fault.html?act=2" title="Direction simplex with draggable patient point" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:520px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p><b>How people are grouped.</b> The model assumes people fall into a few groups. Each group has a typical pattern (a phenotype, like “mostly gut”), and its members cluster tightly around it. Written out, with vMF a bell curve on a sphere:</p>
<p class="eq"><i>s<sub>i</sub></i> ∼ <i>p<sub>s</sub></i>, &nbsp; group <i>c<sub>i</sub></i> ∼ Cat(π), &nbsp; <i>u<sub>i</sub></i> | <i>c<sub>i</sub></i> = <i>j</i> ∼ vMF(μ<sub><i>j</i></sub>, κ<sub><i>j</i></sub>)</p>
<p>Here μ<sub><i>j</i></sub> is group <i>j</i>’s typical pattern, κ<sub><i>j</i></sub> how tightly its members stick to it, and π<sub><i>j</i></sub> how common it is.</p>
<p><b>How this answers the two questions.</b></p>
<ul>
<li><b>Is it one shared state?</b> Compare two models: one where a single severity <i>s</i> drives every test, and one where each test has its own unrelated problem. Then check whether the patterns form a few tight groups (3 to 6) or are scattered.</li>
<li><b>What decides the phenotype?</b> The group a person’s pattern falls into. Two tests: a pattern measured once should predict that person’s future diagnoses better than any single test; and it should stay the same across visits, while severity rises and falls with flares.</li>
</ul>
<p>On the biological side, the natural question is which genetic variants shift <i>u</i> and which shift <i>s</i>; a variant that moves gut symptoms without moving <i>s</i> is evidence for a separate cause.</p>
<p>What the population of patterns should look like under each hypothesis, and what one person looks like over a year (severity moves, pattern stays):</p>
<iframe class="biome-embed" src="/embeds/one-fault.html?act=3" title="Population of direction points on the simplex under three hypotheses" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:520px;border:0;margin:1rem 0 1.2rem;"></iframe>
<iframe class="biome-embed" src="/embeds/one-fault.html?act=5" title="One person over twelve months: severity rises and falls while direction stays put, or drifts" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:420px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p>There is precedent. In neuropathic pain from different causes (diabetes, shingles, nerve injury), quantitative sensory testing (QST) profiles of around a thousand patients fall into three clusters (sensory loss, thermal hyperalgesia, mechanical hyperalgesia), and <b>every cluster occurs across every cause of pain</b>: the clusters follow mechanism, not diagnosis (Baron et al., 2017). The authors propose using these clusters to select patients for drug trials, which is the use I have in mind for <i>u</i>. In autism, sensory profiles of over a thousand children fall into four subtypes, which differ both in how strong the sensory responses are overall and in which kinds of response dominate, and about nine in ten children are in the same subtype a year later (Ausderau et al., 2014). Neither study measured habituation itself.</p>
<p>Both answers depend on whether the tests move <i>together</i> across people, which in a statistical model is the correlation between them in the posterior. Fitting the model at cohort scale without losing those correlations is the inference problem in <a href="#fit">Fit</a>.</p>
</div>
</details>
<details class="fm-part" id="fit" style="scroll-margin-top:80px;--neon:#7fd8e8;--pastel:#d2f2f8">
<summary><span class="pill">Fit</span> <b>Fit the model without losing the correlations.</b> Telling one shared state from several depends on correlations between parameters in the posterior, and the fast approximations needed at this scale tend to shrink exactly those correlations. Building approximations that keep them is the work I would do at CCM. <span class="more"></span></summary>
<div class="fm-part-body">
<p class="fm-mathline"><b>The math here:</b> mean-field variational inference and the shrinkage-delinkage analysis from <b>Lawrence Saul’s group</b>; batch-and-match variational inference from the same group, extended to a hierarchical form and to the sphere (projected normal, von Mises–Fisher); checks against long MCMC runs.</p>
<p><a href="#measure">Measure</a>, <a href="#model">Model</a> and <a href="#combine">Combine</a> all come down to the same computation: a posterior over population parameters θ (channel loadings, cluster parameters, measurement-model parameters) and, for each of <i>N</i> people, latent variables <i>z<sub>i</sub></i> = (<i>s<sub>i</sub></i>, <i>u<sub>i</sub></i>) together with their per-channel habituation rates. Both questions are answered by correlations in that posterior: between channels, between <i>s</i> and <i>u</i>, and between each <i>z<sub>i</sub></i> and θ. The last kind is what links the studies: a person in SPARK (a large autism study) and a person in a national health registry share no measurements, so what one study says about another passes only through θ.</p>
<p>At cohort scale the default is mean-field variational inference, which treats θ and every <i>z<sub>i</sub></i> as independent in the posterior. It still estimates θ, but it loses the links between each person and the population. Lawrence Saul’s group has worked out exactly what this loses:</p>
<div class="fm-card" style="background:#fff">
  <h3>What fast approximations lose</h3>
  <p class="fm-papers">Margossian &amp; Saul 2023 <a href="#m1">[1]</a> · Margossian, Pillaud-Vivien &amp; Saul 2024 <a href="#m2">[2]</a></p>
  <p>A mean-field fit of a correlated posterior sets the correlations to zero and shrinks the variances, and however it is fitted it gets at most one of three measures of spread right: variances, precisions, or overall spread (the table next to the slider). In my project the one-state model has the most strongly coupled posterior, so the approximation fits it worst, and the answer tilts toward “several independent conditions” even when one state is true. It would also report the link between cohorts as absent.</p>
</div>
<p>The figure shows the problem on two tests, skin and gut:</p>
<p class="fm-legend"><span style="color:#d12d88">● pink ellipse and dots</span>: the true posterior, no approximation; tilted because skin and gut share one severity. <span style="color:#2a7fb8">● blue circle</span>: the fast approximation (mean-field, fitted the standard way). <span style="color:#6a4cb0">◌ dashed circle</span>: mean-field fitted another way. Slide to change how strongly skin and gut truly move together: the ellipse stretches, the circles stay round.</p>
<iframe class="biome-embed" src="/embeds/mean-field.html" title="Two channels sharing one severity, and their mean-field approximations" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:540px;border:0;margin:1rem 0 1.2rem;"></iframe>
<div class="fm-card" style="background:#fff">
  <h3>Methods that keep the correlations</h3>
  <p class="fm-papers">Cai, Modi, Pillaud-Vivien, Margossian, Gower, Blei &amp; Saul 2024 <a href="#m3">[3]</a> · Modi, Cai &amp; Saul 2024 <a href="#mbmp">[4]</a></p>
  <p><b>The core of what I propose to do at CCM is an approximation that keeps these correlations, shaped like the model.</b> It has a full-covariance factor for θ, which is low-dimensional, and for each person a Gaussian over <i>s<sub>i</sub></i> and the per-channel habituation rates given θ, with low-rank-plus-diagonal covariance. <b>The approximation keeps the coupling between each person and the population, which is how one study informs another, at a cost linear in the number of people.</b></p>
  <p>Lawrence Saul’s group developed batch-and-match, a score-based method for fitting full-covariance Gaussian approximations <a href="#m3">[3]</a>, and has since extended it to low-rank-plus-diagonal covariance for high-dimensional problems <a href="#mbmp">[4]</a>. Their code is open, and I would build on it. What is new here is the structure: instead of one generic covariance over all unknowns, the approximation follows the model, with one block for θ, one block for each person, and the links between each person and θ. A Gaussian is the wrong shape for the pattern <i>u<sub>i</sub></i>: it is a unit vector, so it lives on the sphere <i>S</i><sup><i>k</i>−1</sup>, where <i>k</i> is the number of tests. The next step is to carry these methods over to distributions on the sphere, such as the projected normal and the von Mises–Fisher distribution.</p>
  <p class="fm-label">What I would prove</p>
  <p>Once these methods work, I want to know how much they actually need. This means extending the shrinkage-delinkage analysis from variances to the comparison itself: how far a factorized or low-rank approximation biases one shared state against several, depending on the true correlation and the rank kept. <b>This would tell us, before any fitting, how much structure an approximation needs to keep to get the comparison right.</b></p>
</div>
<p>An approximation is a choice of which cells of the posterior correlation matrix to keep. Mine keeps every correlation the two questions depend on, and its cost still grows only linearly with the number of people.</p>
<iframe class="biome-embed" src="/embeds/covariance.html" title="Covariance grid: which correlations mean-field, the structured approximation and full covariance keep, and their cost" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:560px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p>I would build a simulator first. It creates virtual people whose habituation I choose, runs the gain model from <a href="#explain">Explain</a> for each of them, and turns the result into the noisy recordings each test in <a href="#measure">Measure</a> would give. Since each virtual person’s true habituation is known, I can check whether the methods recover it. The simulator can also create people with no shared state, who have a separate, unrelated deficit in each test, and recordings whose noise is not what the methods assume. A method checked only on data made by its own model can look right for that reason alone. I would also compare the methods with long MCMC runs on subsets of the data, checking for four things:</p>
<ul>
<li>that the correlations between channels are recovered;</li>
<li>that each person’s uncertainty for <i>s</i> and <i>u</i> is calibrated;</li>
<li>that the one-versus-several decision is right in both worlds;</li>
<li>and that the information-gain ranking (see <a href="#combine">Combine</a>) is stable.</li>
</ul>
<p>The code will be open source.</p>
</div>
</details>
<details class="fm-part" id="combine" style="scroll-margin-top:80px;--neon:#c9a7ff;--pastel:#efe6ff">
<summary><span class="pill">Combine</span> <b>Work out how to join studies that each measured different things.</b> No single study has every test: autism studies have sensory data, health registries have immune and psychiatric data. Joining them is not just pooling: it needs its own model of how each study’s partial view relates to the full picture. Combine builds that model, works out what the studies together can and cannot determine, and from that, which overlap would join them best: which test to add to which study, or a small group of people measured on everything. <span class="more"></span></summary>
<div class="fm-part-body">
<p class="fm-mathline"><b>The math here:</b> identifiability under the statistical matching problem, measurement models for data missing not at random, and ranking by expected information gain.</p>
<p><a href="#model">Model</a> assumes each person’s whole profile <i>h</i> is measured, but no single study measures all the tests. SPARK has sensory questionnaires and genomes but almost no immune data; national health registries have immune and psychiatric diagnoses but no sensory tests. A study that only saw skin tests cannot, on its own, say how skin relates to gut. When two variables are never measured in the same people, the data allow many possible relationships between them (the statistical matching problem), so fitting one larger model to the pairwise findings (<a href="#pairs-figure">the pairs figure above</a>) does not settle the question on its own.</p>
<p><b>Combining is itself a modeling problem.</b> Each study sees only part of each person’s profile, measured with its own instruments (a parent questionnaire here, a diagnosis code there). A diagnostic code is missing not at random, because it requires someone to have sought care. So before the studies can be joined, we need a model of how each partial view relates to the full profile, and a way to work out which parts of the full picture the studies, taken together, actually determine.</p>
<p><b>What makes joining possible: overlap.</b> If some people are measured on tests from both sides, those shared tests anchor everything. For example, a few hundred SPARK participants could do the full set of tests: a <i>bridge</i>. The model then places everyone, from every study, on the same map of severity and pattern.</p>
<p>Which study measures which test, and what a small bridge group adds:</p>
<iframe class="biome-embed" src="/embeds/one-fault.html?act=4&amp;bridge=1" title="Cohorts by channels observation grid with optional bridging sample" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:400px;border:0;margin:1rem 0 1.2rem;"></iframe>
<p>Joining the studies works when three things hold:</p>
<ul>
<li>every test is measured in at least one study;</li>
<li>the phenotype groups look different to at least one study;</li>
<li>and the studies overlap in a chain, sharing enough tests that the same group can be followed from one study to the next.</li>
</ul>
<p>I will work out which features of <i>s</i> and <i>u</i> can be recovered from studies that each measured only some systems, and how this improves as studies share measurements. <b>The output is a ranking of new measurements by expected information gain: which measurement, added to which study, would most sharpen the estimate of the pattern <i>u</i>.</b></p>
</div>
</details>
<details class="fm-part" id="explain" style="scroll-margin-top:80px;--neon:#ffa86b;--pastel:#ffe0c8">
<summary><span class="pill">Explain</span> <b>Model the mechanism.</b> A dynamical model of how the nervous system turns its own gain up and down: why the deficit persists once triggered, why flares come, and which system tips first, which is what sets a person’s pattern. <span class="more"></span></summary>
<div class="fm-part-body">
<p class="fm-mathline"><b>The math here:</b> geometric singular perturbation theory (Fenichel) with blow-up at the folds (Krupa and Szmolyan), cylindrical algebraic decomposition, and early-warning signals near tipping points.</p>
<p>Each body system has a gain, a volume knob on its response. When the same signal keeps arriving, a healthy system turns the gain down: that is habituation. But the gain also creeps up when strong signals persist, and past a tipping point it can no longer come back down, so the response stays loud after the stimulus is gone. I propose that this stuck-high state is the habituation deficit.</p>
<p>Slide right slowly, then back left. The dot jumps up at one tipping point (a fold) and only comes down at the other. Watch the measurements in the strip below get noisier and stickier just before the jump: the early warning of a flare.</p>
<iframe class="biome-embed" src="/embeds/fold.html" title="Interactive tipping point: settled response against resting gain, with repeated measurements below" loading="lazy" allowtransparency="true" style="display:block;background:transparent;width:100%;height:470px;border:0;margin:.8rem 0 1rem;"></iframe>
<h4 class="fm-qh">How does the gain get stuck?</h4>
<p>I model this on three timescales, with time constants τ<sub><i>r</i></sub>, τ<sub><i>a</i></sub> and τ<sub><i>g</i></sub>, a small τ meaning fast.</p>
<table class="fm-eqtable">
<tr><td class="eqc">τ<sub><i>r</i></sub> <i>ṙ</i> = −<i>r</i> + <i>g</i>·<i>I</i> ⁄ (σ + β<i>a</i>)</td><td>A fast response <i>r</i> to a stimulus of strength <i>I</i>, amplified by the gain <i>g</i> and damped by a brake <i>a</i>, where σ is the baseline damping and β the strength of the brake.</td></tr>
<tr><td class="eqc">τ<sub><i>a</i></sub> <i>ȧ</i> = −<i>a</i> + <i>r</i></td><td>The brake <i>a</i>, which builds while the response stays on.</td></tr>
<tr><td class="eqc">τ<sub><i>g</i></sub> <i>ġ</i> = −(<i>g</i> − <i>g</i><sub>0</sub>(<i>M</i>)) + <i>k</i>·<i>H</i>(<i>r</i>)</td><td>A slow gain that relaxes toward a resting level <i>g</i><sub>0</sub>(<i>M</i>) set by the microbiome state <i>M</i>, but is pushed up by sustained strong responses with strength <i>k</i>, through a switch <i>H</i>(<i>r</i>) = <i>r<sup>n</sup></i> ⁄ (<i>K<sup>n</sup></i> + <i>r<sup>n</sup></i>) that turns on once <i>r</i> passes the threshold <i>K</i>.</td></tr>
</table>
<p>Over months, the resting level <i>g</i><sub>0</sub> can itself rise through a vicious circle: a loud response causes stress, stress alters mucosal IgA, the antibody that shapes the gut microbiome <i>M</i>, and the altered microbiome raises <i>g</i><sub>0</sub>.</p>
<p>Because the three parts move at very different speeds (τ<sub><i>r</i></sub> ≪ τ<sub><i>a</i></sub> ≪ τ<sub><i>g</i></sub>), the fast ones settle first, and the resting states are the positive roots of</p>
<p class="eq"><i>P</i>(<i>x</i>) = (σ<i>x</i> + β<i>x</i>² − <i>I g</i><sub>0</sub>)(<i>K<sup>n</sup></i> + <i>x<sup>n</sup></i>) − <i>I k x<sup>n</sup></i>,</p>
<p>where <i>x</i> is the settled response. One root means the system always recovers. Three roots mean two stable states, normal and stuck high. A fold, the tipping point, is where two of these roots merge. Away from folds, geometric singular perturbation theory makes this reduction rigorous (Fenichel, 1979), and passing through a fold needs blow-up methods (Krupa and Szmolyan, 2001).</p>
<h4 class="fm-qh">Which system tips first?</h4>
<p>The resting states are the roots of a polynomial, so cylindrical algebraic decomposition maps which parameter values allow a person to get stuck and which always recover, with exact boundaries rather than a simulation grid. Each body system has its own gain, so these regions also say which system tips first. That gives a mechanistic account of the pattern <i>u</i>.</p>
<h4 class="fm-qh">Can a flare be seen coming?</h4>
<p>As a parameter drifts toward a fold, the system recovers more slowly from small disturbances, so repeated measurements become noisier and more correlated before the jump (Scheffer et al., 2009). The warning works only for a slow drift. A single large shock, such as an infection or an injury, can push a person over with no warning (Ditlevsen and Johnsen, 2010).</p>
<h4 class="fm-qh">What supports it?</h4>
<p>In mice, prolonged activation of gut enterochromaffin cells left the gut hypersensitive with no inflammatory trigger, and the anxiety-like behavior that came with it was reversed by blocking serotonin (Bayrer et al., 2023). In the model, this is the gain stuck high after its trigger is gone. In a Swedish national cohort, stress-related disorders raised the later risk of autoimmune disease (Song et al., 2018), which supports the immune side of the vicious circle.</p>
</div>
</details>
<p>Together they give what a trial needs: who has the state, how much, and in which form.</p>
</div>
<div class="fm-evidence" style="background:#fff">
<h3>What would show this wrong</h3>
<p>It would be strong evidence against the hypothesis if:</p>
<ul>
<li>habituation measured as a model-based rate turns out preserved in patients, as the Balgrist group found with a two-block measure;</li>
<li>the channels don’t actually move together once you account for each test’s own quirks;</li>
<li>knowing where someone’s deficit lands adds nothing beyond knowing how bad it is;</li>
<li>a person’s pattern wanders around from one visit to the next;</li>
<li>or the clusters predict someone’s next diagnosis no better than the single best test does.</li>
</ul>
<p>A clean negative, with the data behind it, would also change how these fields work.</p>
</div>

<div class="fm-goal" id="impact">
  <h3>Potential broader impact</h3>
  <p class="fm-label">Mechanism-based trial stratification</p>
  <p>A new measure changes care when it changes how treatments are developed and tested. Trials of drugs that target central sensitization now enroll by diagnosis, so a true effect in the mechanistically defined subgroup is diluted by everyone else. For example, if half of the people enrolled cannot respond, the average effect is cut in half and a trial needs about four times as many patients. With <i>s</i> and <i>u</i> estimated, a trial can enrich for the mechanism and use the habituation slope as an early pharmacodynamic endpoint. <b>The same drug can then be tested once against the shared mechanism, rather than five times against five diagnoses.</b></p>
  <p>What measuring a person would look like, if it all works. A short, non-invasive session: a few series of identical, repeated stimuli (heat or pressure on the skin, for example), each rated as it comes, plus a questionnaire, in a clinic or with a home kit. The model turns that into a severity and a pattern, each with its uncertainty. Which few tests are enough is exactly what the information-gain ranking in <a href="#combine">Combine</a> decides, so the session can be as short as the data allow.</p>
<p>That is also the most realistic route to actually improving the daily lives of patients. <b>Smaller, better-powered trials with a clear biological rationale are what make industry partners willing to invest</b>, and regulatory and clinical uptake follows a successful trial. And where no company has an incentive, as with cheap off-patent drugs like <a href="/memantine/">memantine</a>, <b>the same smaller trials become affordable</b> for public funders.</p>
</div>

The full plan is in my research statement.

<script>
// Links to a part (or into one) open it first.
function openTarget(){ var t=location.hash&&document.getElementById(location.hash.slice(1)); if(!t) return; var d=t.closest('details'); if(d) d.open=true; if(t.tagName==='DETAILS') t.open=true; t.scrollIntoView(); }
window.addEventListener('hashchange',openTarget); openTarget();
document.addEventListener('click',function(e){ var a=e.target.closest('a[href^="#"]'); if(!a) return; var t=document.getElementById(a.getAttribute('href').slice(1)); if(!t) return; if(t.tagName==='DETAILS') t.open=true; var d=t.closest('details'); if(d) d.open=true; });
// Each embed reports its own height; size its iframe to fit so nothing is cut off.
window.addEventListener('message', function (e) {
  if (!e.data || !e.data.embed || !e.data.height) return;
  document.querySelectorAll('iframe.biome-embed').forEach(function (f) {
    if (f.contentWindow === e.source) f.style.height = Math.ceil(e.data.height) + 'px';
  });
});
</script>

<ol class="sources" style="font-size:.85em;margin-top:2rem">
<li id="m1">C. C. Margossian, L. K. Saul, <a href="https://arxiv.org/abs/2302.09163">The shrinkage-delinkage trade-off: an analysis of factorized Gaussian approximations for variational inference</a>, 2023.</li>
<li id="m2">C. C. Margossian, L. Pillaud-Vivien, L. K. Saul, <a href="https://arxiv.org/abs/2403.13748">Variational inference for uncertainty quantification: an analysis of trade-offs</a>, 2024.</li>
<li id="m3">D. Cai, C. Modi, L. Pillaud-Vivien, C. C. Margossian, R. M. Gower, D. M. Blei, L. K. Saul, <a href="https://arxiv.org/abs/2402.14758">Batch and match: black-box variational inference with a score-based divergence</a>, 2024.</li>
<li id="mbmp">C. Modi, D. Cai, L. K. Saul, <a href="https://arxiv.org/abs/2410.22292">Batch, match, and patch: low-rank approximations for score-based variational inference</a>, 2024.</li>
<li id="psr-mcdiarmid">T. A. McDiarmid, M. Belmadani, J. Liang, F. Meili, E. A. Mathews, G. P. Mullen, A. Hendi, W.-R. Wong, J. B. Rand, K. Mizumoto, K. Haas, P. Pavlidis, C. H. Rankin, <a href="https://doi.org/10.1073/pnas.1912049116">Systematic phenomics analysis of autism-associated genes reveals parallel networks underlying reversible impairments in habituation</a>, PNAS 117 (2020), 656-667. Data: <a href="https://doi.org/10.5683/SP2/FJWIL8">doi:10.5683/SP2/FJWIL8</a>.</li>
</ol>


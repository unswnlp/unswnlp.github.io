---
title: "Citation"
type: "docsite"
docSite: "triagesim"
---

<h1 id="citation">Citation<a class="headerlink" href="#citation" title="Permanent link">¶</a></h1>
<p>If you use TriageSim in your research, please cite the accompanying paper, published at Interspeech 2026.</p>
<h2 id="bibtex">BibTeX<a class="headerlink" href="#bibtex" title="Permanent link">¶</a></h2>
<div class="language-bibtex highlight"><pre><span></span><code>@inproceedings{srirag26_interspeech,
  title     = {{TriageSim: A Conversational Emergency Triage Simulation Framework from Structured Electronic Health Records}},
  author    = {Dipankar Srirag and Quoc Dung Nguyen and Aditya Joshi and Padmanesan Narasimhan and Salil Kanhere},
  year      = {2026},
  booktitle = {{Interspeech 2026}},
  pages     = {1997--2001},
  doi       = {10.21437/Interspeech.2026-819},
  issn      = {2958-1796},
}
</code></pre></div>
<h2 id="paper">Paper<a class="headerlink" href="#paper" title="Permanent link">¶</a></h2>
<p><strong>TriageSim: A Conversational Emergency Triage Simulation Framework from
Structured Electronic Health Records</strong></p>
<p>Dipankar Srirag, Quoc Dung Nguyen, Aditya Joshi, Padmanesan Narasimhan,
Salil Kanhere</p>
<p><a class="md-button" href="https://www.isca-archive.org/interspeech_2026/srirag26_interspeech.html"><span class="twemoji"><svg viewbox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M13 9h5.5L13 3.5zM6 2h8l6 6v12a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V4c0-1.11.89-2 2-2m9 16v-2H6v2zm3-4v-2H6v2z"></path></svg></span> Interspeech 2026</a>
<a class="md-button" href="https://arxiv.org/abs/2603.10035">arXiv:2603.10035</a></p>
<h2 id="dataset">Dataset<a class="headerlink" href="#dataset" title="Permanent link">¶</a></h2>
<p>If you use the <strong>MIMIC-IV-ED-Ext-TriageSim</strong> dialogues, please also cite the dataset,
available on <a href="https://physionet.org/content/mimic-iv-ed-ext-triagesim/1.0.0/">PhysioNet</a> under credentialed access:</p>
<p>Srirag, D., Nguyen, Q. D., Joshi, A., Kanhere, S., and Narasimhan, P. (2026).
<em>MIMIC-IV-ED-Ext-TriageSim: A Dataset of Simulated Nurse-Patient Emergency Triage Dialogues
Grounded in MIMIC-IV-ED Visits</em> (version 1.0.0). PhysioNet.
<a href="https://doi.org/10.13026/2ktg-rn93">https://doi.org/10.13026/2ktg-rn93</a></p>
<div class="language-bibtex highlight"><pre><span></span><code>@article{PhysioNet-mimic-iv-ed-ext-triagesim-1.0.0,
  author = {Srirag, Dipankar and Nguyen, Quoc Dung and Joshi, Aditya and Kanhere, Salil and Narasimhan, Padma},
  title = {{MIMIC-IV-ED-Ext-TriageSim: A Dataset of Simulated Nurse-Patient Emergency Triage Dialogues Grounded in MIMIC-IV-ED Visits}},
  journal = {{PhysioNet}},
  year = {2026},
  month = nov,
  note = {Version 1.0.0},
  doi = {10.13026/2ktg-rn93},
  url = {https://doi.org/10.13026/2ktg-rn93}
}
</code></pre></div>
<h2 id="software">Software<a class="headerlink" href="#software" title="Permanent link">¶</a></h2>
<p>The repository also ships a <code>CITATION.cff</code> file, so GitHub's <em>Cite this
repository</em> button produces a correctly formatted software citation.</p>
<h2 id="license">License<a class="headerlink" href="#license" title="Permanent link">¶</a></h2>
<p>TriageSim is released under the
<a href="https://www.apache.org/licenses/LICENSE-2.0">Apache License 2.0</a>.</p>
<p>Copyright © 2025 Dipankar Srirag.</p>
<div class="admonition note">
<p class="admonition-title">Note</p>
<p>The <code>audio</code> extra depends on XTTS-v2, which is distributed under its own
model licence with additional restrictions. TriageSim's Apache-2.0 licence
does not extend to it; see <a href="/triagesim/guide/audio/">Audio rendering</a>.</p>
</div>
<h2 id="intended-use">Intended use<a class="headerlink" href="#intended-use" title="Permanent link">¶</a></h2>
<div class="admonition warning">
<p class="admonition-title">Research software</p>
<p>TriageSim generates <strong>synthetic</strong> dialogue for research on speech and
language systems. It is not a clinical decision support tool, has not been
clinically validated, and must not be used to triage real patients or to
inform real clinical decisions.</p>
<p>Dialogues it produces are generated artefacts, not records of real
encounters. Label them as synthetic in any dataset you release.</p>
</div>

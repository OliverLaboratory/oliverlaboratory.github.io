---
layout: page
title: "Publications"
permalink: /publications
nav: true
order: 3
---

<head>
<style>
/* General table styling */
.publications-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 11pt;
}

/* Image styling */
.pub-img {
    width: 180px; /* Fixed width for consistency */
    height: 120px; /* Fixed height for consistency */
    object-fit: cover; /* Scales images proportionally */
    border: 1px solid #787878; /* Subtle border */
    border-radius: 5px; /* Rounded corners */
}

/* Table cell styling */
td {
    padding: 15px; /* Spacing for readability */
    vertical-align: top; /* Align text to top */
}

/* Bold titles */
b {
    font-size: 12pt;
}


/* Responsive design for mobile */
@media (max-width: 600px) {
    .publications-table tr {
        display: block; /* Stack rows vertically */
        margin-bottom: 20px; /* Space between entries */
    }
    .publications-table td {
        display: block; /* Stack cells vertically */
        width: 100%; /* Full width on mobile */
        padding: 10px; /* Adjust padding */
    }
    .pub-img {
        width: 150px; /* Slightly smaller on mobile */
        height: 100px;
        margin: 0 auto; /* Center image */
        display: block;
    }
}

/* Topic filter and pills */
.topic-filter {
    margin: 15px 0 20px 0;
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
}
.topic-filter button {
    padding: 4px 12px;
    border: 1px solid #aaa;
    background: #fff;
    border-radius: 14px;
    cursor: pointer;
    font-size: 10pt;
    font-family: inherit;
}
.topic-filter button:hover { background: #f0f0f0; }
.topic-filter button.active {
    background: #333;
    color: #fff;
    border-color: #333;
}
.topic-pills { margin-top: 6px; }
.topic-pill {
    display: inline-block;
    padding: 2px 8px;
    margin: 2px 4px 2px 0;
    font-size: 9pt;
    border-radius: 10px;
    background: #e8e8e8;
    color: #333;
}
.topic-pill[data-topic="rna-sf"] { background: #d4edda; color: #155724; }
.topic-pill[data-topic="protein-sf"] { background: #cce5ff; color: #004085; }
.topic-pill[data-topic="protein-dyn"] { background: #e2d4f2; color: #4a235a; }
.topic-pill[data-topic="graphs"] { background: #ffe0b2; color: #6a3500; }
.topic-pill[data-topic="benchmarks"] { background: #fff3cd; color: #856404; }
.topic-pill[data-topic="drug"] { background: #f8d7da; color: #721c24; }
.topic-pill[data-topic="motif"] { background: #d1ecf1; color: #0c5460; }

/* Cite button */
.cite-btn {
    display: inline-block;
    margin-left: 4px;
    padding: 1px 7px;
    border: 1px solid #bbb;
    border-radius: 10px;
    background: #f8f8f8;
    color: #333;
    font-size: 8.5pt;
    font-family: inherit;
    line-height: 1.4;
    cursor: pointer;
    vertical-align: baseline;
    transition: background 0.15s, border-color 0.15s, color 0.15s;
}
.cite-btn:hover {
    background: #ececec;
    border-color: #888;
}
.cite-btn.copied {
    background: #d4edda;
    border-color: #8fd19e;
    color: #155724;
}
</style>
</head>

This is a list of papers published since starting the lab in January 2025. For a full list of my publications go <a href="https://carlosoliver.co/publications">here</a>.

<h5>* = equal contribution</h5>
<h5>' = co-corresponding</h5>

<div class="topic-filter">
    <button class="active" data-topic="all">All</button>
    <button data-topic="rna-sf">RNA Structure-Function</button>
    <button data-topic="protein-sf">Protein Structure-Function</button>
    <button data-topic="protein-dyn">Protein Dynamics</button>
    <button data-topic="graphs">Graphs</button>
    <button data-topic="benchmarks">Benchmarks</button>
    <button data-topic="drug">Drug Discovery</button>
    <button data-topic="motif">Motif Mining</button>
</div>

<h3>Journal</h3>
<table class="publications-table">
  <tr data-topics="protein-sf graphs">
    <td><img src="/assets/pst.png" class="pub-img" alt="Endowing protein language models"></td>
    <td><b>Endowing protein language models with structural knowledge</b><br>
    Philip Hartout*, Dexiong Chen*, Paolo Pellizzoni, Carlos Oliver, Karsten Borgwardt<br>
    <i>Bioinformatics, 41(11):btaf582, 2025</i> (<a href="https://arxiv.org/abs/2401.14819">preprint</a>) (<a href="https://academic.oup.com/bioinformatics/article/41/11/btaf582/8305579">article</a>) <button class="cite-btn" data-bib="hartout2025endowing" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="protein-sf">Protein Structure-Function</span>
      <span class="topic-pill" data-topic="graphs">Graphs</span>
    </div></td>
  </tr>
  <tr data-topics="rna-sf drug graphs">
    <td><img src="/assets/rnamigos2.png" class="pub-img" alt="RNAmigos2"></td>
    <td><b>RNAmigos2: accelerated structure-based RNA virtual screening with deep graph learning</b><br>
    Juan G. Carvajal Patiño*, Vincent Mallet*, David Becerra, L. Fernando Niño V, Carlos Oliver', Jerome Waldispuhl'<br>
    <i>Nature Communications 2025</i> (<a href="https://www.biorxiv.org/content/10.1101/2023.11.23.568394v3">preprint</a>) (<a href="https://www.nature.com/articles/s41467-025-57852-0">article</a>) <button class="cite-btn" data-bib="carvajal2025rnamigos2" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="drug">Drug Discovery</span>
      <span class="topic-pill" data-topic="graphs">Graphs</span>
    </div></td>
  </tr>
</table>

<h3>Perspectives</h3>
<table class="publications-table">
  <tr data-topics="rna-sf drug">
    <td><img src="/assets/cosb_rna_2027.png" class="pub-img" alt="From structure to ligand interaction"></td>
    <td><b>From structure to ligand interaction: Established routes and neglected paths in deep learning for RNA</b><br>
    Vincent Mallet, Zhichao Miao, Carlos Oliver, Yann Ponty, Jérôme Waldispühl<br>
    <i>Current Opinion in Structural Biology, 103:103466, 2027</i> (<a href="https://doi.org/10.1016/j.sbi.2026.103466">article</a>) <button class="cite-btn" data-bib="mallet2027structure" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="drug">Drug Discovery</span>
    </div></td>
  </tr>
  <tr data-topics="rna-sf drug">
    <td><img src="/assets/rna_rev.png" class="pub-img" alt="rev"></td>
    <td><b>What's so hard about RNA-targeting drug discovery?</b><br>
    Carlos Oliver, Jerome Waldispuhl<br>
    <i>Nature Computational Science, 2025</i> (<a href="https://www.nature.com/articles/s43588-025-00853-2">article</a>) <button class="cite-btn" data-bib="oliver2025rna" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="drug">Drug Discovery</span>
    </div></td>
  </tr>
</table>

<h3>Reviews</h3>
<table class="publications-table">
  <tr data-topics="rna-sf drug">
    <td><img src="/assets/rna_drug_design_fig1a.png" class="pub-img" alt="RNA drug design"></td>
    <td><b>Machine learning for RNA-targeting drug design</b><br>
    Wissam Karroucha, Carlos Oliver, Veronique Stoven, Vincent Mallet<br>
    <i>Journal of Chemical Information and Modeling, 2026</i> (<a href="https://arxiv.org/abs/2512.15645">preprint</a>) <button class="cite-btn" data-bib="karroucha2026machine" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="drug">Drug Discovery</span>
    </div></td>
  </tr>
</table>

<h3>Conference</h3>
<table class="publications-table">
  <tr data-topics="rna-sf">
    <td><img src="/assets/knitnet.png" class="pub-img" alt="KnitNet"></td>
    <td><b>KnitNet: Learning to Search at Inference Time for Exact RNA Inverse Design</b><br>
    Antonia Panescu, Xin Wang, Haoran Xu, Qingyu Chen, Carlos Oliver, Rex Ying<br>
    <i>ICLR 2027 (Accepted)</i> (<a href="https://arxiv.org/abs/2611.33812">preprint</a>) <button class="cite-btn" data-bib="panescu2027knitnet" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
    </div></td>
  </tr>
  <tr data-topics="protein-dyn">
    <td><img src="/assets/ensembits.png" class="pub-img" alt="ENSEMBITS"></td>
    <td><b>ENSEMBITS: an alphabet of protein conformational ensembles</b><br>
    Kaiwen Shi, Carlos Oliver<br>
    <i>NeurIPS 2026 (Accepted)</i> (<a href="https://arxiv.org/abs/2605.13789">preprint</a>) <button class="cite-btn" data-bib="shi2026ensembits" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="protein-dyn">Protein Dynamics</span>
    </div></td>
  </tr>
  <tr data-topics="protein-sf motif">
    <td><img src="/assets/blobs.png" class="pub-img" alt="BioBlobs"></td>
    <td><b>BioBlobs: Unsupervised Discovery of Functional Substructures for Protein Function Prediction</b><br>
    Xin (Allen) Wang, Kaiwen Shi, Carlos Oliver<br>
    <i>NeurIPS 2026 (Accepted)</i> (<a href="https://arxiv.org/abs/2510.01632">preprint</a>) <button class="cite-btn" data-bib="wang2026bioblobs" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="protein-sf">Protein Structure-Function</span>
      <span class="topic-pill" data-topic="motif">Motif Mining</span>
    </div></td>
  </tr>
  <tr data-topics="protein-dyn benchmarks">
    <td><img src="/assets/unicorne.png" class="pub-img" alt="UNICORNE"></td>
    <td><b>The UNICORNE Protein Conformation Database Enables Large-Scale Benchmarking of Dynamic Structure Prediction</b><br>
    William F. Vanderbilt-Fried, Luka Butskhrikidze, Benjamin P. Brown, Hassane S. Mchaourab, Carlos Oliver<br>
    <i>NeurIPS 2026 Datasets and Evaluations Track (Accepted)</i> (<a href="https://openreview.net/pdf?id=xwvwwQZbXy">paper</a>) <button class="cite-btn" data-bib="vanderbiltfried2026unicorne" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="protein-dyn">Protein Dynamics</span>
      <span class="topic-pill" data-topic="benchmarks">Benchmarks</span>
    </div></td>
  </tr>
</table>

<h3>Workshop</h3>
<table class="publications-table">
  <tr data-topics="protein-sf motif">
    <td><img src="/assets/blobs.png" class="pub-img" alt="BioBlobs"></td>
    <td><b>BioBlobs: Unsupervised Discovery of Functional Substructures for Protein Function Prediction</b><br>
    Xin (Allen) Wang, Kaiwen Shi, Carlos Oliver<br>
    <i>Workshop on Machine Learning for Structural Biology, 2025 (Accepted)</i> (<a href="https://arxiv.org/abs/2510.01632">preprint</a>) <button class="cite-btn" data-bib="wang2025bioblobs" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="protein-sf">Protein Structure-Function</span>
      <span class="topic-pill" data-topic="motif">Motif Mining</span>
    </div></td>
  </tr>
  <tr data-topics="rna-sf benchmarks">
    <td><img src="/assets/rnaglibtask.png" class="pub-img" alt="RNA 3D Structure-Function benchmark"></td>
    <td><b>A Comprehensive Benchmark for RNA 3D Structure-Function Modeling</b><br>
    Luis Wyss*, Vincent Mallet*, Wissam Karroucha, Karsten Borgwardt', Carlos Oliver'<br>
    <i>ICLR 2025 Workshop on AI for Nucleic Acids</i> (<a href="https://arxiv.org/abs/2503.21681">preprint</a>) <button class="cite-btn" data-bib="wyss2025comprehensive" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="benchmarks">Benchmarks</span>
    </div></td>
  </tr>
</table>

<h3>Preprints</h3>
<table class="publications-table">
  <tr data-topics="rna-sf drug graphs">
    <td><img src="/assets/ribolens.png" class="pub-img" alt="Ribo-LENS"></td>
    <td><b>Adaptive 2.5D base-pairing subgraph search detects RNA small-molecule binding sites</b><br>
    David Nitchi, Jerome Waldispuhl, Carlos Oliver<br>
    <i>bioRxiv, 2026</i> (<a href="https://www.biorxiv.org/content/10.64898/2026.07.07.737024v1">preprint</a>) <button class="cite-btn" data-bib="nitchi2026adaptive" type="button">cite</button>
    <div class="topic-pills">
      <span class="topic-pill" data-topic="rna-sf">RNA Structure-Function</span>
      <span class="topic-pill" data-topic="drug">Drug Discovery</span>
      <span class="topic-pill" data-topic="graphs">Graphs</span>
    </div></td>
  </tr>
</table>

{% raw %}
<script>
(function() {
  function applyFilter(topic) {
    document.querySelectorAll('.topic-filter button').forEach(b => {
      b.classList.toggle('active', b.dataset.topic === topic);
    });
    document.querySelectorAll('.publications-table tr').forEach(tr => {
      if (topic === 'all') {
        tr.style.display = '';
      } else {
        var topics = (tr.dataset.topics || '').split(/\s+/);
        tr.style.display = topics.indexOf(topic) >= 0 ? '' : 'none';
      }
    });
    document.querySelectorAll('h3').forEach(h => {
      var next = h.nextElementSibling;
      if (!next || !next.classList.contains('publications-table')) return;
      var visible = Array.from(next.querySelectorAll('tr')).some(tr => tr.style.display !== 'none');
      h.style.display = visible ? '' : 'none';
      next.style.display = visible ? '' : 'none';
    });
  }
  document.querySelectorAll('.topic-filter button').forEach(btn => {
    btn.addEventListener('click', function() { applyFilter(btn.dataset.topic); });
  });

  var BIBTEX = {
    hartout2025endowing: [
      '@article{hartout2025endowing,',
      '  title={Endowing protein language models with structural knowledge},',
      '  author={Hartout, Philip and Chen, Dexiong and Pellizzoni, Paolo and Oliver, Carlos and Borgwardt, Karsten},',
      '  journal={Bioinformatics},',
      '  volume={41},',
      '  number={11},',
      '  pages={btaf582},',
      '  year={2025},',
      '  url={https://academic.oup.com/bioinformatics/article/41/11/btaf582/8305579}',
      '}'
    ].join('\n'),
    carvajal2025rnamigos2: [
      '@article{carvajal2025rnamigos2,',
      '  title={{RNAmigos2}: accelerated structure-based {RNA} virtual screening with deep graph learning},',
      '  author={Carvajal Pati{\\~n}o, Juan G. and Mallet, Vincent and Becerra, David and Ni{\\~n}o V, L. Fernando and Oliver, Carlos and Waldispuhl, Jerome},',
      '  journal={Nature Communications},',
      '  year={2025},',
      '  doi={10.1038/s41467-025-57852-0},',
      '  url={https://www.nature.com/articles/s41467-025-57852-0}',
      '}'
    ].join('\n'),
    oliver2025rna: [
      '@article{oliver2025rna,',
      '  title={What\'s so hard about {RNA}-targeting drug discovery?},',
      '  author={Oliver, Carlos and Waldispuhl, Jerome},',
      '  journal={Nature Computational Science},',
      '  year={2025},',
      '  doi={10.1038/s43588-025-00853-2},',
      '  url={https://www.nature.com/articles/s43588-025-00853-2}',
      '}'
    ].join('\n'),
    mallet2027structure: [
      '@article{mallet2027structure,',
      '  title={From structure to ligand interaction: Established routes and neglected paths in deep learning for {RNA}},',
      '  author={Mallet, Vincent and Miao, Zhichao and Oliver, Carlos and Ponty, Yann and Waldisp{\\"u}hl, J{\\\'e}r{\\^o}me},',
      '  journal={Current Opinion in Structural Biology},',
      '  volume={103},',
      '  pages={103466},',
      '  year={2027},',
      '  publisher={Elsevier},',
      '  doi={10.1016/j.sbi.2026.103466},',
      '  url={https://doi.org/10.1016/j.sbi.2026.103466}',
      '}'
    ].join('\n'),
    karroucha2026machine: [
      '@article{karroucha2026machine,',
      '  title={Machine learning for {RNA}-targeting drug design},',
      '  author={Karroucha, Wissam and Oliver, Carlos and Stoven, Veronique and Mallet, Vincent},',
      '  journal={Journal of Chemical Information and Modeling},',
      '  year={2026},',
      '  url={https://arxiv.org/abs/2512.15645}',
      '}'
    ].join('\n'),
    shi2026ensembits: [
      '@inproceedings{shi2026ensembits,',
      '  title={{ENSEMBITS}: an alphabet of protein conformational ensembles},',
      '  author={Shi, Kaiwen and Oliver, Carlos},',
      '  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},',
      '  year={2026},',
      '  url={https://arxiv.org/abs/2605.13789}',
      '}'
    ].join('\n'),
    wang2026bioblobs: [
      '@inproceedings{wang2026bioblobs,',
      '  title={{BioBlobs}: Unsupervised Discovery of Functional Substructures for Protein Function Prediction},',
      '  author={Wang, Xin and Shi, Kaiwen and Oliver, Carlos},',
      '  booktitle={Advances in Neural Information Processing Systems (NeurIPS)},',
      '  year={2026},',
      '  url={https://arxiv.org/abs/2510.01632}',
      '}'
    ].join('\n'),
    vanderbiltfried2026unicorne: [
      '@inproceedings{vanderbiltfried2026unicorne,',
      '  title={The {UNICORNE} Protein Conformation Database Enables Large-Scale Benchmarking of Dynamic Structure Prediction},',
      '  author={Vanderbilt-Fried, William F. and Butskhrikidze, Luka and Brown, Benjamin P. and Mchaourab, Hassane S. and Oliver, Carlos},',
      '  booktitle={Advances in Neural Information Processing Systems (NeurIPS) Track on Evaluations and Datasets},',
      '  year={2026},',
      '  url={https://openreview.net/pdf?id=xwvwwQZbXy}',
      '}'
    ].join('\n'),
    wang2025bioblobs: [
      '@inproceedings{wang2025bioblobs,',
      '  title={{BioBlobs}: Unsupervised Discovery of Functional Substructures for Protein Function Prediction},',
      '  author={Wang, Xin and Shi, Kaiwen and Oliver, Carlos},',
      '  booktitle={Workshop on Machine Learning for Structural Biology (MLSB)},',
      '  year={2025},',
      '  url={https://arxiv.org/abs/2510.01632}',
      '}'
    ].join('\n'),
    wyss2025comprehensive: [
      '@inproceedings{wyss2025comprehensive,',
      '  title={A Comprehensive Benchmark for {RNA} {3D} Structure-Function Modeling},',
      '  author={Wyss, Luis and Mallet, Vincent and Karroucha, Wissam and Borgwardt, Karsten and Oliver, Carlos},',
      '  booktitle={ICLR 2025 Workshop on AI for Nucleic Acids},',
      '  year={2025},',
      '  url={https://arxiv.org/abs/2503.21681}',
      '}'
    ].join('\n'),
    panescu2027knitnet: [
      '@inproceedings{panescu2027knitnet,',
      '  title={{KnitNet}: Learning to Search at Inference Time for Exact {RNA} Inverse Design},',
      '  author={Panescu, Antonia and Wang, Xin and Xu, Haoran and Chen, Qingyu and Oliver, Carlos and Ying, Rex},',
      '  booktitle={International Conference on Learning Representations (ICLR)},',
      '  year={2027},',
      '  url={https://arxiv.org/abs/2611.33812}',
      '}'
    ].join('\n'),
    nitchi2026adaptive: [
      '@article{nitchi2026adaptive,',
      '  title={Adaptive 2.5D base-pairing subgraph search detects {RNA} small-molecule binding sites},',
      '  author={Nitchi, David and Waldispuhl, Jerome and Oliver, Carlos},',
      '  journal={bioRxiv},',
      '  year={2026},',
      '  doi={10.64898/2026.07.07.737024},',
      '  url={https://www.biorxiv.org/content/10.64898/2026.07.07.737024v1}',
      '}'
    ].join('\n')
  };

  function copyText(text) {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      return navigator.clipboard.writeText(text);
    }
    return new Promise(function(resolve, reject) {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand('copy');
        resolve();
      } catch (e) {
        reject(e);
      } finally {
        document.body.removeChild(ta);
      }
    });
  }

  document.querySelectorAll('.cite-btn').forEach(function(btn) {
    btn.addEventListener('click', function() {
      var bib = BIBTEX[btn.dataset.bib];
      if (!bib) return;
      copyText(bib).then(function() {
        btn.textContent = 'copied!';
        btn.classList.add('copied');
        clearTimeout(btn._citeTimer);
        btn._citeTimer = setTimeout(function() {
          btn.textContent = 'cite';
          btn.classList.remove('copied');
        }, 1800);
      });
    });
  });
})();
</script>
{% endraw %}

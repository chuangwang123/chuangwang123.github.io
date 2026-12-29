---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<style>
  .publication-toggle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.35rem;
    margin: 0.4rem 0 1.1rem;
    padding: 0.45rem 0.9rem;
    border: 1px solid #d0d7de;
    border-radius: 6px;
    background: #fff;
    color: #24292f;
    font-size: 0.88rem;
    line-height: 1.2;
    cursor: pointer;
  }

  .publication-toggle:hover,
  .publication-toggle:focus {
    background: #f6f8fa;
    border-color: #afb8c1;
  }
</style>

<span class='anchor' id='about-me'></span>

I am a Ph.D. student at Shanghai Jiao Tong University, jointly trained with the Shanghai Artificial Intelligence Laboratory. My advisors are Jiang Wu, Weijia Li, and Conghui He. I received my master's degree from Beihang University, where I was advised by Associate Professor Qian Yu.

My research interests include 3D generation, controllable video generation, and interactive world models. I am also interested in how coding agents can help create and edit 3D scenes.

<h1 id="-news">News</h1>

- *Dec 2026* · EditFlow3D was accepted for an oral presentation at AAAI 2027.
- *Nov 2026* · We released the [StrideWorld preprint](https://arxiv.org/abs/2611.24408), [code](https://github.com/chuangwang123/strideworld), [data](https://huggingface.co/datasets/strideworld-release/strideworld), and [leaderboard](https://huggingface.co/spaces/strideworld-release/strideworld-leaderboard).
- *Jun 2026* · RxnID was accepted at ECCV 2026.
- *Feb 2026* · RxnCaption was accepted at CVPR 2026.
- *Sep 2025* · ViewCraft3D was accepted at NeurIPS 2025.
- *Dec 2024* · TrackGo was accepted at AAAI 2025.

<h1 id="-publications">Selected Publications</h1>

<small><sup>&#42;</sup> Equal contribution &nbsp; <sup>†</sup> Corresponding author &nbsp; <sup>‡</sup> Project lead</small>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/strideworld.png' alt="StrideWorld benchmark overview" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**StrideWorld: Benchmarking Scene Rigidity and Action Consistency in Interactive Video World Models**

**Chuang Wang<sup>&#42;</sup>**, Rui Nie<sup>&#42;</sup>, Jie Song<sup>&#42;</sup>, Junyuan Gao<sup>&#42;</sup>, Jiahe Song, Haitao Zhou, Boyu Zhu, Xing Li, Jiang Wu, Conghui He, Qian Yu, Weijia Li<sup>†</sup>

StrideWorld tests whether a scene keeps its 3D structure as the camera moves and whether repeated commands produce consistent movements.

[**[Paper]**](https://arxiv.org/abs/2611.24408) [**[Code]**](https://github.com/chuangwang123/strideworld) [**[Data]**](https://huggingface.co/datasets/strideworld-release/strideworld) [**[Leaderboard]**](https://huggingface.co/spaces/strideworld-release/strideworld-leaderboard)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2027 Oral</div><img src='https://arxiv.org/html/2608.03179v1/x1.png' alt="EditFlow3D" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**EditFlow3D: Automated Local Editing of 3D Assets with Trajectory Preservation**

Rui Nie, **Chuang Wang<sup>‡</sup>**, Haitao Zhou, Jiahe Song, Buyu Li, Sheng Wang, Qian Yu<sup>†</sup>

EditFlow3D uses text instructions to edit part of a 3D object while aiming to preserve the rest of its shape and appearance.

[**[Paper]**](https://arxiv.org/pdf/2608.03179)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/viewcraft3D.png' alt="ViewCraft3D" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**ViewCraft3D: High-Fidelity and View-Consistent 3D Vector Graphics Synthesis**

**Chuang Wang<sup>&#42;</sup>**, Haitao Zhou<sup>&#42;</sup>, Ling Luo<sup>†</sup>, Qian Yu<sup>†</sup>

ViewCraft3D uses 3D geometry to generate a vector sketch from a single image, keeping the curves consistent across viewpoints.

[**[Paper]**](https://arxiv.org/pdf/2505.19492)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AAAI 2025</div><img src='images/trackgo.png' alt="TrackGo" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**TrackGo: A Flexible and Efficient Method for Controllable Video Generation**

Haitao Zhou<sup>&#42;</sup>, **Chuang Wang<sup>&#42;</sup>**, Rui Nie, Jinlin Liu, Dongdong Yu, Qian Yu<sup>†</sup>, Changhu Wang<sup>†</sup>

TrackGo uses masks and arrows to control which parts of an image move and in which direction.

[**[Paper]**](https://arxiv.org/pdf/2408.11475)
</div>
</div>

<button id="publication-toggle" class="publication-toggle" type="button" aria-expanded="false" aria-controls="additional-publications">
  Show more publications
</button>
&nbsp; [Full list on Google Scholar]({{ site.author.googlescholar }})

<div id="additional-publications" hidden markdown="1">

## Other Publications

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026</div><img src='images/rxncaption.png' alt="RxnCaption" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**RxnCaption: Reformulating Reaction Diagram Parsing as Visual Prompt Guided Captioning**

Jiahe Song<sup>&#42;</sup>, **Chuang Wang<sup>&#42;</sup>**, Bowen Jiang<sup>&#42;</sup>, Yinfan Wang<sup>&#42;</sup>, Hao Zheng<sup>&#42;</sup>, Xingjian Wei, Chengjin Liu, Rui Nie, Junyuan Gao, Jiaxing Sun, Yubin Wang, Lijun Wu, Zhenhua Huang<sup>†</sup>, Jiang Wu<sup>†‡</sup>, Qian Yu<sup>†</sup>, Conghui He<sup>†</sup>

[**[Paper]**](https://arxiv.org/pdf/2511.02384) [**[Code]**](https://github.com/opendatalab/RxnCaption)
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECCV 2026</div><img src='images/idtvp.png' alt="Molecular Identifier Visual Prompt" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Molecular Identifier Visual Prompting and Verifiable Reinforcement Learning for Chemical Reaction Diagram Parsing**

Jiahe Song<sup>&#42;</sup>, **Chuang Wang<sup>&#42;</sup>**, Yinfan Wang<sup>&#42;</sup>, Hao Zheng<sup>&#42;</sup>, Rui Nie<sup>&#42;</sup>, Bowen Jiang<sup>&#42;</sup>, Xingjian Wei, Junyuan Gao, Yubin Wang, Bin Wang, Lijun Wu, Jiang Wu<sup>†‡</sup>, Qian Yu<sup>†</sup>, Conghui He<sup>†</sup>

[**[Paper]**](https://arxiv.org/abs/2603.15011) [**[Code]**](https://github.com/opendatalab/RxnID)
</div>
</div>

</div>

<script>
  document.addEventListener("DOMContentLoaded", function () {
    var toggle = document.getElementById("publication-toggle");
    var additionalPublications = document.getElementById("additional-publications");

    if (!toggle || !additionalPublications) {
      return;
    }

    toggle.addEventListener("click", function () {
      var isExpanded = toggle.getAttribute("aria-expanded") === "true";

      additionalPublications.hidden = isExpanded;
      toggle.setAttribute("aria-expanded", String(!isExpanded));
      toggle.textContent = isExpanded ? "Show more publications" : "Show fewer publications";
    });
  });
</script>

<h1 id="-honors-and-awards">Honors and Awards</h1>

- *Jun 2026* · Outstanding Graduate, Beihang University (master's).
- *Jun 2023* · Outstanding Graduate, Beihang University (bachelor's).

<h1 id="-education">Education</h1>

- *Sep 2026 – present* · Ph.D. student, Shanghai Jiao Tong University and Shanghai Artificial Intelligence Laboratory
- *Sep 2023 – Jun 2026* · M.S., School of Software, Beihang University
- *Sep 2018 – Jun 2023* · B.S., School of Software, Beihang University

<h1 id="-internships">Internships</h1>

- AIsphere (爱诗科技)
- Shanghai Artificial Intelligence Laboratory

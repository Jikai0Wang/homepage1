---
layout: home
permalink: /
title: ""
description: "Jikai Wang is an LLM systems researcher working on efficient inference, speculative decoding, and efficient reasoning."
redirect_from:
  - /about/
  - /about.html
---

<section class="home-hero" id="about" aria-labelledby="hero-title">
  <div class="home-hero__copy">
    <p class="eyebrow">LLM Systems · Efficient Inference</p>
    <h1 id="hero-title">Jikai Wang <span>王纪凯</span></h1>
    <p class="home-hero__lead">I work on efficient inference and reasoning for large language models.</p>
    <p class="home-hero__bio">I am an LLM systems researcher at <a href="https://www.meituan.com/">Meituan</a>. I received my master's degree from the Artificial Intelligence Research Institute at Soochow University, advised by <a href="https://lijuntaopku.github.io/">Prof. Juntao Li</a> and <a href="https://zhangmin-nlp-ai.github.io/">Prof. Min Zhang</a>.</p>

    <div class="home-hero__actions" role="group" aria-label="Profile links">
      <a class="home-button home-button--primary" href="#publications">Explore my work <span aria-hidden="true">↓</span></a>
      <a class="home-button" href="https://scholar.google.com/citations?user=p2tI3_8AAAAJ">Google Scholar <span aria-hidden="true">↗</span></a>
      <a class="home-button home-button--icon" href="https://github.com/Jikai0Wang" aria-label="GitHub profile"><i class="fab fa-github" aria-hidden="true"></i></a>
    </div>
  </div>

  <div class="home-hero__portrait">
    <div class="portrait-frame">
      <img src="{{ '/images/4ef03e3f-b032-44f3-9aff-8fe825c937d4.png' | relative_url }}" alt="Portrait of Jikai Wang" width="602" height="612" fetchpriority="high">
    </div>
    <div class="portrait-note">
      <span class="portrait-note__dot" aria-hidden="true"></span>
      <span><strong>Currently</strong> · LLM systems at Meituan</span>
    </div>
  </div>
</section>

<section class="home-section" id="research" aria-labelledby="research-title">
  <div class="section-heading">
    <p class="eyebrow">Research</p>
    <h2 id="research-title">Research interests</h2>
    <p>My work sits at the intersection of language modeling and systems, with an emphasis on reducing generation cost and latency.</p>
  </div>

  <div class="research-grid">
    <article class="research-card research-card--accent">
      <span class="research-card__number">01</span>
      <h3>Speculative Decoding</h3>
      <p>Adaptive draft structures, alignment-aware sampling, and sparse verification for faster autoregressive generation.</p>
    </article>
    <article class="research-card">
      <span class="research-card__number">02</span>
      <h3>Efficient Reasoning</h3>
      <p>Accelerating chain-of-thought inference while preserving the quality of model reasoning.</p>
    </article>
    <article class="research-card">
      <span class="research-card__number">03</span>
      <h3>Model Efficiency</h3>
      <p>Practical methods for efficient pre-training, early exiting, and model compression.</p>
    </article>
  </div>
</section>

<section class="home-section" id="publications" aria-labelledby="publications-title">
  <div class="section-heading section-heading--row">
    <div>
      <p class="eyebrow">Selected publications</p>
      <h2 id="publications-title">Recent work</h2>
    </div>
    <a class="text-link" href="https://scholar.google.com/citations?user=p2tI3_8AAAAJ">View Google Scholar <span aria-hidden="true">↗</span></a>
  </div>

  <div class="publication-list">
    <article class="publication-item publication-item--featured">
      <div class="publication-item__meta"><span class="venue">ACL 2026</span><span>Efficient reasoning</span></div>
      <div class="publication-item__body">
        <h3>Efficient Reasoning for LLMs Through Speculative Chain-of-Thought</h3>
        <p><strong>Jikai Wang</strong>, Juntao Li, Jianye Hou, Bowen Yan, Lijun Wu, Min Zhang</p>
      </div>
      <div class="publication-item__links">
        <a href="https://arxiv.org/abs/2504.19095">Paper <span aria-hidden="true">↗</span></a>
        <a href="https://github.com/Jikai0Wang/Speculative_CoT">Code <span aria-hidden="true">↗</span></a>
      </div>
    </article>

    <article class="publication-item publication-item--featured">
      <div class="publication-item__meta"><span class="venue">EMNLP 2025</span><span>Speculative decoding</span></div>
      <div class="publication-item__body">
        <h3>Alignment-Augmented Speculative Decoding with Alignment Sampling and Conditional Verification</h3>
        <p><strong>Jikai Wang</strong>, Zhenxu Tian, Juntao Li, Qingrong Xia, Xinyu Duan, Zhefeng Wang, Baoxing Huai, Min Zhang</p>
      </div>
      <div class="publication-item__links">
        <a href="https://arxiv.org/abs/2505.13204">Paper <span aria-hidden="true">↗</span></a>
      </div>
    </article>

    <article class="publication-item publication-item--featured">
      <div class="publication-item__meta"><span class="venue">TACL · ACL 2025</span><span>Speculative decoding</span></div>
      <div class="publication-item__body">
        <h3>OPT-Tree: Speculative Decoding with Adaptive Draft Tree Structure</h3>
        <p><strong>Jikai Wang</strong>, Yi Su, Juntao Li, Qingrong Xia, Zi Ye, Xinyu Duan, Zhefeng Wang, Min Zhang</p>
      </div>
      <div class="publication-item__links">
        <a href="https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00735/128189/OPT-Tree-Speculative-Decoding-with-Adaptive-Draft">Paper <span aria-hidden="true">↗</span></a>
        <a href="https://github.com/Jikai0Wang/OPT-Tree">Code <span aria-hidden="true">↗</span></a>
      </div>
    </article>

    <article class="publication-item">
      <div class="publication-item__meta"><span class="venue">ACML 2024 · Long Oral</span><span>Efficient pre-training</span></div>
      <div class="publication-item__body">
        <h3>When and How to Grow? On Efficient Pre-training via Model Growth</h3>
        <p><strong>Jikai Wang</strong>, Juntao Li, Zechang Li, Qingrong Xia, Xinyu Duan, Zhefeng Wang, Baoxing Huai, Min Zhang</p>
      </div>
      <div class="publication-item__links">
        <a href="https://proceedings.mlr.press/v260/wang25a.html">Paper <span aria-hidden="true">↗</span></a>
      </div>
    </article>

    <article class="publication-item">
      <div class="publication-item__meta"><span class="venue">ACL 2023</span><span>Early exiting</span></div>
      <div class="publication-item__body">
        <h3>Early Exit with Disentangled Representation and Equiangular Tight Frame</h3>
        <p>Yixin Ji*, <strong>Jikai Wang*</strong>, Juntao Li, Qiang Chen, Wenliang Chen, Min Zhang</p>
      </div>
      <div class="publication-item__links">
        <a href="https://aclanthology.org/2023.findings-acl.889/">Paper <span aria-hidden="true">↗</span></a>
        <a href="https://github.com/Jikai0Wang/DREE">Code <span aria-hidden="true">↗</span></a>
      </div>
    </article>

    <details class="publication-more">
      <summary>Show more publications <span aria-hidden="true">+</span></summary>
      <div class="publication-more__content">
        <article class="publication-item">
          <div class="publication-item__meta"><span class="venue">EMNLP 2023</span><span>Multilingual models</span></div>
          <div class="publication-item__body">
            <h3>Isotropic Representation Can Improve Zero-Shot Cross-Lingual Transfer on Multilingual Language Models</h3>
            <p>Yixin Ji, <strong>Jikai Wang</strong>, Juntao Li, Hai Ye, Min Zhang</p>
          </div>
          <div class="publication-item__links"><a href="https://aclanthology.org/2023.findings-emnlp.545/">Paper <span aria-hidden="true">↗</span></a></div>
        </article>
        <article class="publication-item">
          <div class="publication-item__meta"><span class="venue">arXiv 2025</span><span>Speculative decoding</span></div>
          <div class="publication-item__body">
            <h3>Accelerate Speculative Decoding with Sparse Computation in Verification</h3>
            <p><strong>Jikai Wang</strong>, Jianchao Tan, Yuxuan Hu, Jiayu Qin, Yerui Sun, Yuchen Xie, Xunliang Cai, Juntao Li, Min Zhang</p>
          </div>
          <div class="publication-item__links"><a href="https://arxiv.org/abs/2512.21911">Paper <span aria-hidden="true">↗</span></a></div>
        </article>
        <article class="publication-item">
          <div class="publication-item__meta"><span class="venue">arXiv 2024</span><span>Model compression</span></div>
          <div class="publication-item__body">
            <h3>OpenBA-V2: Reaching 77.3% High Compression Ratio with Fast Multi-stage Pruning</h3>
            <p>Dan Qiao, Yi Su, Pinzheng Wang, et al., <strong>Jikai Wang</strong>, et al.</p>
          </div>
          <div class="publication-item__links">
            <a href="https://arxiv.org/abs/2405.05957">Paper <span aria-hidden="true">↗</span></a>
            <a href="https://github.com/OpenNLG/OpenBA-v2">Code <span aria-hidden="true">↗</span></a>
          </div>
        </article>
      </div>
    </details>
  </div>
</section>

<section class="home-section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading">
    <p class="eyebrow">Background</p>
    <h2 id="experience-title">Experience &amp; education</h2>
  </div>

  <div class="background-grid">
    <div class="timeline-group">
      <h3>Experience</h3>
      <ol class="timeline">
        <li class="timeline__item">
          <span class="timeline__date">2026.06 — Present</span>
          <div><h4>Meituan</h4><p>Core Local Commerce Computing Platform · Shanghai</p></div>
        </li>
        <li class="timeline__item">
          <span class="timeline__date">2025.07 — 2026.06</span>
          <div><h4>Research Intern · Meituan</h4><p>Core Local Business Computing Platform · Shanghai</p></div>
        </li>
        <li class="timeline__item">
          <span class="timeline__date">2024.08 — 2025.01</span>
          <div><h4>Research Intern · Huawei Cloud</h4><p>System AI Innovation Lab · Hangzhou</p></div>
        </li>
      </ol>
    </div>

    <div class="timeline-group">
      <h3>Education</h3>
      <ol class="timeline">
        <li class="timeline__item">
          <span class="timeline__date">2023.09 — 2026.06</span>
          <div><h4>M.S. in Artificial Intelligence</h4><p>Artificial Intelligence Research Institute, Soochow University</p></div>
        </li>
        <li class="timeline__item">
          <span class="timeline__date">2019.09 — 2023.06</span>
          <div><h4>B.S. in Computer Science</h4><p>School of Computer Science and Technology, Soochow University</p></div>
        </li>
      </ol>
    </div>
  </div>
</section>

<section class="contact-card" id="contact" aria-labelledby="contact-title">
  <div>
    <p class="eyebrow">Let’s connect</p>
    <h2 id="contact-title">Research &amp; collaboration</h2>
    <p>I am always happy to discuss research, systems, and potential collaborations.</p>
  </div>
  <a class="home-button home-button--light" href="mailto:risus254@gmail.com">risus254@gmail.com <span aria-hidden="true">↗</span></a>
</section>

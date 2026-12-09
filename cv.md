---
layout: default
title: "CV"
description: "Curriculum Vitae of Yuanrui Chen — education, visiting research experience, and academic links."
permalink: /cv/
---

# Curriculum Vitae

<div class="cv-bar">
{%- if site.author.cv_en_pdf or site.author.cv_zh_pdf %}
  <div class="cv-shortcuts__actions">
  {%- if site.author.cv_en_pdf %}
    <a class="shortcut-btn shortcut-btn--primary" href="{{ site.author.cv_en_pdf | relative_url }}" target="_blank" rel="noopener"><span>Download CV (English · PDF)</span><span class="shortcut-btn__arrow" aria-hidden="true">↗</span></a>
  {%- endif %}
  {%- if site.author.cv_zh_pdf %}
    <a class="shortcut-btn" href="{{ site.author.cv_zh_pdf | relative_url }}" target="_blank" rel="noopener"><span>下载中文简历 (PDF)</span><span class="shortcut-btn__arrow" aria-hidden="true">↗</span></a>
  {%- endif %}
  </div>
{%- else %}
  <p class="cv-bar__note">Full PDF versions (including awards, talks, and service) are available upon request via <a href="mailto:{{ site.author.email }}">email</a>.</p>
{%- endif %}
</div>

## Education &amp; Academic Visits

<div class="experience-list">
  <div class="experience-entry">
    <div class="experience-entry__header"><h3>Ph.D. in Atmospheric Science</h3><span class="experience-entry__date">2022 – 2027 (expected)</span></div>
    <p class="experience-entry__meta">Department of Earth System Science, Tsinghua University · Beijing, China</p>
    <p>Supervisor: <a href="https://jonathonwright.github.io/" target="_blank" rel="noopener">Prof. Jonathon S. Wright</a><br>Ph.D. Thesis (in progress): <em>Interactions Between the South Pacific Convergence Zone and Atmospheric Waves</em></p>
  </div>
  <div class="experience-entry">
    <div class="experience-entry__header"><h3>Visiting Scholar</h3><span class="experience-entry__date">2025 – 2026</span></div>
    <p class="experience-entry__meta">Climate Change Research Centre, UNSW Sydney · Sydney, Australia</p>
    <p>Supervisor: Prof. Steven C. Sherwood<br>Research area: Wave–convection interaction</p>
  </div>
  <div class="experience-entry">
    <div class="experience-entry__header"><h3>B.E. in Physical Oceanography</h3><span class="experience-entry__date">2018 – 2022</span></div>
    <p class="experience-entry__meta">Ocean University of China · Qingdao, China</p>
    <p>Advisor: Prof. Lixiao Xu<br>Bachelor’s Thesis: <em>SPCZ–Ocean Dipole Interaction</em></p>
  </div>
</div>

## Quick Index

<ul class="cv-quick-list">
  <li><strong>Research:</strong> Overview of published and ongoing themes on <a href="{{ '/research/' | relative_url }}">Research</a>.</li>
  <li><strong>Publications:</strong> Full list with direct DOI links on <a href="{{ '/publications/' | relative_url }}">Publications</a> and <a href="{{ site.author.google_scholar }}" target="_blank" rel="noopener">Google Scholar</a>.</li>
  <li><strong>Open-source Software:</strong> <a href="{{ '/software/' | relative_url }}">MetForge</a> and repositories on <a href="{{ site.author.github }}" target="_blank" rel="noopener">GitHub</a>.</li>
</ul>

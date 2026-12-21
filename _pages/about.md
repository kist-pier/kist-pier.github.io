---
layout: home
title: Home
permalink: /
description: "PIER Lab at KIST — research on physical intelligence and embodied robotics: force-aware control, visuomotor policies, and whole-body coordination led by Dr. Keunwoo Jang."

announcements:
  enabled: true
  scrollable: true
  limit: 6
selected_papers: true
social: false
---

<!-- Hero Section -->
<div class="hero-section">
  <div class="container">
    <div class="hero-layout">
      <div class="hero-left">
        <p class="hero-subtitle" style="color:rgba(255,255,255,0.88);">KIST (Korea Institute of Science and Technology) · Center for Humanoid Research, Artificial Intelligence and Robot Institute</p>
        <h1><span class="pier-accent">P</span>hysical <span class="pier-accent">I</span>ntelligence &amp;<br><span class="pier-accent">E</span>mbodied <span class="pier-accent">R</span>obotics Lab</h1>
        <p class="hero-desc" style="color:rgba(255,255,255,0.9);">
          The <strong>PIER Lab (PIERLab)</strong> at KIST studies how robots can physically interact with, perceive,
          and reason about the real world—bridging the gap between AI and embodied intelligence by integrating
          physical embodiment through force-aware sensing, visuomotor policies driven by imitation learning and VLA,
          and coordinated whole-body control for agile, contact-rich interaction.
        </p>
        <div class="hero-buttons">
          <a href="/research/" class="hero-btn primary">Our Research</a>
          <a href="/publications/" class="hero-btn primary">Publications</a>
        </div>
      </div>
      <div class="hero-right">
        <img src="/assets/img/pier_lab_hero.png" alt="PIER Lab" class="hero-logo-right" onerror="this.style.display='none'">
      </div>
    </div>
  </div>
</div>

<!-- Research Areas Preview Band -->
<div class="research-areas">
  <div class="container">
    <h2 class="section-title">Research Areas</h2>
    <div class="research-grid" data-reveal-group="home-research">

      {% for area in site.data.research_areas.areas %}
      <a class="research-preview-card" href="/research/#{{ area.title | slugify }}">
        <div class="research-icon" aria-hidden="true"><i class="{{ area.icon | escape }}"></i></div>
        <h3>{{ area.title | escape }}</h3>
        <p>{{ area.summary | escape }}</p>
      </a>
      {% endfor %}

    </div>

  </div>
</div>

---
layout: default
title: Senior Backend Engineer
home: true
---
<section class="hero">
  <div>
    <div class="label"><i></i> Berlin, Germany</div>
    <h1>Madhankumar<br>Kalviselvam</h1>
    <p class="role">Senior Backend Engineer</p>
    <p class="intro">I build backend systems for news, commerce and banking. Today I work on the services behind BILD’s mobile apps at Axel Springer.</p>
    <div class="actions">
      <a class="primary" href="#work">Explore my work <span>↓</span></a>
      <a href="https://github.com/selvapuram"><svg width="19" height="19" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 0a12 12 0 0 0-3.79 23.39c.6.11.82-.26.82-.58v-2.23c-3.34.72-4.04-1.42-4.04-1.42-.55-1.39-1.34-1.76-1.34-1.76-1.09-.75.08-.73.08-.73 1.21.09 1.84 1.24 1.84 1.24 1.07 1.84 2.81 1.31 3.5 1 .11-.78.42-1.31.76-1.61-2.66-.3-5.46-1.33-5.46-5.93 0-1.31.47-2.38 1.24-3.22-.12-.3-.54-1.52.12-3.18 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 6 0c2.29-1.55 3.3-1.23 3.3-1.23.66 1.66.24 2.88.12 3.18.77.84 1.24 1.91 1.24 3.22 0 4.61-2.8 5.62-5.48 5.92.43.37.81 1.1.81 2.22v3.3c0 .32.22.7.83.58A12 12 0 0 0 12 0Z"/></svg>GitHub ↗</a>
    </div>
  </div>
  <img src="/assets/berlin.svg" width="600" height="460" alt="Illustration of the Berlin TV Tower and cathedral across the Spree">
</section>
<section id="work">
  <div class="section-title"><h2>Selected work</h2><a href="/experience/">Full experience →</a></div>
  {% assign studies = site.pages | where: "layout", "study" | sort: "order" %}
  {% for study in studies %}
  <a class="project" href="{{ study.url }}">
    <span class="badge {{ study.brand }}">{{ study.logo }}</span>
    <div><span class="label">{{ study.company }}</span><h3>{{ study.title }}</h3></div>
    <span class="domain">{{ study.domain }}</span><span class="arrow">↗</span>
  </a>
  {% endfor %}
</section>

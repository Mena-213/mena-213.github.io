---
layout: academic
title: Publications
permalink: /publications/
nav: true
nav_order: 1
---

{% assign years = site.data.papers | group_by: 'year' %}
{% for year in years %}
<h2>{{ year.name }}</h2>
<ul>
{% for paper in year.items %}
  <li>
    <span class="venue">{{ paper.badge }}</span>
    <div>
      <h3>{{ paper.title | escape }}</h3>
      <div>{{ paper.authors | escape | replace: 'Mena Hany', '<strong>Mena Hany</strong>' | replace: 'Mena Hanna', '<strong>Mena Hanna</strong>' }}</div>
      <div><em>{{ paper.venue | escape }}</em></div>
      <a class="paper-link" href="{{ paper.url }}" aria-label="Paper: {{ paper.title | escape }}">Paper</a>
    </div>
  </li>
{% endfor %}
</ul>
{% endfor %}

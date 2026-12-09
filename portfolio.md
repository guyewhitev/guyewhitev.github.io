---
layout: page
title: Monthly Issue
permalink: /monthly-issue/
---

# This Month’s Issue

<div class="issue-list">
{% for issue in site.data.monthly-issue %}
  <div class="issue-card">
    <h2>{{ issue.title }}</h2>
    <p class="issue-meta"><strong>When:</strong> {{ issue.date }}</p>
    <p>{{ issue.description }}</p>
    {% if issue.link %}<p><a href="{{ issue.link | relative_url }}">Read the full issue →</a></p>{% endif %}
  </div>
{% endfor %}
</div>

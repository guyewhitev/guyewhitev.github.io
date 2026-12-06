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
    <p class="issue-meta"><strong>When:</strong> {{ issue.date }}<br>
    <p>{{ issue.description }}</p>
  </div>
{% endfor %}
</div>
---
layout: page
title: Monthly Issue
permalink: /monthly-issue/
---

# This Month’s Issue

<div class="event-list">
{% for event in site.data.monthly-issue %}
  <div class="event-card">
    <h2>{{ event.title }}</h2>
    <p class="event-meta"><strong>When:</strong> {{ event.date }}<p>
    <p>{{ event.description }}</p>
     <p>{{ event.link }}</p>
{% endfor %}

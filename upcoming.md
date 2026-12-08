---
layout: page
title: Upcoming Events
permalink: /upcoming/
---

# Upcoming events in the month of December.

<div class="event-list">
{% for event in site.data.events %}
  <div class="event-card">
    <h2>{{ event.title }}</h2>
    <p class="event-meta"><strong>When:</strong> {{ event.date }}</p>
    <p>{{ event.description }}</p>
    <p>{{ event.link }}</p>
  </div>
{% endfor %}
</div>
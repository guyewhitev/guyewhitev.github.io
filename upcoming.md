---
layout: page
title: Upcoming Events
permalink: /upcoming/
---

# Upcoming Events

Here's what's coming up in the month of December.

<div class="event-list">
{% for event in site.data.events %}
  <div class="event-card">
    <h2>{{ event.title }}</h2>
    <p class="event-meta"><strong>When:</strong> {{ event.date }}<br>
    <strong>Where:</strong> {{ event.location }}</p>
    <p>{{ event.description }}</p>
  </div>
{% endfor %}
</div>

Questions about an event? [Contact us]({{ '/contact/' | relative_url }}).
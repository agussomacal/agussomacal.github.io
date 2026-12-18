---
layout: page
title: talks
permalink: /talks/
description: Talks, seminars and lectures. Sources for the slides are in my <a href="https://github.com/agussomacal/presentations">presentations</a> repository.
nav: true
nav_order: 2
---

<!-- Each talk is a file in _talks/ (see CONTENT_GUIDE.md). This page lists them grouped by year, newest first. -->
<div class="talks">
{% assign talks = site.talks | sort: "date" | reverse %}
{% assign talks_by_year = talks | group_by_exp: "talk", "talk.date | date: '%Y'" %}
{% for year in talks_by_year %}
  <h2 class="year">{{ year.name }}</h2>
  <table class="table table-sm table-borderless">
    {% for talk in year.items %}
      {% assign body = talk.content | strip_html | strip %}
      <tr>
        <th scope="row" style="width: 15%">
          {% case talk.date_precision %}
            {% when 'year' %}
            {% when 'month' %}{{ talk.date | date: '%b' }}
            {% else %}{{ talk.date | date: '%b %-d' }}
          {% endcase %}
        </th>
        <td>
          {% if body != '' %}
            <a href="{{ talk.url | relative_url }}"><strong>{{ talk.title }}</strong></a>
          {% else %}
            <strong>{{ talk.title }}</strong>
          {% endif %}
          <br>
          {% if talk.event_url %}
            <a href="{{ talk.event_url }}"><em>{{ talk.event }}</em></a>
          {% else %}
            <em>{{ talk.event }}</em>
          {% endif %}
          {% if talk.location %}— {{ talk.location }}{% endif %}
          {% if talk.type %}<span class="text-muted">· {{ talk.type }}</span>{% endif %}
          {% if talk.slides or talk.video or body != '' %}
            <div class="links">
              {% if body != '' %}
                <a href="{{ talk.url | relative_url }}" class="btn btn-sm z-depth-0" role="button">Details</a>
              {% endif %}
              {% if talk.slides %}
                {% if talk.slides contains '://' %}
                  <a href="{{ talk.slides }}" class="btn btn-sm z-depth-0" role="button">Slides</a>
                {% else %}
                  <a href="{{ talk.slides | relative_url }}" class="btn btn-sm z-depth-0" role="button">Slides</a>
                {% endif %}
              {% endif %}
              {% if talk.video %}
                <a href="{{ talk.video }}" class="btn btn-sm z-depth-0" role="button">Video</a>
              {% endif %}
            </div>
          {% endif %}
        </td>
      </tr>
    {% endfor %}
  </table>
{% endfor %}
</div>

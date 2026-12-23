---
permalink: /news/
title: "News"
author_profile: true
---

<ul class="news-list">
{% for item in site.data.news %}
  <li><strong>{{ item.date }}</strong>: {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}
</ul>

---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am an assistant teaching professor in the [Data to Knowledge Lab](https://d2k.rice.edu/about) (abbr. D2K Lab), [Statistics Department](https://statistics.rice.edu/about), at Rice University. I obtained my Ph.D. from the Electrical & Computer Engineering (ECE) department at the University of Delaware in 2022, under the supervision of Charles Black Evans Professor [Kenneth Barner](https://www.ece.udel.edu/people/faculty/barner/).

## News

<ul class="news-list">
{% for item in site.data.news limit: 5 %}
  <li><strong>{{ item.date }}</strong>: {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}
</ul>

{% if site.data.news.size > 5 %}
[See all news &rarr;](/news/)
{% endif %}

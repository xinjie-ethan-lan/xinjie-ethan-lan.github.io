---
permalink: /
title: "Xinjie Lan"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am an assistant teaching professor in the [Data to Knowledge Lab](https://d2k.rice.edu/about) (abbr. D2K Lab), [Statistics Department](https://statistics.rice.edu/about), at Rice University. I obtained my Ph.D. from the Electrical & Computer Engineering (ECE) department at the University of Delaware in 2022, under the supervision of Charles Black Evans Professor [Kenneth Barner](https://www.ece.udel.edu/people/faculty/barner/).

My research focuses on machine learning theory, eXplainable AI (XAI), spatial-temporal forecasting, and computer vision. My research philosophy is to empower AI by statistics. Specifically, I aim to promote AI by applying statistical theory to explain the behavior of AI models and then optimizing the performance of AI models in different applications. 

Recently, I have been very interested in the following research topics:
- Explaining the attention mechanism based on Bayesian theory and kernel methods for time series forecasting.
- Optimizing Transformers for spatial-temporal forecasting to improve extreme weather resiliency. 
- Improving image style transfer based on distribution matching and Fourier theory.
- Improving domain generalization based on information theory.

## News

<ul class="news-list">
{% for item in site.data.news limit: 5 %}
  <li><strong>{{ item.date }}</strong>: {{ item.text | markdownify | remove: '<p>' | remove: '</p>' | strip }}</li>
{% endfor %}
</ul>

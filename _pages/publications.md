---
title: "CPSL - Publications"
layout: gridlay
excerpt: "CPSL -- Publications."
sitemap: false
permalink: /publications/
---


# Publications

(See also [Google Scholar](https://scholar.google.com/citations?hl=en&user=rF6Q-egAAAAJ&view_op=list_works&sortby=pubdate).)

## Journal Articles

{% assign items = site.data.publist | where: "type", "journal" %}{% assign n = items.size %}{% for publi in items %}
  ({{ n | minus: forloop.index0 }}) {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}

{% endfor %}

## Conference Proceedings

{% assign items = site.data.publist | where: "type", "conference" %}{% assign n = items.size %}{% for publi in items %}
  ({{ n | minus: forloop.index0 }}) {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}

{% endfor %}

## Working Papers and Preprints

{% assign items = site.data.publist | where: "type", "working" %}{% assign n = items.size %}{% for publi in items %}
  ({{ n | minus: forloop.index0 }}) {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}

{% endfor %}

## Patents

Rickli, J.L., Yildirim, M., Kilani, M., Kim, E., Epple, J., System and Method for Predicting Machine Failure, US Patent Application 17/970,758 (2023). <br />
Rickli, J.L., Yildirim, M., Kim, E., Epple, J., Kilani, M., Factory Execution @ Speed of Thought, Provisional Patent Submitted, No. 2054691 (2021).

## Datasets

Ezzat, A.A., Yildirim, M., Mansouri, M., 2025 PG&E Energy Analytics Challenge: Electric Load Forecasting Datasets, Zenodo (2025). [doi:10.5281/zenodo.17085273](https://doi.org/10.5281/zenodo.17085273)

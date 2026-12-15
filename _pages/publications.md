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

{% for publi in site.data.publist %}{% if publi.type == "journal" %}
  {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}{% if publi.news2 and publi.news2 != "" %}<br /><span class="text-danger">{{ publi.news2 }}</span>{% endif %}

{% endif %}{% endfor %}

## Conference Proceedings

{% for publi in site.data.publist %}{% if publi.type == "conference" %}
  {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}{% if publi.news2 and publi.news2 != "" %}<br /><span class="text-danger">{{ publi.news2 }}</span>{% endif %}

{% endif %}{% endfor %}

## Working Papers and Preprints

{% for publi in site.data.publist %}{% if publi.type == "working" %}
  {{ publi.title }} <br />
  <em>{{ publi.authors }} </em><br />{% if publi.link.url and publi.link.url != "" %}<a href="{{ publi.link.url }}">{{ publi.link.display }}</a>{% else %}{{ publi.link.display }}{% endif %}{% if publi.news2 and publi.news2 != "" %}<br /><span class="text-danger">{{ publi.news2 }}</span>{% endif %}

{% endif %}{% endfor %}

## Patents

Rickli, J.L., Yildirim, M., Kilani, M., Kim, E., Epple, J., System and Method for Predicting Machine Failure, US Patent Application 17/970,758 (2023). <br />
Rickli, J.L., Yildirim, M., Kim, E., Epple, J., Kilani, M., Factory Execution @ Speed of Thought, Provisional Patent Submitted, No. 2054691 (2021).

## Datasets

Ezzat, A.A., Yildirim, M., Mansouri, M., 2025 PG&E Energy Analytics Challenge: Electric Load Forecasting Datasets, Zenodo (2025). [doi:10.5281/zenodo.17085273](https://doi.org/10.5281/zenodo.17085273)

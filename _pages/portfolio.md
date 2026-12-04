---
layout: page_portfolio
title: portfolio
permalink: /portfolio/
description: interfaces and websites I built on my own time
nav: true
nav_order: 3
---

{% assign portfolio_projects = site.data.portfolio | sort: "importance" %}
<div class="pf-grid" id="pf-grid">
  {% for project in portfolio_projects %}
    {% include portfolio_card.liquid index=forloop.index %}
  {% endfor %}
</div>

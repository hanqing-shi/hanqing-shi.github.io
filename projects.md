---
layout: page
title: Projects
permalink: /projects.html
math: false
---

{% for category in site.project_categories %}
{%- assign projects = site.projects | where: "category", category | sort: "importance" -%}
{%- if projects.size > 0 %}
<h2>{{ category | capitalize }}</h2>
<ul>
{%- for p in projects %}
  <li>{{ p.title }} — {{ p.description }} — <a href="{{ p.url | relative_url }}">Read</a></li>
{%- endfor %}
</ul>
{%- endif %}
{% endfor %}

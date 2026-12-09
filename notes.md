---
layout: page
title: Notes
permalink: /notes.html
math: false
---

<ul>
{%- for post in site.posts %}
  <li>{{ post.title }} <em>({{ post.date | date_to_string: "ordinal", "US" }})</em> — <a href="{{ post.url | relative_url }}">Read</a></li>
{%- endfor %}
</ul>

---
layout: default
title: Series
lang: en
series: true
permalink: /en/series/
counterpart_url: /series/
counterpart_lang: zh-CN
description: "Multi-part technical series in English on Ray's Blog, with links to the Chinese originals."
---

[中文系列合集]({{ '/series/' | relative_url }})

{% comment %}
  Find all English series index pages under en/series/, excluding this page.
{% endcomment %}
{% assign series_pages = site.pages | where_exp: 'p', 'p.path contains "en/series/"' %}
{% assign series_indexes = series_pages | where: 'name', 'index.md' %}
{% assign series_indexes = series_indexes | where_exp: 'p', 'p.url != page.url' %}
{% assign series_list = series_indexes | sort: 'title' %}

{% if series_list and series_list.size > 0 %}
<ul class="post-list" style="list-style: none; padding-left: 0;">
  {% for sp in series_list %}
  <li style="margin-bottom: 1.2em;">
    <h2 style="margin: 0;">
      <a class="post-link" href="{{ sp.url | relative_url }}">{{ sp.title | default: sp.url }}</a>
    </h2>
    {% if sp.subtitle and sp.subtitle != "" %}
      <span class="post-meta">{{ sp.subtitle }}</span>
    {% elsif sp.description %}
      <span class="post-meta">{{ sp.description }}</span>
    {% endif %}
  </li>
  {% endfor %}
</ul>
{% else %}
<p>No series found yet. Create an <code>index.md</code> under <code>en/series/&lt;series-name&gt;/</code>.</p>
{% endif %}

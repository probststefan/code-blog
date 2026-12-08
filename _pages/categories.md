---
layout: page
permalink: /categories/
title: Archive
---

{% assign sorted = site.categories | sort %}
<div class="archive">
{% for category in sorted %}
  {% assign category_name = category | first %}
  <section class="archive__group" id="{{ category_name | slugify }}">
    <h2>{{ category_name }}</h2>
    <ul class="archive__list">
    {% for post in site.categories[category_name] %}
      <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time> <a href="{{ post.url | relative_url }}">{{ post.title | markdownify | strip_html | strip }}</a></li>
    {% endfor %}
    </ul>
  </section>
{% endfor %}

<section class="archive__group">
  <h2>All posts</h2>
  <ul class="archive__list">
  {% for post in site.posts %}
    <li><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time> <a href="{{ post.url | relative_url }}">{{ post.title | markdownify | strip_html | strip }}</a></li>
  {% endfor %}
  </ul>
</section>
</div>

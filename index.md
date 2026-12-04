---
layout: default
title: Home
---

## Posts

{% if site.posts.size > 0 %}
<ul>
  {% for post in site.posts %}
    <li>
      <span>{{ post.date | date: "%Y-%m-%d" }}</span> &mdash;
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
{% else %}
<p>No posts found in site.posts.</p>
{% endif %}

---
layout: default
title: Blog
---

# Blog

Technical notes on machine learning systems, competitive ML, and agentic engineering.

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <span style="color: var(--muted); font-size: 0.9rem;"> — {{ post.date | date: "%B %d, %Y" }}</span>
    </li>
  {% endfor %}
</ul>

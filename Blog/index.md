---
title: Blog
lede: Write-ups of research projects and things I've learnt along the way.
---

<ul class="entry-list">
{%- for post in site.posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %B %Y" }}</time>{% if post.summary %}. {{ post.summary }}{% endif %}</p>
  </li>
{%- endfor %}
</ul>

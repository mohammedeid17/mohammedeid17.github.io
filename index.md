---
layout: default
title: Happy Birthday Ya Khoukha 🎂
---

<h2>أهم حدث في حياتي اليوم</h2>

{% if site.posts.size > 0 %}
<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      <small>
        <time datetime="{{ post.date | date_to_xmlschema }}">
          {{ post.date | date: "%B %-d, %Y" }}
        </time>
      </small>
    </li>
  {% endfor %}
</ul>
{% else %}
<p>No posts published yet.</p>
{% endif %}

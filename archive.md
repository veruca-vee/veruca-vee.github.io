---
layout: page
title: Archive
permalink: /archive/
---

Every post, newest first, grouped by year.

{% assign postsByYear = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in postsByYear %}
## {{ year.name }}

<ul>
{% for post in year.items %}
  <li><span class="post-meta">{{ post.date | date: "%b %-d, %Y" }}</span> · <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
{% endfor %}
</ul>
{% endfor %}

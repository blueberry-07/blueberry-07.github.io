---
layout: default
title: Blog
permalink: /blog/
---

# Blog

Here I will post what I have written.  I would not say I am good at writing, as I tend not to proofread what I've written very carefully.  I am going to write whatever I want, mostly personal stuff, but some of these posts will be academic (most likely physics).

<div class="blog-table" markdown="1">

{% assign posts = site.posts -%}
{% if posts.size > 0 %}

| Date | Title |
|:---|:---|
{% for post in posts -%}
| {{ post.date | date: "%d %B %Y" }} | [{{ post.title | replace: "|", "&#124;" | escape }}]({{ post.url | relative_url }}) |
{% endfor %}

{% endif %}

</div>
---
layout: default
title: Home
permalink: /
---

# Hello, I'm Your Name.

I'm a student with an interest in mathematics, research, and the broader intellectual landscape surrounding science.

Welcome to my little corner of the internet. 

This website is a place for collecting ideas, writing about things I find interesting, and documenting some of the work I do.

## Explore

- [About me](about/)
- [Research and projects](research/)
- [Writing and notes](writing/)

## Recent posts

{% for post in site.posts limit:3 %}

- [{{ post.title }}]({{ post.url | relative_url }})
  <span class="post-date">
    {{ post.date | date: "%d %B %Y" }}
  </span>

{% endfor %}

---

I can also be found [elsewhere on the internet](about/).
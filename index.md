---
layout: default
title: Home
permalink: /
---

<figure>
  <img
    src="{{ '/assets/images/homepage.png' | relative_url }}"
    alt="homepage"
    style="max-width: 30%;"
  >
</figure>

I am an integrated masters physics student at Corpus Christi College in the University of Cambridge.  This will be my homepage, with no particular theme in mind.  I always loved visiting other people's pages and clicking on their links, so that's the idea I had in mind when creating this webpage: most importantly, I wouldn't put a navigation bar (with the exception of this home page), so you will have to click around.  Regardless, I hope you will find it interesting to look around, enjoy!

## Explore

- [About me](about/)
- [Research and projects](research/)
- [Blog](blog/)
- [Miscellaneous](misc/)

## Recent posts

{% for post in site.posts limit:3 %}
- [{{ post.title }}]({{ post.url | relative_url }})
  <span class="post-date">
    {{ post.date | date: "%d %B %Y" }}
  </span>
{% endfor %}


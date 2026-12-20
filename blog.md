---
layout: default
title: Blog
permalink: /blog/
---

# Blog

Here I will post what I have written.  I would not say I am good at writing, as I tend not to proofread what I've written very carefully.  I am going to write whatever I want, mostly personal stuff, but some of these posts will be academic (most likely physics).  
<ul class="post-list">

{% for post in site.posts %}

<li>
    <span class="post-date">
        {{ post.date | date: "%d %B %Y" }}
    </span>

    <a class="post-title"
       href="{{ post.url | relative_url }}">
        {{ post.title }}
    </a>

    <p>{{ post.excerpt }}</p>
</li>

{% endfor %}

</ul>
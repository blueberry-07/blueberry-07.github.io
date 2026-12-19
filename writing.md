---
layout: default
title: Writing
permalink: /writing/
---

# Writing and notes

A collection of essays, thoughts,
mathematical notes and other writing.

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
---
layout: portfolio
permalink: /blog/
title: Writing
nav: true
nav_order: 1
description: Personal notes from my training in IT, cybersecurity and software development.
---

<header><article><small>Ahmed Kordofani &nbsp; / &nbsp; Archive</small>
<h1>Writing<em>.</em></h1>
<p>Notes from my time at Generation UK and Makers Academy, from setting up networks to building my first web apps.</p></article></header>
{% for entry in site.posts %}
<section>
<small>{{ entry.date | date: '%-d %B %Y' }}</small>
<div><h2><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h2>
<p>{{ entry.description | escape }}</p></div>
</section>
{% endfor %}

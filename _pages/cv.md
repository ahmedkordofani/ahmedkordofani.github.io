---
layout: portfolio
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Music production, audio engineering and technical training.
---

{% assign cv = site.data.resume %}
<header><article><small>Curriculum vitae &nbsp; / &nbsp; London, UK</small>
<h1>Ahmed <em>Kordofani</em></h1>
<p>{{ cv.basics.label | escape }}</p>
<aside><a href="mailto:{{ cv.basics.email }}">Email me →</a><button type="button" onclick="window.print()">Print or save PDF</button></aside>
</article></header>
<section><h2>Experience</h2><div>
{% for role in cv.work %}
<div class="item"><small>{{ role.startDate | slice: 0, 4 }}{% unless role.endDate %} – Present{% endunless %}</small>
<h3>{{ role.name | escape }}</h3><p><b>{{ role.position | escape }}</b><br>{{ role.summary | replace_first: "Actively participate", "Participated" | escape }}</p>{% if role.highlights.size > 0 %}<details><summary>Highlights</summary><ul>{% for point in role.highlights %}<li>{{ point | escape }}</li>{% endfor %}</ul></details>{% endif %}</div>
{% endfor %}
</div></section>
<section><h2>Projects</h2><div>
<div class="item"><h3><a href="/#work">SoulFrame</a></h3><p>I’m developing a tool for producers to review AI-generated drafts, document what they hear and plan revisions.</p></div>
{% for project in cv.projects %}
<div class="item"><h3>{{ project.name | escape }}</h3><p>{{ project.summary | escape }}</p>{% if project.highlights.size > 0 %}<details><summary>Highlights</summary><ul>{% for point in project.highlights %}<li>{{ point | escape }}</li>{% endfor %}</ul></details>{% endif %}</div>
{% endfor %}
</div></section>
<section><h2>Education</h2><div>
{% for course in cv.education %}
<div class="item"><small>{{ course.endDate | slice: 0, 4 }}</small><h3>{{ course.institution | escape }}</h3><p>{{ course.area | escape }}</p></div>
{% endfor %}
</div></section>
<section><h2>Skills</h2><div><p>Music production, mixing, mastering, audio editing and sound design.</p><p>{{ cv.skills | map: 'name' | join: ' · ' | escape }}</p></div></section>
<section><h2>Languages</h2><div>{% for lang in cv.languages %}<p>{{ lang.language | escape }} · {{ lang.fluency | escape }}</p>{% endfor %}</div></section>
<section><h2>Interests</h2><div>{{ cv.interests | map: 'name' | join: ' · ' | escape }}</div></section>

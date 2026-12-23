---
layout: page
title: projects
permalink: /projects/
description: distributed systems and web projects, with papers, code and live links
nav: true
nav_order: 3
display_categories: [distributed systems, web development, earlier projects]
---

<link rel="stylesheet" href="/assets/css/sections.css?v=20261223">
{% for category in page.display_categories %}
<div class="place"><h2>{{ category | capitalize }}</h2></div>
{% assign list = site.projects | where: "category", category | sort: "importance" %}
{% for project in list %}
<div class="project">
<div class="project-head"><h3><a href="{{ project.url }}">{{ project.title }}</a></h3><span>{{ project.when }}</span></div>
<p>{{ project.summary }}</p>
<div class="tags">{% for item in project.stack %}<span>{{ item }}</span>{% endfor %}</div>
<div class="project-links"><a href="{{ project.url }}">Details</a>{% for link in project.links %} <a href="{{ link.url }}">{{ link.label }}</a>{% endfor %}</div>
</div>
{% endfor %}
{% endfor %}

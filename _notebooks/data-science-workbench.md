---
layout: default
title: The Data Science Workbench
permalink: /notebooks/data-science-workbench/
status: active
published: true
order: 3
slug: data-science-workbench
thumbnail: /images/notebooks/data-science-workbench/main-square.png
image: /images/notebooks/data-science-workbench/main.png
description: >
  Standalone explanations of the concepts, tools and habits that make it easier
  to work independently with data and code.
sitemap: false
---

# {{ page.title }}

**Status:** {{ page.status | capitalize }}

This notebook is a place to explore the building blocks of data science and
coding: what they are, why they are useful, and how to use them with purpose.

Each chapter can start with a small problem and work towards an idea or tool
that helps solve it. The aim is to build understanding and confidence, so
that readers can adapt what they learn to their own work.

Chapters can be read independently, in any order. There is no fixed syllabus
or publication schedule. Where a topic has already been explored elsewhere,
we can link to that work or develop a different angle rather than repeat it.





{% if page.slug %}

{% assign chapters = site.posts
    | where: "notebook", page.slug
    | sort: "chapter" %}

{% if chapters.size > 0 %}

<h1>Chapters</h1>

<ol class="chapter-list">

{% for chapter in chapters %}

<li>
{% if chapter.status == "published" and chapter.date <= site.time %}

    <a
        href="{{ chapter.url | relative_url }}"
        data-summary="{{ chapter.summary }}"
        class="chapter-link">
        {{ chapter.title }}
    </a>

{% elsif chapter.status == "ongoing"
    or chapter.date > site.time %}

    <em style="color:#888;">
        Coming soon: {{ chapter.title }}
    </em>

{% endif %}
</li>

{% endfor %}

</ol>

{% endif %}
{% endif %}


<img
    class="notebook-banner"
    src="{{ page.image | relative_url }}"
    alt="{{ A wooden workbench with hand tools, a laptop and a chart }}">

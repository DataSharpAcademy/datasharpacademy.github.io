---
layout: default
title: Mecklenburg-Vorpommern
permalink: /notebooks/mecklenburg-vorpommern/
status: active
published: true
order: 4
slug: mecklenburg-vorpommern
thumbnail: /images/notebooks/mecklenburg-vorpommern/main-square.svg
image: /images/notebooks/mecklenburg-vorpommern/main.svg
description: >
  Getting to know Mecklenburg-Vorpommern through data, maps and visualisations,
  from its landscapes and wildlife to the Baltic Sea.
sitemap: false
---

# {{ page.title }}

**Status:** {{ page.status | capitalize }}

I recently moved to Mecklenburg-Vorpommern, and there is a lot about this
region that I have yet to discover. This notebook is a place to explore it
through data, maps and visualisations.

Each chapter can follow a different question, whether it takes us across the
land, along the coast or out to sea. There is no fixed route or schedule: the
questions and datasets will emerge along the way.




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
    alt="{{ Black silhouette map of Mecklenburg-Vorpommern }}">



<small>Map boundary data: <a href="https://www.naturalearthdata.com/">Natural Earth</a>.</small>

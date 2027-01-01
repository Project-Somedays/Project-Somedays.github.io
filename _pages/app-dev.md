---
permalink: /app-dev/
title: "App Dev"
layout: archive
entries_layout: grid
show_excerpts: true
classes: wide
toc: true
toc_sticky: true
author_profile: false
sidebar:
  nav: "app_dev_nav"
---

Most beginners trying to build an app spend weeks wrestling with CSS, buttons, and authentication before ever learning how to structure a relational database.

My path accidentally flipped that order—and it turned out to be the best accidental curriculum imaginable. Each step up this **ladder of abstraction** let me isolate one layer of software thinking before taking on the next:

1. **[No-Code: Google AppSheet]({{ '/appsheet/' | relative_url }})** — Let the tool auto-generate the UI so 100% of your brainpower goes into **tables, keys, relationships, and slices**.
2. **[Low-Code: Power Apps]({{ '/power-apps/' | relative_url }})** — Use familiar Excel-like formulas (Power Fx) to step into **custom reactive UI, state, and filtering** without starting from a blank code editor.
3. **[Vibe-Coded: Flutter/Dart]({{ '/flutter/' | relative_url }})** — Pair real data-modelling intuition (`dbdiagram.io` + Supabase) with **agentic AI** to go from nothing to a working cross-platform app in a single day.

Even when I can't share confidential work apps, the *schemas, patterns, and mistake knowledge* behind them are fair game.

## App Dev Tool Belt

{% include skill-tree.html tree_key="app_dev" %}

## All App Dev Lab Notes

{% assign app_dev_posts = site.tags['app-dev'] %}
{% if app_dev_posts and app_dev_posts.size > 0 %}
<div class="entries-grid">
  {% for post in app_dev_posts %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
{% else %}
<p><em>First write-ups brewing in <code>_drafts/app-dev/</code> &mdash; watch this space!</em></p>
{% endif %}

---
permalink: /power-apps/
title: "Low-Code App Dev with Power Apps"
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

## Excel Brain Meets Reactive UI

If AppSheet teaches you how to *store* data, **Microsoft Power Apps** is the gentle bridge into *designing* how users interact with it. Using Excel-like **Power Fx** formulas, you quietly pick up the same mental model behind modern front-end frameworks—declarative UI, state, conditional visibility, filtering, and data connectors—without staring down a blank code editor.

## Where the Value Lives (Without Sharing Work Apps)

Because the Power Apps I've built solve internal problems at work, I can't post screenshots of the apps themselves. Instead, posts here capture the transferable stuff:

- **Sanitised UI & state patterns** (multi-screen forms, dynamic galleries, clean navigation).
- **Delegation gotchas & mistake knowledge** (the exact moments low-code fights back).
- **Knowing the ceiling** — spotting the inflection point where low-code actually gets *harder* than writing real code.

## Power Apps Lab Notes

{% assign powerapps_posts = site.tags['power-apps'] %}
{% if powerapps_posts and powerapps_posts.size > 0 %}
<div class="entries-grid">
  {% for post in powerapps_posts %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
{% else %}
<p><em>Sanitised Power Apps patterns and mistake knowledge coming soon &mdash; watch this space!</em></p>
{% endif %}

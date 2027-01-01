---
permalink: /flutter/
title: "Vibe-Coded Apps with Flutter/Dart"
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

## Why Foundations Beat Blind "Vibe Coding"

Asking an AI to one-shot an app from a vague prompt usually produces a glorious plate of spaghetti—the software equivalent of rote-learning Blender magic tricks with no mental model of how the system works.

Where **vibe coding with agentic AI** *actually* shines is when you bring your own architecture to the table. Years of messy spreadsheets, AppSheet schemas, and Power Apps UI formulas meant I could sit down with a blank slate, sketch the ERD in `dbdiagram.io`, plan and stand up a **Supabase** backend, and pair efficiently on a **Flutter/Dart** front end—going from zero to a working app (*Wrap Battle*) in a single day.

## Flutter & Dart Lab Notes

{% assign flutter_posts = site.tags['flutter'] %}
{% if flutter_posts and flutter_posts.size > 0 %}
<div class="entries-grid">
  {% for post in flutter_posts %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
{% else %}
<p><em>First build log (<strong>Wrap Battle</strong>) is currently brewing in <code>_drafts/app-dev/</code> &mdash; watch this space!</em></p>
{% endif %}

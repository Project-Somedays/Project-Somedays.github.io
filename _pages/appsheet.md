---
permalink: /appsheet/
title: "No-Code App Dev with Google AppSheet"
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

## Why Start With No-Code?

Building a front end from scratch can eat weeks before you've even tested whether your idea makes sense. **Google AppSheet** flips the equation: point it at a Google Sheet, and it handles the boring CRUD interface automatically so you can spend your energy learning **relational data modelling**—tables, primary keys, references, virtual columns, and slices.

## What I've Built With It

I can't share work apps publicly, so this corner focuses on **anonymised "Problem → 3-Table Pattern" blueprints** and personal builds:

- **Work:** Managing my Activity Dev budget at the National Science and Engineering Challenge, plus lightweight team tracking tools.
- **Personal:** A fuel cost and consumption tracker, a movie-review club with friends, and a boardgame scoring app.

Each one is just a spreadsheet with clean relationships and a UI that stays out of the way.

## The Appsolute Beginner's Guide to AppSheet

Got an idea for an app? Don't know where to begin? Couple Google Sheets + AppSheet with a relatively light amount of Apps Script and you can be *very* dangerous.

<iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?si=E2vRdmoL5dgSF_cR&amp;list=PL2TwGN9VmXKWa38bSUqMxZMNo41L0pQPB" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## AppSheet Lab Notes

{% assign appsheet_posts = site.tags['appsheet'] %}
{% if appsheet_posts and appsheet_posts.size > 0 %}
<div class="entries-grid">
  {% for post in appsheet_posts %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>
{% else %}
<p><em>Schema patterns and AppSheet breakdowns still brewing in <code>_drafts</code> &mdash; watch this space!</em></p>
{% endif %}

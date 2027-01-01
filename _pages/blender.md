---
permalink: /blender/
title: "Blender Biz"
layout: archive
classes: wide
show_excerpts: true
toc: true
author_profile: false
sidebar:
  nav: "blender_nav"
---

Expanding from 3D printing, CAD, and creative coding into Blender—because it's free, crazy powerful, and gives me an endless supply of systems to unpack.

The goal isn't to churn out glossy portfolio pieces; it's to pick one small area of technical focus per project and actually understand how Blender thinks.

## Blender Tool Belt

{% include skill-tree.html tree=site.data.skills.blender %}

## The Experiment Reel (YouTube Playlist)

<iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?si=i0FT0eVlN4MOCoIg&amp;list=PLFQlXhwnTBUH5xrEaxldpxePuZW2Wumyi" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## All Blender Lab Notes

<div class="entries-grid">
  {% for post in site.tags['blender-biz'] %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>

---
permalink: /threejs/
title: "Threejs"
layout: archive
show_excerpts: true
entries_layout: grid
classes: wide
toc: true
author_profile: false
sidebar:
    nav: "creative_coding_nav"
---

# What is Threejs?

Three.js is a powerful JavaScript library that makes it easy for you to create and animate stunning 3D graphics and experiences directly in your web browser: [https://threejs.org/](https://threejs.org/)

# Why am I learning Threejs?

After spending a LOT of time with p5js, why bother to pick up a whole new framework?

1. I kept hitting performance issues in p5.js and my appetite is now thoroughly whet for particle sims 🔥
2. Want to massively improve your production quality immediately? Try PBL: Physics-Based Lighting
3. Works incredibly well with Blender eg: see my [Controlling Shapekeys with Threejs in Blender]({% post_url creative-coding/creative-coding-tutorials/2025-09-06-controlling-shapekeys-in-threejs %}) post.

# How am I learning Threejs?

Bruno Simon's [Three.js Journey](https://threejs-journey.com/) though I keep distracting myself with side quests 🤣


# All Articles

<div class="entries-grid">
  {% for post in site.tags['threejs'] %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>


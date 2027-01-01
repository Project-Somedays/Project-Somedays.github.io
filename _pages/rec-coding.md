---
permalink: /rec-coding/
title: "Reverse Engineering Challenges"
toc: true
toc_sticky: true
layout: archive
show_excerpts: true
entries_layout: grid
classes: wide
author_profile: false
sidebar:
    nav: "creative_coding_nav"
---

# Reverse Engineering Challenges: Retracing another's steps
## What the heck is reverse-engineering?
Imagine you see a stunning generative art piece online – a mesmerizing swirl of colors, a hypnotic pattern, or an interactive wonder! 🤩 You're hooked! But... how did they *do* that? 🤔 That's where the fun of reverse-engineering comes in!

It's like being a digital detective, breaking down someone else's code to understand their magic tricks. 🪄 By recreating their work, you're not just copying; you're:

* **Scaffolding your skills:** You're learning by doing, picking up new techniques and problem-solving strategies. 🛠️
* **Extracting the essence:** You're figuring out what makes that art so captivating, what "that" spark is. ✨
* **Building your creative muscles:** Once you understand the mechanics, you can start tweaking, adding your own flair, and making it uniquely yours! 🌈🚀 You are now in the space of creative coding.

Think of it as learning a dance routine by watching a pro, then adding your own funky moves. 💃🕺 It's about taking inspiration, understanding the fundamentals, and then letting your own creativity shine! 🌟

## My Reverse-Engineering Efforts
<iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?si=cRkukEB4LWg_puXL&amp;list=PLFQlXhwnTBUEUJxC1wLQbuWck9SRzk9y6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## All Coding Reverse Engineering Projects

<div class="entries-grid">
  {% for post in site.tags['reverse-engineering'] %}
    {% if post.tags contains 'creative-coding' %}
      {% include archive-single.html type="grid" %}
    {% endif %}
  {% endfor %}
</div>

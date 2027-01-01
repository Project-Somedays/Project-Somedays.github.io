---
permalink: /p5js/
title: "p5js"
layout: archive
show_excerpts: true
entries_layout: grid
classes: wide
toc: true
toc_sticky: true
author_profile: false
sidebar:
    nav: "creative_coding_nav"
---
## What is p5js?

p5.js is a JavaScript library and a beginner-friendly tool for creative coding, designed to make coding accessible to artists, designers, educators, and novices. It's an open-source project that helps you create visual, interactive, and animated content right in your web browser. Built on the core principles of Processing, a language developed for visual arts, p5.js provides a comprehensive set of functions for drawing shapes, manipulating color, and handling user input like mouse clicks and keyboard presses.

- Browser-based creativity: Everything you create runs directly in a web browser, making it easy to share your work.

- Accessibility: With a focus on simplicity and a vast community, p5.js lowers the barrier to entry for coding.

- Interactive and dynamic content: It's great for making anything from simple sketches and data visualizations to complex games and generative art.

## 🧙‍♂️Where can I learn this wizardry?

I can highly recommend the following sources:
- Dan Shiffmans' [The Coding Train](https://www.youtube.com/c/TheCodingTrain) especially his [The Nature of Code](https://www.youtube.com/watch?v=70MQ-FugwbI&list=PLRqwX-V7Uu6ZV4yEcW3uDwOgGXKUUsPOM) Playlist

<iframe width="560" height="315" src="https://www.youtube.com/embed/70MQ-FugwbI?si=BJ7stf6kQao9uNEp" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

- [Patt Vira](https://www.youtube.com/@pattvira)

<iframe width="560" height="315" src="https://www.youtube.com/embed/videoseries?si=G2PBPynRtlYz7090&amp;list=PL0beHPVMklwgMz4Z-mNp4_udo9mjBk7pn" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## All Project Walkthroughs

<div class="entries-grid">
  {% for post in site.tags['p5js'] %}
    {% include archive-single.html type="grid" %}
  {% endfor %}
</div>

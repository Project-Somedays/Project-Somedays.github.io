---
title: "Noise-Driven Armatures & Narrow-Light Godrays (Blender Speriments)"
excerpt: "Quick hour-long test pairing noise-driven bones with narrow area lights for clearer volumetric godrays."
last_modified_at: 2025-04-19T13:00
header:
  teaser: /assets/images/blender-biz/2025-04-18-ik-godrays/teaser.png
  image: /assets/images/blender-biz/2025-04-18-ik-godrays/banner.png
tags: ["blender-biz", "rigging", "lighting"]
toc: true
---

# Final Result - Video
<!-- [![Watch the video](https://img.youtube.com/vi/4eS8dGd9_TI/maxresdefault.jpg)](https://youtu.be/4eS8dGd9_TI) -->

# Summary

| Biz             | Biz Biz                               |
|:--------           | :---------                                |
| Author          | Project Somedays                      |
| Title           | Blender Speriments - Noise Bones and Godrays |
| 📅 Started      | 2025-04-19  |
| 📅 Completed    | 2025-04-19  |
| 🕒 Taken        | ~1hr                                  |
| 🤯 Concept      | Playing with armatures and noise to get subtle movement |
| 🔎 Focus        | Rigging and godrays        |
| 🖥️Rig Deets     | 24GB RAM, 13th Gen Core i9, NVIDIA GeForce GTX 1080 |

## 🎓Lessons Learned🎓
- Edit Mode > Select > Select Random and then CTRL + to make the selection more blobby
- God rays: the narrower the area light, the clearer the godrays
- I need to work harder at understanding weight painting 😅

## Resources:
- This exellent Godray tutorial by [Grant Abbitt](https://www.youtube.com/@grabbitt)

<iframe width="560" height="315" src="https://www.youtube.com/embed/HjBOiSqrejY?si=9iC8EmpzE-8UxLzf" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Stretch Goals/Extension Ideas
- [ ] Cool background?
- [ ] Use bendy bones?

## TODO:
- [x] Find model
- [x] Rig
- [x] Light

# 🪵Dev Log🪵

## 2025-04-19 Gathering Assets and Blocking 🕒1hr
- Found a tree model
- Rigged it
- Went through all its bones and added noise to the wxyz quaternion channels
- Made my volume scatter cube
- Experimented with various lighting setups
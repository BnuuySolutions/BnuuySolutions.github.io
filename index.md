---
layout: default
title: "Bnuuy Solutions"
description: "\"High-quality\" software for the masses."
---

# Welcome to our new website!
We're still working on it, but for now, feel free to check our software we develop and our blog posts.

# Software
- Iris Driver for Oculus Rift (coming soon)
- Ignition (coming soon)
- [PlayStation VR2 Toolkit](https://github.com/BnuuySolutions/PSVR2Toolkit)
- [SetGfxMode](https://github.com/BnuuySolutions/SetGfxMode)
- [ReLinked VR](https://rlvr.app/)
- [RiftTool](https://github.com/BnuuySolutions/RiftTool)
- [Oculus Killer (discontinued)](https://github.com/BnuuySolutions/OculusKiller)

## Blog Posts

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url }}) — {{ post.date | date: "%b %d, %Y" }}
{% endfor %}

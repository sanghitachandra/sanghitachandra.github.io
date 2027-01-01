---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research' | relative_url }}" class="chip">Solar physics</a>
<a href="{{ '/research' | relative_url }}" class="chip">Solar atmosphere</a>
<a href="{{ '/research' | relative_url }}" class="chip">Radiative Transfer</a>
<a href="{{ '/research' | relative_url }}" class="chip">Magnetohydrodynamics</a>
<a href="{{ '/research' | relative_url }}" class="chip">Spicules</a>
<a href="{{ '/research' | relative_url }}" class="chip">Solar dynamo</a>
</div>

## About me

I am a solar physicist currently working as a postdoctoral researcher at the Max Planck Institute for Solar System Research (MPS) in Germany, where I completed my PhD in July 2026. I enjoy combining numerical simulations with high-resolution observations of the Sun to explore the intricate dynamics of its atmosphere, particularly the chromosphere. Beyond research, I enjoy hiking and exploring new places, listening to music, practising Indian classical dance, reading, solving Sudoku puzzles, and playing sports.


{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

## About my research

My research focuses on understanding the dynamics and evolution of the Sun's atmosphere, particularly the fine-scale structures that shape its complex behaviour. I use realistic radiative magnetohydrodynamic (rMHD) simulations, alongside high-resolution observations, to investigate how these structures form, evolve, and transport energy through the solar atmosphere. In particular, I study spicules, dynamic, jet-like features in the chromosphere, to understand their role in heating the upper atmosphere and contributing to the solar corona. Through my work, I aim to understand the physical processes behind these small-scale features and understand how they fit into the bigger picture of solar atmospheric dynamics and heating.

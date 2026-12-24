---
layout: post
order: 1
title: "TerraTrek stair-climbing robot"
period: "ME 370 · Fall 2026"
description: "Compact four-legged stair-climbing robot driven by a single motor within an 18 × 18 × 24 cm design envelope."
skills: ["Dynamic force analysis","Mechanism design","Motor testing","Prototyping"]
cover: /assets/projects/project-02.jpg
cover_alt: "Physical TerraTrek prototype"
---

## Design challenge
How do you get four legs up a stair with one motor and only 18 × 18 × 24 cm of space?

## Sizing the drivetrain
I tested the motor at 9 V and 12 V and compared gear reductions from 8:1 to 16:1. Using a 500 g design mass and a 90 mm crank, I calculated how the torque demand changed through a step.

<figure><a href="{{ '/assets/projects/project-03.png' | relative_url }}"><img src="{{ '/assets/projects/project-03.png' | relative_url }}" alt="CAD assembly of TerraTrek" loading="lazy"></a><figcaption>CAD model of the team robot. A shared shaft drives both sides.</figcaption></figure>

## Motion and dynamic force analysis
<figure><a href="{{ '/assets/projects/project-04.png' | relative_url }}"><img src="{{ '/assets/projects/project-04.png' | relative_url }}" alt="Four-bar linkage at crank angles of 30, 150 and 270 degrees" loading="lazy"></a><figcaption>Three crank positions from the four-bar model. The dashed line traces the foot relative to the chassis over one revolution.</figcaption></figure>

## Prototype and my role
I contributed to CAD design, dynamic force analysis, mechanism development, and prototype assembly. I evaluated the torque requirements throughout the stepping cycle and helped integrate the drivetrain and leg mechanisms into a compact assembly. I also participated in design ideation, prototype testing, and final technical report writing.

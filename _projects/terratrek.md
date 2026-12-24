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
TerraTrek was developed to climb stairs using a single DC motor within an 18 × 18 × 24 cm envelope. The central challenge was balancing torque, stability, and packaging while coordinating four legs mechanically. A secondary agricultural function was designed to dispense seeds in coordination with the stepping motion.

## Sizing the drivetrain
Our team selected a four-legged mechanism driven by a compound gear transmission. Cross-chassis shafts distributed power to the leg cranks, allowing the legs to move together without separate actuators. The compact arrangement also had to accommodate the motor, battery supply, and printed structural components.

I tested the motor at 9 V and 12 V and compared gear reductions from 8:1 to 16:1. The torque-speed relationship provided a basis for balancing available output torque against climbing speed. A 500 g design mass and 90 mm crank were used as analytical assumptions.

<figure><a href="{{ '/assets/projects/project-03.png' | relative_url }}"><img src="{{ '/assets/projects/project-03.png' | relative_url }}" alt="CAD assembly of TerraTrek" loading="lazy"></a><figcaption>CAD model of the team robot. A shared shaft drives both sides.</figcaption></figure>

## Motion and dynamic force analysis
I used position, velocity, and acceleration relationships to characterize the linkage motion throughout a complete crank revolution. Dynamic force analysis combined external loading and inertial effects to estimate the required driving torque at different crank positions. A speed sweep helped assess how increasing operating speed affected inertial torque demand and drivetrain feasibility.

<figure><a href="{{ '/assets/projects/project-04.png' | relative_url }}"><img src="{{ '/assets/projects/project-04.png' | relative_url }}" alt="Four-bar linkage at crank angles of 30, 150 and 270 degrees" loading="lazy"></a><figcaption>Three crank positions from the four-bar model. The dashed line traces the foot relative to the chassis over one revolution.</figcaption></figure>

## Prototype and my role
I contributed to CAD design, mechanism development, dynamic force analysis, and physical assembly. My primary analytical contribution was evaluating torque requirements throughout the stepping cycle and relating those results to motor performance and gear reduction. I also assisted with mechanical integration, concept generation, prototype evaluation, and final technical documentation.

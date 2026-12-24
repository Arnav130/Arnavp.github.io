---
layout: post
order: 2
title: "Aircraft landing gear"
period: "UIUC SAE Aero · December 2026"
description: "Trailing-arm landing gear design and static structural analysis for a lightweight competition aircraft concept."
skills: ["SolidWorks","ANSYS Mechanical","Structural analysis","Design iteration"]
cover: /assets/projects/project-06.png
cover_alt: "Full V2 CAD assembly with wheels and crossbeam mount"
---

## Design requirements
The gear needed 50 mm of wheel travel while keeping the loads on a lightweight wood truss manageable. The crossbeam connects both wheel units to the fuselage mount.

## Tracing the load
For a 13.6 kg aircraft concept, I modeled a trailing arm with the wheel offset from the mount. I applied a 700 N static load at the axle in a nine-body ANSYS model with the shock locked. Peak stress occurred at the fixed brace end.

<figure><a href="{{ '/assets/projects/project-09.webp' | relative_url }}"><img src="{{ '/assets/projects/project-09.webp' | relative_url }}" alt="Original V2 ANSYS stress plot" loading="lazy"></a><figcaption>Original V2 static stress study. The fixed support may exaggerate the 1,172 MPa peak; this is not a validated service stress.</figcaption></figure>

## Putting material at the mount
The revised hollow brace tapers from 24 × 28 mm at the root to the original 14 × 16 mm upright interface. That gives 4.31 times the original root section modulus about X for an estimated 10.5 g extra per side.

<figure><a href="{{ '/assets/projects/project-07.png' | relative_url }}"><img src="{{ '/assets/projects/project-07.png' | relative_url }}" alt="V2 brace CAD" loading="lazy"></a><figcaption>Original V2 brace.</figcaption></figure>
<figure><a href="{{ '/assets/projects/project-08.png' | relative_url }}"><img src="{{ '/assets/projects/project-08.png' | relative_url }}" alt="V3 tapered brace CAD" loading="lazy"></a><figcaption>Redesigned V3 tapered brace.</figcaption></figure>
The wider mount and revised brace still need verification; V3 has yet to be simulated.

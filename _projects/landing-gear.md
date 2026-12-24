---
layout: post
order: 2
title: "Aircraft landing gear"
period: "UIUC SAE Aero · December 2026"
description: "Trailing-arm landing gear design and static structural analysis for a lightweight competition aircraft concept."
skills: ["SolidWorks","ANSYS Mechanical","Structural analysis","Design iteration"]
cover: /assets/projects/landing-gear-full-assembly.webp
cover_alt: "Full SolidWorks landing gear assembly showing both wheels, trailing arms, shocks and mounting crossbeam"
---

## Design requirements
The objective was to develop a lightweight landing gear assembly for a 13.6 kg competition aircraft concept, accommodating 50 mm of wheel travel while transferring landing loads into a wooden truss fuselage. The design balanced structural stiffness, mass, suspension geometry, and packaging. A trailing-arm configuration provided a defined load path from the wheel axle through the suspension and crossbeam to the aircraft mount.

<figure><a href="{{ '/assets/projects/landing-gear-assembly.webp' | relative_url }}"><img src="{{ '/assets/projects/landing-gear-assembly.webp' | relative_url }}" alt="SolidWorks close-up of the V2 trailing arm, shock absorber and wheel axle" loading="lazy"></a><figcaption>With the wheel removed, the V2 assembly shows how the shock connects the trailing arm to the upper mount.</figcaption></figure>

## Tracing the load
I modeled the assembly in SolidWorks and imported it into ANSYS Mechanical to investigate structural behavior. The wheel offset creates a bending moment that must be carried by the brace and mounting structure. To examine this load path, I applied a 700 N static axle load to a nine-body model with the shock locked.

The V2 study identified a stress concentration near the fixed brace end. The peak of 1,172 MPa was treated as an indication of a critical region rather than a validated operating stress, because the idealized support can amplify local stresses.

<figure><a href="{{ '/assets/projects/project-09.webp' | relative_url }}"><img src="{{ '/assets/projects/project-09.webp' | relative_url }}" alt="Original V2 ANSYS stress plot" loading="lazy"></a><figcaption>Original V2 static stress study. The fixed support may exaggerate the 1,172 MPa peak; this is not a validated service stress.</figcaption></figure>

## Putting material at the mount
The redesign concentrated material near the highly loaded mount rather than uniformly increasing the brace thickness. The revised hollow brace tapers from 24 × 28 mm at the root to the original 14 × 16 mm upright interface, preserving the connection geometry. Section-property calculations indicated a 4.31-fold increase in root section modulus about X for an estimated mass penalty of only 10.5 g per side. This approach targeted bending resistance while limiting additional aircraft mass.

<figure><a href="{{ '/assets/projects/landing-gear-tapered-brace.webp' | relative_url }}"><img src="{{ '/assets/projects/landing-gear-tapered-brace.webp' | relative_url }}" alt="SolidWorks screenshot of the V3 landing gear with the tapered upper brace highlighted in orange" loading="lazy"></a><figcaption>The orange brace widens toward the aircraft mount and narrows where it meets the upright.</figcaption></figure>

## Material selection
Material selection was guided by the aircraft's weight budget, the bending loads at the mounting brace, and the need to manufacture and assemble the components reliably. Aluminum was considered for the brace because its low density and favorable stiffness-to-weight ratio make it suitable for lightweight structural components. The design comparison focused on increasing the section modulus through geometry rather than relying on a heavier material or uniformly thickening the part. The estimated brace mass increased from 16.3 g to 26.8 g per side while the root section modulus increased by a factor of 4.31. Final alloy and hardware specifications are not claimed here because they have not been confirmed.

## My contribution and outcome
I developed the CAD assembly, established the static structural model, interpreted the stress distribution, and revised the brace geometry using section-property calculations. The V3 redesign improved the calculated root section modulus while limiting the estimated increase in mass.

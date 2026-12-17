---
title: 'Coupled tectonics and surface processes'
weight: 45
#subtitle: ''
summary: Couples 3D geodynamic models with landscape evolution models to study how erosion, sediment transport and drainage networks interact with faulting. Applied to the domes and river networks of metamorphic core complexes.
authors:
- admin
- jykeum
tags:
- surface processes
- landscape evolution
- metamorphic core complex
- DES3D
- goSPL
- ASPECT
- FastScape
categories:
- research
- long-term tectonic modeling

date: ""
lastmod: "2026-12-17"
featured: true
draft: false

# Optional external URL for project (replaces project detail page).
external_link: ""

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Placement options: 1 = Full column width, 2 = Out-set, 3 = Screen-width
# Focal point options: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight
image:
  placement: 1
  caption: Topography of a coupled tectonic and landscape evolution model after 1 Myr of extension above a sinusoidal detachment. A chain of footwall domes forms, and rivers carve corrugations parallel to the extension direction.
  focal_point: ""
  preview_only: false

links:
  - icon: book
    icon_pack: fas
    name: DynEarthSol v2.0 preprint
    url: https://doi.org/10.5194/egusphere-2026-2922
  - icon: graduation-cap
    icon_pack: fas
    name: DES3D–goSPL tutorial
    url: https://geoflac.github.io/DynEarthSol/docs/tutorial/couplinggospl
  - icon: github
    icon_pack: fab
    name: gospl_extensions
    url: https://github.com/GeoFLAC/gospl_extensions
url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
# slides: example
slides: ""
---

Tectonic deformation builds topography, and erosion and sediment transport reshape it. Moving mass across the surface also changes the loads that drive faulting. To study this feedback in three dimensions, we couple geodynamic models of the crust and lithosphere with landscape evolution models of river incision, hillslope diffusion and deposition.

## Inherited detachments and rivers shape metamorphic core complexes

Metamorphic core complexes are domes of mid-to-lower crustal rock exhumed along large-offset, low-angle detachment faults. Some form periodic chains along the strike of the detachment, as in the Woodlark Rift of Papua New Guinea and the Cyclades of the Aegean Sea. Their domes can be elongated either parallel or perpendicular to the extension direction. Two-dimensional models cannot explain this variety.

Led by [Jaeyoon Keum](/authors/jykeum/), we built fully coupled 3D models of core complex formation with the geodynamic code ASPECT and the landscape evolution code FastScape ([coupling documentation](https://jaykeum.github.io/aspect-fastscape-coupling/docs/)). In these models, a brittle layer over a ductile layer is extended at 1.5 cm/yr above a 45°-dipping weak zone. The weak zone undulates along strike, either as an isolated Gaussian bump or as a periodic sinusoid, to represent an inherited structure.

{{< figure src="model-setup.jpg" title="Model setup: a 3D tectonic model of brittle and ductile layers coupled to a 2D surface-process model. The initial fault has either a Gaussian or a sinusoidal shape along strike." >}}

The footwall domes follow the inherited fault geometry closely:

- A **Gaussian** fault surface produces one prominent dome on an otherwise cylindrical fault. A **sinusoidal** fault surface produces a periodic chain of domes.
- A larger undulation amplitude elongates the domes parallel to the extension direction. A thicker brittle layer enlarges the domes in all dimensions and sets their size along the extension direction.
- Rivers incise along the steepest slopes and carve **extension-parallel ridges and valleys** on the exhuming footwall, as in the drainage networks of natural core complexes.

{{< figure src="core-complex-evolution.jpg" title="Evolution of core complexes above Gaussian (left) and sinusoidal (right) detachments at 0.33, 0.66 and 1 Myr. Each panel shows surface topography (top) and accumulated plastic strain (bottom)." >}}

So structural inheritance can explain periodic dome chains, lateral changes in dome elongation, and extension-parallel drainage. To interpret core complex architecture, tectonic and surface processes should be considered together. A manuscript on this work by Keum, Choi and So is in review.

## Coupling DES3D with goSPL

We also coupled our own code, [DES3D](/project/des3d/), with the landscape evolution model [goSPL](https://gospl.readthedocs.io/) (Global Scalable Paleo Landscape Evolution). DES3D already models hillslope diffusion. The coupling adds river incision, sediment transport and marine deposition, while DES3D's mechanical solver replaces goSPL's simplified tectonic forcing. The coupling is part of [DynEarthSol v2.0](https://doi.org/10.5194/egusphere-2026-2922) (Shyu et al., 2026, EGUsphere preprint).

The two codes exchange data on separate surface meshes through [gospl_extensions](https://github.com/GeoFLAC/gospl_extensions):

1. DES3D sends goSPL the surface velocity averaged since the last exchange. Averaging filters out inertial oscillations in the explicit solver.
2. goSPL advects its surface, applies river incision and hillslope diffusion, and returns only the elevation change from erosion and deposition. DES3D has already moved the surface for tectonic uplift.
3. DES3D adds that change to its surface. goSPL keeps its own topography and drainage network when DES3D remeshes.

The exchange can happen every N DES3D steps or at a fixed interval of model time. goSPL's mesh extends past the DES3D domain to avoid artifacts at the edges.

{{< figure src="des-gospl-comparison.jpg" title="Extension above a Gaussian weak zone: plastic strain in standalone DES3D (left) and DES3D coupled with goSPL (middle), and topography with flow accumulation in goSPL (right), at 0.12, 0.24, 0.36 and 0.48 Myr." >}}

The reference example reproduces the ASPECT–FastScape setup above, so results from the two code pairs can be compared. The [tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/couplinggospl) walks through running it and varying the erodibility, resolution and extension direction.

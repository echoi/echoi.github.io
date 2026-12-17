---
title: 'Geodynamic code development'
weight: 40
#subtitle: ''
summary: Aims to improve DES3D (Dynamic Earth Solver in 3D), an open-source geodynamic modeling code by extending the code's functionality and accelerating its performance.
authors:
- admin
# - icon: people
#   icon_pack: fab
#   name: GeoFLAC developers
#   url: https://github.com/orgs/GeoFLAC/people
tags:
- DES3D
- High-Performance Computing
- GPU
- Non-linear rheologies
- rate-and-state friction
- Adaptive Mesh Refinement
- Poromechanics
- Anisotropy
categories:
- research, geodynamic code development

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
  caption: Three-dimensional model for core complex formation created with DES3D. Accelerated on NVidia V100 graphics card.
  focal_point: ""
  preview_only: false
  
links:
  - icon: github
    icon_pack: fab
    name: GeoFLAC GitHub Organization
    url: https://github.com/GeoFLAC/
  - icon: book
    icon_pack: fas
    name: DynEarthSol manual
    url: https://geoflac.github.io/DynEarthSol/docs/intro
  - icon: graduation-cap
    icon_pack: fas
    name: Tutorials
    url: https://geoflac.github.io/DynEarthSol/docs/category/tutorial
  - icon: check-circle
    icon_pack: fas
    name: Benchmarks
    url: https://geoflac.github.io/DynEarthSol/docs/benchmarks
  - icon: code-branch
    icon_pack: fas
    name: Laghost
    url: https://github.com/GeoFLAC/Laghost/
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

The main goal of this project is to improve [DES3D (Dynamic Earth Solver in 3D)](https://github.com/GeoFLAC/DynEarthSol), an open-source geodynamic modeling code, by extending the physical processes it can model and increasing its speed. DES3D, also called DynEarthSol, is an explicit Lagrangian finite element code for deforming rock in 2D and 3D. It solves momentum balance and heat transfer for elastic, viscoelastic and elasto-visco-plastic materials on unstructured triangular and tetrahedral meshes, which it rebuilds as they distort. It was built for long-term deformation of the lithosphere and now also covers earthquake cycles, quasi-static equilibrium, groundwater flow and coupled surface processes.

The [online manual](https://geoflac.github.io/DynEarthSol/docs/intro) has step-by-step [tutorials](https://geoflac.github.io/DynEarthSol/docs/category/tutorial) and a set of [benchmarks](https://geoflac.github.io/DynEarthSol/docs/benchmarks) against analytical and independent solutions. The figures below are from them. Please cite [Shyu et al. (2026)](https://doi.org/10.5194/egusphere-2026-2922) for DynEarthSol v2.0 and [Choi et al. (2013)](https://doi.org/10.1002/jgrb.50148) for the original method.

## Performance

DES runs in parallel on CPUs with OpenMP threads, and with MPI ranks that each hold part of the mesh and can span several computers. On an 8-core computer, [a 3D test model](https://geoflac.github.io/DynEarthSol/docs/tutorial/parallel) ran a time step 5.2 times faster on 8 threads and 4.4 times faster on 8 MPI ranks. The results were bit-for-bit identical in every case. MPI makes it possible to use the cores and memory of several computers for larger models.
{{< figure src="parallel-speedup.png" title="Speedup of a time step against the number of CPU cores, for OpenMP threads, MPI ranks and mixtures of the two. From the [parallel tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/parallel)." >}}

DES also runs on NVIDIA GPUs, first through CUDA and now through OpenACC, and on several GPUs with MPI. One C++ source builds for both CPUs and GPUs. The CPU controls the run, while the compute-intensive kernels of each time step run on the GPU, such as the temperature, strain-rate, stress, force and velocity updates. With unified memory, the data stay on the GPU during the main loop, so little is copied between CPU and GPU. Remeshing is split between the two. The CPU builds the new mesh, and the GPU finds nearest neighbors and interpolates the fields onto the new mesh ([Shyu et al., 2026](https://doi.org/10.5194/egusphere-2026-2922)).
With the CUDA version, a three-dimensional model for core complex formation ran 40 to 60 times faster than on a 16-thread CPU. The speedup depends on the problem size, which tends to grow during a run because of mesh refinement.
In the benchmarks for DES v2.0, the baseline is a full 72-core NVIDIA Grace CPU, a high-end processor, not a typical workstation CPU. Against it, an NVIDIA H100 GPU ran whole models up to about 3.3 times faster and individual time steps up to about 4 times faster, with up to 5 million elements ([Shyu et al., 2026](https://doi.org/10.5194/egusphere-2026-2922)).
{{< figure src="/img/GPUacceleration.png" title="Core complex model and performance on GPU relative to CPU" >}}
[This video](https://youtu.be/zr-4HIg7_14) shows the code in action.

## Functionality

In addition to its core function to simulate large deformation in temperature-dependent elasto-visco-plastic material, we are adding other useful capabilities:

- **Long-term tectonics.** Strain-weakening plasticity, weak zones, markers and adaptive remeshing (with [MMG](https://geoflac.github.io/DynEarthSol/docs/tutorial/usingmmg)) keep faults sharp over large deformation. Tutorials cover [rifting and core complexes](https://geoflac.github.io/DynEarthSol/docs/tutorial/tectonics), [a lithospheric rift with a realistic geotherm](https://geoflac.github.io/DynEarthSol/docs/tutorial/lithospheric-rift) and [convergent wedges](https://geoflac.github.io/DynEarthSol/docs/tutorial/accretionary-wedge).
{{< figure src="core-complex-evolution.png" title="Core complex formation with MMG remeshing: plastic strain and strain rate at 26 to 99 kyr, surface topography, relief and fault dip. From the [rifting and subduction tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/tectonics)." >}}
- **Subduction phase changes** ported from [geoflac](https://github.com/GeoFLAC/geoflac): eclogitization, serpentinization of the mantle above subducted wet crust, chlorite-out dehydration and sediment metamorphism ([theory](https://geoflac.github.io/DynEarthSol/docs/theory/markers-phase-changes)).
{{< figure src="subduction-evolution.png" title="Subduction with phase changes over 5 Myr: materials with serpentinite and eclogite (left) and viscosity with isotherms (right)." >}}
- **Initial conditions from the [Geodynamic World Builder](https://geodynamicworldbuilder.github.io/)**: temperature, material and fault weak zones from the same world file that ASPECT reads ([tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/gwb)).
- **Rate-and-state friction** by [Tong and Lavier (Nature Comm., 2018)](https://dx.doi.org/10.1038/s41467-018-06390-z), applied in finite-width shear zones. With global velocity scaling, one model can follow slow loading, rapid slip and recovery over an entire earthquake cycle and its repetition. Slip rate can be measured from the strain-rate invariant, and the state evolution is controlled through the timestep. See the [theory](https://geoflac.github.io/DynEarthSol/docs/theory/rate-state-friction), tutorials on [creep or earthquakes](https://geoflac.github.io/DynEarthSol/docs/tutorial/rsf-earthquake-cycles) and [slip events in a shear band](https://geoflac.github.io/DynEarthSol/docs/tutorial/rate-state-friction), and benchmarks in [simple shear](https://geoflac.github.io/DynEarthSol/docs/benchmarks/rsf-simple-shear) and [shear-band localization](https://geoflac.github.io/DynEarthSol/docs/benchmarks/shear-band-localization).
{{< figure src="rsf-cycles-history.png" title="A thousand years of slip speed, shear stress, friction and state on a fault: velocity strengthening creeps, while velocity weakening produces repeated earthquakes. From the [earthquake-cycle tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/rsf-earthquake-cycles)." >}}
- **Pseudo-transient method**, an efficient extension of [Cundall's damping scheme for dynamic relaxation](https://geoflac.github.io/DynEarthSol/docs/theory/dynamicrelaxation). It iterates to mechanical equilibrium within each physical time step ([theory](https://geoflac.github.io/DynEarthSol/docs/theory/pt); tutorials on [elastic loading](https://geoflac.github.io/DynEarthSol/docs/tutorial/pt-elastic) and [Maxwell creep](https://geoflac.github.io/DynEarthSol/docs/tutorial/pt-maxwell)).
- **Poromechanics and groundwater flow.** Biot poroelasticity couples Darcy flow to deformation, with wells and pressure or flux boundary conditions. Partly saturated (Richards) flow acts on effective stress through Bishop's coefficient, using van Genuchten–Mualem, Brooks–Corey or Gardner retention laws. Groundwater also carries heat: the code includes heat advection by Darcy flux, thermal pressurization and shear heating. Porosity and permeability (Kozeny–Carman or power law) evolve with compaction and dilation. Hydraulic subcycling lets the mechanics take longer steps. See the [theory](https://geoflac.github.io/DynEarthSol/docs/theory/poromechanics) and [more than 35 benchmarks](https://geoflac.github.io/DynEarthSol/docs/benchmarks/poromechanics): consolidation (Terzaghi, Mandel, Cryer), pumping (Theis, Hantush–Jacob), injection (Rudnicki), unsaturated infiltration, and hydrothermal convection (Elder, Horton–Rogers–Lapwood). Tutorials apply it to [consolidation](https://geoflac.github.io/DynEarthSol/docs/tutorial/consolidation), [embankment stability](https://geoflac.github.io/DynEarthSol/docs/tutorial/groundwater-slopes/embankment), [rapid drawdown](https://geoflac.github.io/DynEarthSol/docs/tutorial/groundwater-slopes/drawdown), slides triggered by [pore pressure](https://geoflac.github.io/DynEarthSol/docs/tutorial/groundwater-slopes/slope) and [rainfall](https://geoflac.github.io/DynEarthSol/docs/tutorial/groundwater-slopes/rainfall), and [land subsidence from seasonal pumping](https://geoflac.github.io/DynEarthSol/docs/tutorial/groundwater-slopes/regional).
{{< figure src="mandel-benchmark.png" title="Mandel consolidation under a rigid plate: pore-pressure histories and profiles from DES match the analytical solution, and the error decreases with the time step. From the [Mandel benchmark](https://geoflac.github.io/DynEarthSol/docs/benchmarks/poromechanics/poroelastic-consolidation/mandel)." >}}
- **Anisotropic materials**: transversely isotropic elasticity and Maxwell viscosity about a symmetry axis set for each material, plus anisotropic permeability and thermal conductivity. This lets models use stiffness from VTI seismic models ([user guide](https://geoflac.github.io/DynEarthSol/docs/user-guide/anisotropy)).
- **Prescribed earthquake slip** as an eigenstrain in a thin band of elements. A source can be a single fault patch, a patch sized from magnitude and mechanism, or a USGS/SRCMOD finite-fault model ([theory](https://geoflac.github.io/DynEarthSol/docs/theory/prescribed-slip), [user guide](https://geoflac.github.io/DynEarthSol/docs/user-guide/prescribed-slip)). Benchmarks compare it with [Okada's solution](https://geoflac.github.io/DynEarthSol/docs/benchmarks/prescribed-slip-okada) and PyLith, [layered crust](https://geoflac.github.io/DynEarthSol/docs/benchmarks/prescribed-slip-layered) and [viscoelastic relaxation](https://geoflac.github.io/DynEarthSol/docs/benchmarks/prescribed-slip-maxwell).
{{< figure src="okada-benchmark.png" title="Surface displacement from prescribed strike slip and thrust on a buried fault: Okada's solution, DES on a 1 km mesh, and their difference (about 2%). From the [Okada benchmark](https://geoflac.github.io/DynEarthSol/docs/benchmarks/prescribed-slip-okada)." >}}
- **Conservative remeshing**: material volumes are carried across the remesh with interface reconstruction (LVIRA). Scalar fields, sensible heat and pore-fluid content are conserved, and contacts stay sharp over long deformation histories ([theory](https://geoflac.github.io/DynEarthSol/docs/theory/remeshing)).
- **Boundary conditions by component**: velocity, traction or free conditions for each component, in a frame attached to each side of the domain ([user guide](https://geoflac.github.io/DynEarthSol/docs/usage/boundaryconditions)).
- **Coupling with surface processes**: two-way coupling with the landscape evolution model goSPL adds river incision, sediment transport and deposition ([tutorial](https://geoflac.github.io/DynEarthSol/docs/tutorial/couplinggospl); see also [Coupled tectonics and surface processes](/project/surface-processes/)).
- **Structured meshing** that will complement the default unstructured meshing with P1 elements and provide convenience in some types of models
- **Laghost: Migration of code base to MFEM**. MFEM is an arbitrary-order finite element library for extreme-scale parallel computation. [Laghost](https://github.com/GeoFLAC/Laghost/) is an effort to build DES's main algorithm on MFEM.

## Benchmarks

Every [benchmark](https://geoflac.github.io/DynEarthSol/docs/benchmarks) runs DES on a problem with a known answer and reports how close DES comes and where the comparison stops. Each one links to its input files. Besides the poromechanics, rate-and-state and prescribed-slip benchmarks above, they include an [elastoplastic oedometer test](https://geoflac.github.io/DynEarthSol/docs/benchmarks/oedometer), [Maxwell stress build-up](https://geoflac.github.io/DynEarthSol/docs/benchmarks/maxwell-relaxation), the [Kirsch](https://geoflac.github.io/DynEarthSol/docs/benchmarks/mechanics/kirsch) and [Salençon](https://geoflac.github.io/DynEarthSol/docs/benchmarks/mechanics/salencon) solutions for openings, and [half-space cooling](https://geoflac.github.io/DynEarthSol/docs/benchmarks/half-space-cooling). Regression tests compare every field with stored results to catch unintended changes.

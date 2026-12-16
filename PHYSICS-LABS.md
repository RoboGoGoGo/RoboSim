# Awesome Physics Simulation Labs and Companies

A curated collection of **research labs, startups, industry teams and established
companies developing physics simulation**. Coverage includes fluids, solids,
deformable materials, molecular dynamics, weather, medical simulation, graphics,
engineering design and learned physical models, as well as robotics.

**33 organizations and research programs.** Initial primary-source review:
**2026-12-14**. This is a starting collection, organized alphabetically within
each section. Organization counts include named programs within larger
institutions; they are not counts of independent companies or physics engines.

[Robot simulation tools](README.md) ·
[Robotics labs and startups](https://github.com/RoboGoGoGo/RoboLabs) ·
[RoboGoGoGo simulation resources](https://robogogogo.com/resource/robosim/)

## Contents

- [University research groups](#university-research-groups) — 8
- [Public research institutes and programs](#public-research-institutes-and-programs) — 4
- [Industry simulation teams](#industry-simulation-teams) — 3
- [Simulation and physics AI companies](#simulation-and-physics-ai-companies) — 13
- [Established engineering simulation vendors](#established-engineering-simulation-vendors) — 5
- [Explore by topic](#explore-by-topic)
- [Reading the collection](#reading-the-collection)
- [Source review notes](#source-review-notes)
- [Contributing](#contributing) · [License](#license)

## University research groups

| Organization · official site | Institution | Physics and methods | Primary source |
|---|---|---|---|
| [Cambridge Computational Modelling Group](https://como.ceb.cam.ac.uk/) | University of Cambridge | Multiphase fluids, particle populations and stochastic algorithms coupled to CFD for industrial processes. | [CFD research overview](https://como.ceb.cam.ac.uk/research/cfd/) |
| [ETH Zurich Computer Graphics Laboratory](https://cgl.ethz.ch/) | ETH Zurich | Fluid and deformable simulation, reduced models, learned flow reconstruction and controllable physical animation. | [Simulation and Animation overview](https://cgl.ethz.ch/research/sim_anim/) |
| [ISTA Wojtan Group](https://ista.ac.at/en/research/wojtan-group/) | Institute of Science and Technology Austria | Numerical and geometric methods for fluid and solid dynamics, physical animation and reuse of simulation data. | [Group and project overview](https://ista.ac.at/en/research/wojtan-group/) |
| [MIT Computational Design and Fabrication Group](https://cdfg.mit.edu/) | MIT CSAIL | Physical design, materials and machines; neural physics surrogates and computational representations for design. | [Research overview](https://cdfg.mit.edu/) |
| [MIT Julia Lab](https://julia.mit.edu/) | Massachusetts Institute of Technology | Scientific machine learning, numerical methods and composable scientific computing, including finite-element solves and thermal systems. | [Lab research and project overview](https://julia.mit.edu/) |
| [RWTH Aachen Computer Animation Group](https://www.animation.rwth-aachen.de/) | RWTH Aachen University | Rigid bodies, deformable solids, fluids, collision handling, cutting and fracture; engineering, medical and graphics applications. | [Official overview excerpt](https://www.animation.rwth-aachen.de/) |
| [Stanford — Ron Fedkiw's research group](https://physbam.stanford.edu/) | Stanford University | Computational physics and physical simulation combined with machine learning; cloth, facial muscles and related graphics systems. | [Research and publication overview](https://physbam.stanford.edu/) |
| [UCLA Artificial Intelligence and Visual Computing Lab](https://www.math.ucla.edu/~cffjiang/) | University of California, Los Angeles | Contact, deformation, fracture and granular dynamics; material point methods, differentiable simulation and physical representations. | [Director's institutional research overview](https://www.math.ucla.edu/~cffjiang/) |

## Public research institutes and programs

| Organization · official source | Organization type | Physics and methods | Example program or resource |
|---|---|---|---|
| [ECMWF research](https://www.ecmwf.int/en/research) | Intergovernmental forecasting and research centre | Numerical weather prediction, coupled atmosphere/ocean/land models, data assimilation and ensemble uncertainty. | [Research and modelling overview](https://www.ecmwf.int/en/research) |
| [Inria MIMESIS](https://mimesis.inria.fr/research/) | Public research team | Interactive biomechanics, deformable organ models, tool/tissue contact and scientific machine learning for medical simulation. | [Research and software excerpt](https://mimesis.inria.fr/research/), including SOFA and related frameworks |
| [LLNL — MFEM research and development](https://computing.llnl.gov/projects/mfem-scalable-finite-element-discretization-library) | National laboratory program | High-order finite elements and scalable PDE discretization for elasticity, flow, electromagnetics and other physics. | [MFEM program overview](https://computing.llnl.gov/projects/mfem-scalable-finite-element-discretization-library) |
| [Sandia — LAMMPS and computational physical simulation](https://www.sandia.gov/ccr/software/lammps/) | National laboratory program | Molecular and particle simulation for materials, polymers, biomolecules and mesoscopic systems. LAMMPS is developed with a wider contributor community. | [Sandia LAMMPS overview](https://www.sandia.gov/ccr/software/lammps/) |

## Industry simulation teams

| Organization · official source | Parent / scope | Physics and methods | Example work |
|---|---|---|---|
| [Google DeepMind — learned physical simulators](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) | Google DeepMind research | Graph-network models trained on particle trajectories, with water, sand and other material datasets. | [Learning to Simulate research code and datasets](https://github.com/google-deepmind/deepmind-research/tree/master/learning_to_simulate) — a named 2020 research release |
| [NVIDIA — Warp simulation framework](https://github.com/NVIDIA/warp) | NVIDIA simulation software | Differentiable CPU/GPU kernels and physical simulation examples, including fluids, finite elements and particle systems. | [Warp framework overview and examples](https://github.com/NVIDIA/warp) |
| [Walt Disney Animation Studios — Simulation](https://www.disneyanimation.com/process/simulation/) | Animation production team | Physics-based cloth, hair, fur and muscle motion, with artist-controlled setups for animated characters. | [Simulation process overview](https://www.disneyanimation.com/process/simulation/) |

## Simulation and physics AI companies

This section includes startups, growing software companies and acquired teams.
The descriptions identify their simulation work; funding stage and independence
are not assumed. Access conditions below reflect the public pages reviewed.

| Organization · official site | Physics / application | Approach and offering | Primary source and access notes |
|---|---|---|---|
| [BeyondMath](https://beyondmath.com/about) | Engineering design across physical systems | Learned physics models and generative design workflows. | [Company overview](https://beyondmath.com/about); linked product service. Generalization and speed remain publisher claims. |
| [Emmi AI](https://www.emmi.ai/) | Industrial physical simulation | Framework, engineering datasets and models for training, fine-tuning and deploying physics AI. | [Product and company overview](https://www.emmi.ai/); its May 2026 announcement says the team is joining Mistral AI. |
| [Flexcompute](https://flexcompute.com/) | Fluids, electromagnetics and photonics | GPU-native simulation products, including Flow and Tidy3D, plus engineering automation. | [Product overview](https://flexcompute.com/); commercial product and documentation routes. |
| [JuliaHub](https://juliahub.com/) | Physical systems modelling and scientific computing | Dyad equation-based modelling and simulation workflows, alongside cloud technical computing. | [Product overview](https://juliahub.com/); commercial products built around a wider Julia ecosystem. |
| [Latent Technology](https://www.latent-technology.com/) | Games and interactive virtual characters | Physics-driven rigs and learned animation that respond to environmental interaction. | [Technology overview](https://www.latent-technology.com/); page offers a closed-beta request. |
| [Luminary](https://luminary.ai/) | Industrial engineering and physics AI | Simulation and learned physical models connected to engineering data and deployment workflows. | [Platform overview](https://luminary.ai/); formerly presented as Luminary Cloud, whose homepage redirects here. |
| [Navier AI](https://www.navier.ai/) | Hardware design and engineering analysis | Prism combines design, simulation and code workflows through engineering agents. | [Product and engagement overview](https://www.navier.ai/); product access and engineering services. |
| [Neural Concept](https://www.neuralconcept.com/) | Geometry, physical performance and engineering design | Physics prediction, design comparison and optimization integrated with existing solvers and engineering tools. | [Platform overview](https://www.neuralconcept.com/platform); commercial deployment. |
| [Persim Labs](https://persimlabs.ai/) | Hand contact and robot manipulation | Human2Sim turns video into a scene, a starting motion and a reward for practice. The team uses real trials to calibrate the simulation, then updates the controller in simulation. | [Human2Sim and transfer experiments](https://persimlabs.ai/blog/announcement/#human2sim) · Research preview with a model waitlist. |
| [PhysicsX](https://www.physicsx.ai/) | Aerospace, vehicles, electronics, process and energy systems | Platform connecting simulation, physics AI, data and engineering applications. | [Platform and industry overview](https://www.physicsx.ai/); commercial offering. |
| [Quanscient](https://quanscient.com/) | Coupled engineering multiphysics | Cloud numerical solver, Python workflows and learned surrogates for design exploration. | [Allsolve and MultiphysicsAI overview](https://quanscient.com/); commercial service. |
| [SimScale](https://www.simscale.com/) | Fluids, structures, thermal systems and electromagnetics | Cloud engineering simulation, physics AI and workflow integration. | [Physics and platform overview](https://www.simscale.com/); account, project and plan conditions apply. |
| [Vsim](https://www.vsimrobotics.ai/) | Robotic learning and simulated physical interaction | Simulation and learning software, with internal physical models as a stated research direction. | [Current company overview](https://www.vsimrobotics.ai/) and [simulation overview excerpt](https://v-sim.co.uk/); public positioning does not establish a downloadable engine. |

## Established engineering simulation vendors

| Organization / product family · official source | Domain | Simulation role | Primary source and access notes |
|---|---|---|---|
| [Ansys / Synopsys](https://ansys.synopsys.com/) | Fluids, structures, optics and electronics | Numerical engineering simulation and analysis across multiple product families. | [Current product overview](https://ansys.synopsys.com/); commercial suite. The Ansys homepage redirects to the Synopsys domain. |
| [COMSOL](https://www.comsol.com/comsol-multiphysics) | Coupled multiphysics | Numerical modelling, simulation applications and model management, with discipline-specific modules. | [COMSOL Multiphysics overview](https://www.comsol.com/comsol-multiphysics); commercial suite and add-on products. |
| [Dassault Systèmes — SIMULIA](https://www.3ds.com/products/simulia) | Structures, fluids, electromagnetics, multibody dynamics and acoustics | Engineering simulation product family and associated design/optimization workflows. | [Discipline and portfolio overview](https://www.3ds.com/products/simulia); commercial product and academic access routes. |
| [RoboDK](https://robodk.com/index) | Industrial robot workcells and manufacturing | Robot simulation and offline programming, CAD/CAM integration and program generation for robot controllers. | [Basic Guide](https://robodk.com/doc/en/Basic-Guide.html) and [proprietary software agreement](https://robodk.com/license-agreement), reviewed as official excerpts. Classed here as an engineering workflow product. |
| [Siemens — Simcenter](https://www.siemens.com/en-us/products/simcenter/) | Mechanical, fluids, thermal, electromagnetic and system simulation | Engineering simulation and physical-test tools linked to design and product data. | [Simulation and test overview](https://www.siemens.com/en-us/products/simcenter/); commercial product family. |

## Explore by topic

| Topic | Starting points in this collection |
|---|---|
| Fluids, turbulence and multiphase processes | Cambridge CoMo, ETH CGL, ISTA Wojtan, RWTH Aachen, Flexcompute, SimScale |
| Solids, deformation, contact and fracture | UCLA AIVC, RWTH Aachen, Stanford, LLNL MFEM, SIMULIA |
| Molecules, materials and particle systems | Sandia LAMMPS, MIT CDFG, MIT Julia Lab |
| Weather and coupled Earth systems | ECMWF |
| Medical and biomechanical simulation | Inria MIMESIS, ETH CGL, Stanford |
| Graphics, games, cloth and characters | Disney Animation, Latent Technology, ETH CGL, ISTA Wojtan |
| Learned physics and scientific machine learning | MIT CDFG, MIT Julia Lab, Google DeepMind, BeyondMath, Emmi AI, Luminary, Neural Concept, PhysicsX |
| Differentiable and GPU numerical methods | NVIDIA Warp, UCLA AIVC, Flexcompute, MIT Julia Lab |
| Electromagnetics and coupled engineering physics | Flexcompute, Quanscient, COMSOL, Ansys, SIMULIA, Simcenter |
| Robot manipulation and transfer to hardware | Persim Labs, Vsim, RoboDK |
| Engineering workflows and virtual commissioning | RoboDK, Navier AI, JuliaHub, Simcenter |

## Reading the collection

**Numerical simulation** solves a specified physical model with a numerical
method. **Learned simulation** predicts physical quantities or evolution from a
trained model. A **workflow product** connects geometry, solvers, data or program
generation. Many organizations combine these approaches; the columns describe
the reviewed work at that level.

For a useful comparison, record the physical domain, equations or training
distribution, geometry, boundary conditions, units, solver/model version,
hardware, runtime and error metric. Compare conservation, stability, convergence
and held-out cases where appropriate. Track physical validation separately from
agreement with a numerical training solver.

Graphics and interactive simulation can prioritize controllability and runtime;
engineering and scientific tasks can require different error tolerances,
uncertainty estimates and validation. For an offline-programming tool such as
RoboDK, review kinematics, collision checking and controller/program compatibility;
assess any required contact or force dynamics through specific documentation and
tests. Inclusion identifies relevant work, with no implied performance ranking.

## Source review notes

We checked the original 32 entries on **2026-12-14** and Persim Labs on
**2026-12-16**. An **overview** means the linked
primary-source page or repository description was read. **Excerpt** means an
indexed official passage was inspected where direct retrieval failed or returned
an access challenge. Review dates describe our inspection, not publication dates.

- RWTH Aachen, Inria MIMESIS and RoboDK descriptions use the official excerpts
  identified in their rows. Direct homepage/research retrieval was limited.
- ETH CGL's simulation research page was readable even though its homepage was
  unavailable during direct retrieval. Use the linked research page for scope.
- Google DeepMind's entry identifies a historical research release (2020), with
  its code and dataset routes. It does not establish present staffing or a
  maintained commercial product. Disney's source describes a production team.
- Emmi AI's own site reports joining Mistral AI. Luminary Cloud redirects to
  Luminary; Ansys redirects to a Synopsys domain. Each is counted once here.
- Persim Labs shows a simulated hand beside physical footage for a light bulb
  task. The [transfer section](https://persimlabs.ai/blog/announcement/#closing-loop)
  describes calibration between attempts. To evaluate the simulator itself,
  compare predicted and observed contact times and object motion on new trials.
  The preview provides no downloadable simulator or contact-error measurements.
  [Read the full feature on Persim Labs and its five piano trials](features/persim-labs-human2sim.md).
- Vsim is linked to its robotics/simulation company domains. Other products and
  services also use the name VSim; check the exact publisher.
- Product access notes are an overview, not an artifact license audit. Check
  terms for the chosen software, data, assets, models and service. Membership in
  this directory grants no rights to third-party materials.
- Descriptions summarize stated work. Marketing speedups, market leadership,
  funding, physical fidelity and broad generalization were not independently
  established by this source review.

## Contributing

Add organizations with a specific numerical, learned-physics or simulation
workflow contribution. Link an official research, product or project page and
record the inspection date and access limitations. Describe the physical domain
and approach; identify acquisitions, parent organizations and historical programs
when relevant. Keep each organization in one representative section and update
the counts and topic index together.

Future collection passes can expand electrochemistry, geophysics, plasma and
astrophysical simulation, and research groups across Asia, Africa, Latin America
and Oceania. Named entries should enter the main list after primary-source review.

## License

The original directory content is covered by this repository's [MIT
License](LICENSE). Linked research, software, datasets, models, assets and
commercial services retain their respective publishers' terms.

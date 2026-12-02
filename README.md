# Awesome Robot Simulation Environments

A curated directory of **robot simulators, physics engines, virtual task
environments and simulation resources**. It prioritizes open-source projects
and identifies important asset, runtime and model-license differences.

**42 projects and resources · source review: 2026-12-02.**

## Contents

- [Physics engines and simulation backends](#physics-engines-and-simulation-backends)
- [General robotics simulation platforms](#general-robotics-simulation-platforms)
- [Manipulation and multitask environments](#manipulation-and-multitask-environments)
- [Locomotion, whole-body control and learning frameworks](#locomotion-whole-body-control-and-learning-frameworks)
- [Indoor navigation and embodied interaction](#indoor-navigation-and-embodied-interaction)
- [Autonomous driving, aerial and marine robotics](#autonomous-driving-aerial-and-marine-robotics)
- [Soft-body and deformable-object simulation](#soft-body-and-deformable-object-simulation)
- [Robot models and procedural scene tools](#robot-models-and-procedural-scene-tools)
- [World models and predictive simulation tools](#world-models-and-predictive-simulation-tools)
- [Related simulators and benchmarks with custom licenses](#related-simulators-and-benchmarks-with-custom-licenses)
- [Choosing an environment](#choosing-an-environment)
- [Review notes](#review-notes) · [Contributing](#contributing) · [License](#license)

## Reading the list

A physics engine, a full simulator, a task suite and a scene/model collection
serve different roles. Projects can be stacked together; the entry count is not
a count of independent simulation engines. Entries are alphabetical within each
section. Project names link to official source repositories, and license names
link to the inspected upstream license files.

The license column describes the linked code or materials, not every dependency,
asset, dataset or checkpoint used with them. Public source and free downloads
alone do not establish unrestricted reuse. Projects with proprietary engine or custom research licenses are listed
separately, and world-model tools are identified as learned components.

## Physics engines and simulation backends

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [Bullet / PyBullet](<https://github.com/bulletphysics/bullet3>) | Collision detection and dynamics with a Python robotics interface through PyBullet. | [zlib](<https://github.com/bulletphysics/bullet3/blob/master/LICENSE.txt>) — The license excludes some Extras and third-party directories, which have their own terms. |
| [Drake](<https://github.com/RobotLocomotion/drake>) | Multibody dynamics, mathematical optimization, planning and control for robot systems. | [BSD-3-Clause](<https://github.com/RobotLocomotion/drake/blob/master/LICENSE.TXT>) — A modeling/control toolbox; third-party components retain their own notices. |
| [Genesis World](<https://github.com/Genesis-Embodied-AI/genesis-world>) | Multi-physics simulation with a Python interface and associated rendering/compiler components. | [Apache-2.0](<https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/LICENSE>) — Current project name: Genesis World. Inspect optional component and asset requirements. |
| [MuJoCo](<https://github.com/google-deepmind/mujoco>) | Rigid-body dynamics, articulated robots and contact simulation; C/Python interfaces and related accelerator tooling. | [Apache-2.0](<https://github.com/google-deepmind/mujoco/blob/main/LICENSE>) — A physics foundation; tasks, controllers and scenes come from the chosen environment. |
| [MuJoCo Warp](<https://github.com/google-deepmind/mujoco_warp>) | GPU-accelerated MuJoCo simulation built on NVIDIA Warp. | [Apache-2.0](<https://github.com/google-deepmind/mujoco_warp/blob/main/LICENSE>) — Targets NVIDIA hardware; match the MuJoCo/Warp versions required by the release. |
| [Newton](<https://github.com/newton-physics/newton>) | GPU physics for robotics built on NVIDIA Warp, integrating MuJoCo Warp as a backend. | [Apache-2.0](<https://github.com/newton-physics/newton/blob/main/LICENSE.md>) — An extensible engine; task suites and robot assets remain separate choices. |
| [SAPIEN](<https://github.com/haosulab/SAPIEN>) | Robotics physics, rendering, depth-sensor simulation and articulated-object interaction. | [Apache-2.0](<https://github.com/haosulab/SAPIEN/blob/master/LICENSE>) — The simulator code and downloadable articulated-object datasets have separate licenses. |

## General robotics simulation platforms

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [Gazebo](<https://github.com/gazebosim/gz-sim>) | Robot/world modeling, physics, rendering, sensors and ROS integration through modular plugins. | [Apache-2.0](<https://github.com/gazebosim/gz-sim/blob/main/LICENSE>) — Links the current Gazebo Sim project; select a compatible Gazebo/ROS release. |
| [NVIDIA Isaac Sim](<https://github.com/isaac-sim/IsaacSim>) | Omniverse-based robot simulation with sensors, rendering and robot-model import. | [Apache-2.0 code](<https://github.com/isaac-sim/IsaacSim/blob/main/LICENSE>) — Its license explicitly identifies additional components and assets under separate terms. |
| [Webots](<https://github.com/cyberbotics/webots>) | An integrated simulator with robot models, sensors, controllers and a graphical development environment. | [Apache-2.0](<https://github.com/cyberbotics/webots/blob/master/LICENSE>) — Check the selected model and external controller/dependency requirements. |

## Manipulation and multitask environments

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [CALVIN](<https://github.com/mees/calvin>) | Language-conditioned, long-horizon manipulation in varied simulated environments. | [MIT](<https://github.com/mees/calvin/blob/main/LICENSE>) — Use the publisher’s environment splits and corresponding demonstration/observation conventions. |
| [Gymnasium-Robotics](<https://github.com/Farama-Foundation/Gymnasium-Robotics>) | MuJoCo robotic environments using Gymnasium, including manipulation and goal-conditioned tasks. | [MIT](<https://github.com/Farama-Foundation/Gymnasium-Robotics/blob/main/LICENSE>) — Environment IDs, observation dictionaries and action spaces are part of the task contract. |
| [LIBERO](<https://github.com/Lifelong-Robot-Learning/LIBERO>) | Manipulation task suites for multitask transfer and lifelong robot learning. | [MIT](<https://github.com/Lifelong-Robot-Learning/LIBERO/blob/master/LICENSE>) — MuJoCo/robosuite environment dependencies, demonstrations and task assets need compatible versions. |
| [ManiSkill](<https://github.com/haosulab/ManiSkill>) | SAPIEN-based robot manipulation and training, with parallel simulation and visual data collection. | [Apache-2.0 code](<https://github.com/haosulab/ManiSkill/blob/main/LICENSE>) — The README separately identifies asset licensing, including CC BY-NC 4.0. |
| [Meta-World](<https://github.com/Farama-Foundation/Metaworld>) | Continuous-control manipulation benchmarks for multitask and meta reinforcement learning. | [MIT](<https://github.com/Farama-Foundation/Metaworld/blob/main/LICENSE>) — Use the maintained Farama project and its documented benchmark/version definitions. |
| [RoboCasa](<https://github.com/robocasa/robocasa>) | Kitchen and everyday manipulation simulation; current releases include RoboCasa365. | [MIT code](<https://github.com/robocasa/robocasa/blob/main/LICENSE>) — Environment versions, assets, human demonstrations and generated data are distinct artifacts. |
| [robosuite](<https://github.com/ARISE-Initiative/robosuite>) | MuJoCo-based manipulation environments with robot composition, controllers and teleoperation tools. | [MIT](<https://github.com/ARISE-Initiative/robosuite/blob/master/LICENSE>) — Task definitions, camera observations and action/controller configuration must match the policy. |
| [RoboTwin](<https://github.com/RoboTwin-Platform/RoboTwin>) | Bimanual robot manipulation environments, demonstration collection and policy evaluation tooling. | [MIT code](<https://github.com/RoboTwin-Platform/RoboTwin/blob/main/LICENSE>) — Uses the project’s simulator/asset stack; follow release-specific installation and asset instructions. |

## Locomotion, whole-body control and learning frameworks

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [Brax](<https://github.com/google/brax>) | JAX reinforcement-learning training utilities that can be paired with robot environments. | [Apache-2.0](<https://github.com/google/brax/blob/main/LICENSE>) — Upstream currently maintains brax/training; it recommends MuJoCo Playground and MJX/MuJoCo Warp for environments/physics. |
| [DeepMind Control Suite / dm_control](<https://github.com/google-deepmind/dm_control>) | MuJoCo-based control environments, composable tasks and an interactive viewer. | [Apache-2.0](<https://github.com/google-deepmind/dm_control/blob/main/LICENSE>) — A control/task library rather than a full robotics desktop application. |
| [HumanoidBench](<https://github.com/carlosferrazza/humanoid-bench>) | Humanoid whole-body manipulation and locomotion tasks, with training implementations. | [MIT code](<https://github.com/carlosferrazza/humanoid-bench/blob/main/LICENSE>) — MuJoCo/MJX workflows and low-level policies have their own configuration and artifact requirements. |
| [Isaac Lab](<https://github.com/isaac-sim/IsaacLab>) | GPU-oriented robot-learning workflows with multiple supported physics/rendering backends. | [BSD-3-Clause core](<https://github.com/isaac-sim/IsaacLab/blob/main/LICENSE>) — Some workflows use Isaac Sim and separately licensed components; backend choice changes requirements. |
| [LocoMuJoCo](<https://github.com/robfiras/loco-mujoco>) | Whole-body imitation/reinforcement-learning environments for humanoids, quadrupeds and human models. | [MIT code](<https://github.com/robfiras/loco-mujoco/blob/master/LICENSE>) — Motion datasets and body-model dependencies can require separate access or terms. |
| [MuJoCo Playground](<https://github.com/google-deepmind/mujoco_playground>) | Robot environments, reinforcement-learning tasks and hardware workflows from the MuJoCo team. | [Apache-2.0](<https://github.com/google-deepmind/mujoco_playground/blob/main/LICENSE>) — Uses the current MuJoCo ecosystem; follow the selected release’s backend and training instructions. |

## Indoor navigation and embodied interaction

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [AI2-THOR](<https://github.com/allenai/ai2thor>) | Interactive indoor scenes and embodied-agent APIs built with Unity. | [Apache-2.0 code](<https://github.com/allenai/ai2thor/blob/main/LICENSE>) — Unity, scene data and task-specific artifacts have their own requirements. |
| [Habitat-Lab](<https://github.com/facebookresearch/habitat-lab>) | Task definitions, training/evaluation and interaction workflows built on Habitat-Sim. | [MIT code](<https://github.com/facebookresearch/habitat-lab/blob/main/LICENSE>) — A task/experiment layer above the simulator; datasets and embodiments are configured separately. |
| [Habitat-Sim](<https://github.com/facebookresearch/habitat-sim>) | Physics-enabled 3D simulation of scenes, robots, objects and sensors. | [MIT code](<https://github.com/facebookresearch/habitat-sim/blob/main/LICENSE>) — Scene datasets such as indoor scans have separate access and licensing conditions. |
| [iGibson](<https://github.com/StanfordVL/iGibson>) | Bullet-based indoor simulation with visual observations, interactive objects and scene randomization. | [MIT code](<https://github.com/StanfordVL/iGibson/blob/master/LICENSE>) — Pin the scene/data release and runtime; do not substitute OmniGibson configurations without checking compatibility. |
| [OmniGibson / BEHAVIOR-1K](<https://github.com/StanfordVL/BEHAVIOR-1K>) | Interactive household simulation and BEHAVIOR-1K everyday-activity benchmarking. | [MIT repository code](<https://github.com/StanfordVL/BEHAVIOR-1K/blob/main/LICENSE>) — OmniGibson is part of the current BEHAVIOR-1K repository; simulator dependencies and assets have separate terms. |

## Autonomous driving, aerial and marine robotics

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [CARLA](<https://github.com/carla-simulator/carla>) | Autonomous-driving simulation with road scenarios, vehicles and sensor observations. | [MIT code](<https://github.com/carla-simulator/carla/blob/master/LICENSE>) — Unreal Engine and bundled/downloaded assets have separate terms and system requirements. |
| [Cosys-AirSim](<https://github.com/Cosys-Lab/Cosys-AirSim>) | Unreal-based drone and vehicle simulation with APIs and hardware-in-the-loop support. | [MIT code](<https://github.com/Cosys-Lab/Cosys-AirSim/blob/main/LICENSE>) — A distinct AirSim-derived project; its Unreal dependency and environment content require separate checks. |
| [Flightmare](<https://github.com/uzh-rpg/flightmare>) | Quadrotor dynamics with a separate Unity rendering component and learning/control interfaces. | [MIT code](<https://github.com/uzh-rpg/flightmare/blob/master/LICENSE>) — Dynamics and rendering can be used separately; Unity/runtime requirements still apply to rendering. |
| [gym-pybullet-drones](<https://github.com/utiasDSL/gym-pybullet-drones>) | PyBullet quadrotor environments for control, reinforcement learning and simulation interfaces. | [MIT](<https://github.com/utiasDSL/gym-pybullet-drones/blob/main/LICENSE>) — A lightweight drone environment stack; choose the required controller and flight-interface configuration. |
| [Stonefish](<https://github.com/patrykcieslak/stonefish>) | Marine-robot simulation with hydrodynamics, underwater rendering and simulated sensors. | [GPL-3.0](<https://github.com/patrykcieslak/stonefish/blob/master/COPYING.txt>) — Built on Bullet-based dynamics; a marine-focused simulator with separately supplied scenarios/models. |

## Soft-body and deformable-object simulation

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [SOFA](<https://github.com/sofa-framework/sofa>) | Finite-element and interactive multi-physics simulation for soft robotics and medical applications. | [LGPL-2.1-or-later core](<https://github.com/sofa-framework/sofa/blob/master/LICENSE-LGPL.md>) — Some applications/tutorials are GPL; plugins and components can specify additional licenses. |
| [SoftGym](<https://github.com/Xingyu-Lin/softgym>) | Fluid, cloth and rope manipulation environments with a Gym-style learning interface. | [BSD-3-Clause code](<https://github.com/Xingyu-Lin/softgym/blob/master/LICENSE.txt>) — Depends on NVIDIA FleX and a pinned research runtime; the code license does not cover that dependency. |

## Robot models and procedural scene tools

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [MuJoCo Menagerie](<https://github.com/google-deepmind/mujoco_menagerie>) | Robot and sensor models for MuJoCo, with model-specific examples and metadata. | [Per-model licenses](<https://github.com/google-deepmind/mujoco_menagerie/blob/main/LICENSE>) — Each model directory has its own license; do not infer one asset license from the repository name. |
| [ProcTHOR](<https://github.com/allenai/procthor>) | Procedural generation of interactive houses for AI2-THOR. | [Apache-2.0 code](<https://github.com/allenai/procthor/blob/main/LICENSE>) — A scene-generation layer; simulator dependencies and generated/third-party scene assets need separate review. |

## World models and predictive simulation tools

These tools model or predict observations and latent dynamics. They complement
physics-based environments, but a plausible prediction does not establish
accurate contacts, action effects or a valid task-success signal. Evaluate
learned rollouts against held-out real or simulator interactions.

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [NVIDIA Cosmos](<https://github.com/NVIDIA/Cosmos>) | World-model tooling for physical AI, including video/world prediction and robot-oriented learned simulation. | [OpenMDW-1.1](<https://github.com/NVIDIA/Cosmos/blob/main/LICENSE>) — Links the current Cosmos repository. Check the chosen model, checkpoint, conditioning interface and dependencies. |
| [V-JEPA 2](<https://github.com/facebookresearch/vjepa2>) | Video representation learning and the action-conditioned V-JEPA 2-AC robot world model. | [MIT, with Apache-2.0 portions](<https://github.com/facebookresearch/vjepa2/blob/main/LICENSE>) — A predictive-learning/planning component; inspect the specific checkpoint and action-conditioning workflow. |

## Related simulators and benchmarks with custom licenses

These entries are included for discoverability with their licensing boundaries
visible. Public examples or bindings can have a different license from the
simulation engine they use.

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [RaiSim2](<https://github.com/raisimTech/raisim2Lib>) | Robotics physics engine distributed as binary packages, with C++ examples, Python bindings and raisimGymTorch learning utilities. | [Component licensing](<https://github.com/raisimTech/raisim2Lib/blob/main/LICENSE.md>) / [COPYING](<https://github.com/raisimTech/raisim2Lib/blob/main/COPYING>) — Proprietary engine with license/activation requirements; specified example, binding and helper directories are MIT-licensed. Assets and third-party components retain their own terms. |
| [RLBench](<https://github.com/stepjam/RLBench>) | Vision-guided robot-learning tasks and demonstration generation using CoppeliaSim/PyRep. | [Custom research agreement](<https://github.com/stepjam/RLBench/blob/master/LICENSE>) — The inspected license limits use to non-commercial/internal/academic research. It is not labeled permissive open source here; CoppeliaSim has separate terms. |

## Choosing an environment

Start with the task and robot interface you need to study. Identify the available
embodiments, controllers, observation modalities, reset conditions and success
criteria. Then check whether the project provides the required assets, task
configurations, demonstrations and learning interfaces.

For control and contact studies, examine the physics and control interfaces. For
visual policies, examine sensors, rendering and camera configuration. For large
learning runs, inspect the supported parallel execution path and hardware needs.
For transfer or adaptation, choose environments that expose the intended changes
in objects, scenes, dynamics, sensors or robot bodies.

Run one supplied example and inspect its observations and action conventions
before a large installation or training run. Pin the project release, backend,
assets and task configuration with experimental results. A task being available
in simulation does not imply that an expert policy, dataset or compatible model
is supplied. Listing a project here does not claim integration with another app.

## Review notes

Official READMEs, selected documentation and upstream license files were screened
on **2026-12-02**. This is a source-level directory review: these simulators were
not all installed, benchmarked or tested on hardware as part of this work.

- **Current project identities:** Genesis is listed under its current Genesis
  World repository. OmniGibson is linked through BEHAVIOR-1K. LocoMuJoCo uses the
  publisher's `robfiras/loco-mujoco` repository.
- **Brax:** its README says only `brax/training` is actively maintained and directs
  users to MuJoCo Playground and MJX/MuJoCo Warp for environments and physics.
  It is therefore listed as learning infrastructure.
- **Isaac Sim / Isaac Lab:** Isaac Sim's Apache-2.0 license explicitly identifies
  additional components under other terms. Isaac Lab documents backend-specific
  requirements, separately licensed extensions, dependencies and assets. Check
  the actual workflow rather than assuming the whole stack has one license.
- **ManiSkill, Habitat, Menagerie and scene collections:** code and model/scene
  data have distinct terms. ManiSkill identifies non-commercial asset licensing;
  Menagerie provides licenses per model; Habitat scene datasets require checking
  their own publishers and access conditions.
- **Unity, Unreal and FleX-based projects:** the listed project license does not
  replace the engine/runtime terms. The chosen build, rendering path and assets
  determine the complete requirements.
- **World models:** the current Cosmos repository replaces older Cosmos projects
  that direct users to it; its source/models declare OpenMDW-1.1. V-JEPA 2 states
  MIT for most of its code with specified Apache-2.0 portions. Check each selected
  model and artifact rather than applying one label to unrelated releases.
- **RaiSim2:** the public distribution contains engine binaries and headers alongside
  example/binding source. `COPYING` identifies the engine as proprietary;
  `LICENSE.md` assigns MIT to specified helper directories and separate terms to
  bundled resources. Follow the [publisher's activation guide](https://raisim.com/sections/License.html)
  for engine access.
- **RLBench:** the inspected custom agreement restricts commercial use. It is
  listed separately with its CoppeliaSim/PyRep dependencies.

For dataset discovery, see [Awesome Robot Datasets and Data Resources](https://github.com/RoboGoGoGo/RoboData).
For research organizations, see [Awesome Robot Research Labs and Startups](https://github.com/RoboGoGoGo/RoboLabs).

## Contributing

Keep the directory in the single root README.

- Link official source and documentation, state the project's role and summarize
  its actual robotics use.
- Check the upstream license and distinguish code from assets, datasets, models
  and required runtimes. Label custom or restricted terms explicitly.
- Check redirects, renamed repositories and upstream maintenance notices. Avoid
  duplicate entries for a renamed project.
- Describe hardware/backend requirements without unsupported speed, fidelity or
  compatibility claims. Update the review date and material review limits.
- Keep papers and literature reviews outside this directory.

## License

The original directory content in this repository is licensed under the
[MIT License](LICENSE). Linked simulators, code, assets, datasets and models
retain their respective publishers' licenses and access conditions.

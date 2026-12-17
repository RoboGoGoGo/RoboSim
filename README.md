# Awesome Robot Simulation Environments

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robosim/).

**Broader discovery:** [Awesome Physics Simulation Labs and Companies](PHYSICS-LABS.md)
collects 33 research groups, public programs, startups and engineering vendors
across fluids, solids, materials, weather, medical simulation, graphics and physics AI.
It includes [Persim Labs](https://persimlabs.ai/blog/announcement/#human2sim) and its work on reconstructing robot practice environments from human video.

A curated directory of **robot simulators, physics engines, virtual task
environments and simulation resources**. It includes open-source projects under
Apache, BSD, GPL, LGPL, MIT and other licenses, and identifies asset, runtime and
model-license differences.

**75 projects and resources.** Baseline source review: **2026-12-02**;
asset/data-generation sources updated **2026-12-05**; new contact/deformable simulation sources checked **2026-12-06**; selected physics-engine and simulator releases checked **2026-12-07**; RoboDK checked **2026-12-14**; Elastra source checked **2026-12-17**.

**Evaluation tip.** For a repeatable comparison, fix the simulator version, physics settings, camera configuration and reset state. Replay a known case after an engine update to measure drift before evaluating a new policy.

## Contents

- [Physics engines and simulation backends](#physics-engines-and-simulation-backends)
- [General robotics simulation platforms](#general-robotics-simulation-platforms)
- [Manipulation and multitask environments](#manipulation-and-multitask-environments)
- [Control, locomotion and robot-learning frameworks](#control-locomotion-and-robot-learning-frameworks)
- [Indoor navigation and embodied interaction](#indoor-navigation-and-embodied-interaction)
- [Swarm and multi-robot simulation](#swarm-and-multi-robot-simulation)
- [Autonomous driving, aerial and marine robotics](#autonomous-driving-aerial-and-marine-robotics)
- [Soft-body, tactile and differentiable simulation](#soft-body-tactile-and-differentiable-simulation)
- [Robot models and procedural scene tools](#robot-models-and-procedural-scene-tools)
- [World models and predictive simulation tools](#world-models-and-predictive-simulation-tools)
- [Related simulators with additional licensing or access conditions](#related-simulators-with-additional-licensing-or-access-conditions)
- [Assets, demonstrations and generation paths](#assets-demonstrations-and-generation-paths)
- [Choosing an environment](#choosing-an-environment)
- [Physics simulation labs and companies](PHYSICS-LABS.md)
- [Review notes](#review-notes) · [Contributing](#contributing) · [License](#license)

## Reading the list

A physics engine, a full simulator, a task suite and a scene/model collection
serve different roles. Projects can be stacked together; the entry count is not
a count of independent simulation engines. Entries are alphabetical within each
section. Project names link to official source repositories or publisher
documentation. License labels link to inspected upstream terms; source-access
exceptions are identified explicitly.

The license column describes the linked code or materials, not every dependency,
asset, dataset or checkpoint used with them. Public source and free downloads
alone do not establish unrestricted reuse. Related projects with proprietary
components, custom research terms or gated source access are identified
explicitly. World-model tools are labeled as learned components.

## Physics engines and simulation backends

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [Alloy](https://github.com/argonrobotics-ai/alloy) | Multi-material robot simulation combining rigid bodies, cloth, soft bodies, granular media and liquids, built on Newton, MuJoCo Warp and Warp. | [Apache-2.0 code](https://github.com/argonrobotics-ai/alloy/blob/main/LICENSE) — [v0.1.11](https://github.com/argonrobotics-ai/alloy/releases/tag/v0.1.11) is an early 0.x release with changing APIs. Assets and dependencies retain separate terms. |
| [Bullet / PyBullet](<https://github.com/bulletphysics/bullet3>) | Collision detection and dynamics with a Python robotics interface through PyBullet. | [zlib](<https://github.com/bulletphysics/bullet3/blob/master/LICENSE.txt>) — The license excludes some Extras and third-party directories, which have their own terms. |
| [DART](<https://github.com/dartsim/dart>) | Articulated rigid/soft-body kinematics, dynamics and contact simulation, with C++ and Python interfaces. | [BSD-2-Clause](<https://github.com/dartsim/dart/blob/main/LICENSE>) — A dynamics toolkit; choose compatible collision, visualization and robot-model components. |
| [Drake](<https://github.com/RobotLocomotion/drake>) | Multibody dynamics, mathematical optimization, planning and control for robot systems. | [BSD-3-Clause](<https://github.com/RobotLocomotion/drake/blob/master/LICENSE.TXT>) — A modeling/control toolbox; third-party components retain their own notices. |
| [Genesis World](<https://github.com/Genesis-Embodied-AI/genesis-world>) | Multi-physics simulation with a Python interface and associated rendering/compiler components. | [Apache-2.0](<https://github.com/Genesis-Embodied-AI/genesis-world/blob/main/LICENSE>) — Current project name: Genesis World. Inspect optional component and asset requirements. |
| [MuJoCo](<https://github.com/google-deepmind/mujoco>) | Rigid-body dynamics, articulated robots and contact simulation; C/Python interfaces and related accelerator tooling. | [Apache-2.0](<https://github.com/google-deepmind/mujoco/blob/main/LICENSE>) — A physics foundation; tasks, controllers and scenes come from the chosen environment. |
| [MuJoCo Warp](<https://github.com/google-deepmind/mujoco_warp>) | GPU-accelerated MuJoCo simulation built on NVIDIA Warp. | [Apache-2.0](<https://github.com/google-deepmind/mujoco_warp/blob/main/LICENSE>) — Targets NVIDIA hardware; match the MuJoCo/Warp versions required by the release. |
| [Newton](https://github.com/newton-physics/newton) | GPU physics for robotics built on NVIDIA Warp, with rigid and deformable simulation backends. | [Apache-2.0](https://github.com/newton-physics/newton/blob/main/LICENSE.md) — [v1.8.0 release and upgrade notes](https://github.com/newton-physics/newton/releases/tag/v1.8.0) introduce experimental Steel and routed-tendon features. Task suites, assets and downstream version pins remain separate. |
| [Nimble Physics](<https://github.com/keenon/nimblephysics>) | Differentiable physics derived from DART, with analytical gradients and a PyTorch-facing interface. | [BSD-2-Clause](<https://github.com/keenon/nimblephysics/blob/master/LICENSE>) — Match the supported runtime/build; included biomechanical models can carry separate notices. |
| [NVIDIA PhysX](<https://github.com/NVIDIA-Omniverse/PhysX>) | Physics SDK for rigid-body, articulation and related simulation used by larger robotics stacks. | [BSD-3-Clause](<https://github.com/NVIDIA-Omniverse/PhysX/blob/main/LICENSE.md>) — An underlying engine; a simulator may add rendering, scene assets and separately licensed components. |
| [Open Dynamics Engine (ODE)](<https://github.com/odedevs/ode>) | Articulated rigid-body dynamics with joints, frictional contact and built-in collision detection. | [BSD-3-Clause](<https://github.com/odedevs/ode/blob/master/LICENSE-BSD>) or [LGPL-2.1-or-later](<https://github.com/odedevs/ode/blob/master/LICENSE-LGPL>) — Upstream offers dual licensing; bundled collision and utility libraries have their own notices. |
| [Project Chrono](<https://github.com/projectchrono/chrono>) | Rigid/flexible multibody and multi-physics simulation, including robot, vehicle, terrain and sensor modules. | [BSD-3-Clause](<https://github.com/projectchrono/chrono/blob/main/LICENSE>) — Capabilities come from optional modules; inspect module dependencies and model assets. |
| [SAPIEN](<https://github.com/haosulab/SAPIEN>) | Robotics physics, rendering, depth-sensor simulation and articulated-object interaction. | [Apache-2.0](<https://github.com/haosulab/SAPIEN/blob/master/LICENSE>) — The simulator code and downloadable articulated-object datasets have separate licenses. |
| [Simbody](<https://github.com/simbody/simbody>) | Multibody dynamics for articulated mechanisms, robots and biomechanical systems through a C++ API. | [Apache-2.0](<https://github.com/simbody/simbody/blob/master/LICENSE.txt>) — A simulation library rather than a complete standalone virtual-world application. |

## General robotics simulation platforms

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [CoppeliaSim core library](<https://github.com/CoppeliaRobotics/coppeliaSimLib>) | Core library for the CoppeliaSim robotics simulator. | [GPL-3.0-or-later core](<https://github.com/CoppeliaRobotics/coppeliaSimLib/blob/master/license.txt>) — The source license applies to this core; Edu/Pro/Lite distributions and plugins have [separate publisher terms](<https://manual.coppeliarobotics.com/en/licensing.htm>). |
| [Gazebo](<https://github.com/gazebosim/gz-sim>) | Robot/world modeling, physics, rendering, sensors and ROS integration through modular plugins. | [Apache-2.0](<https://github.com/gazebosim/gz-sim/blob/main/LICENSE>) — Links the current Gazebo Sim project; select a compatible Gazebo/ROS release. |
| [NVIDIA Isaac Sim](<https://github.com/isaac-sim/IsaacSim>) | Omniverse-based robot simulation with sensors, rendering and robot-model import. | [Apache-2.0 code](<https://github.com/isaac-sim/IsaacSim/blob/main/LICENSE>) — Its license explicitly identifies additional components and assets under separate terms. |
| [RoboVerse / MetaSim](<https://github.com/RoboVerseOrg/RoboVerse>) | Robot-policy evaluation, task/configuration registries and MetaSim backend abstractions. | [Apache-2.0 code](<https://github.com/RoboVerseOrg/RoboVerse/blob/main/LICENSE>) — Check the release-specific evaluated engine/task pairs, vendored-code notices and asset terms; backend support is not uniform compatibility. |
| [Webots](https://github.com/cyberbotics/webots) | Integrated robot models, sensors, controllers and a graphical simulation environment. | [Apache-2.0](https://github.com/cyberbotics/webots/blob/master/LICENSE) — [R2027a stable release](https://github.com/cyberbotics/webots/releases/tag/R2027a), published 2026-12-03, is distinct from nightly builds. Check model and controller/dependency requirements. |

## Manipulation and multitask environments

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [FINEST](https://github.com/Awilekong/FINEST) | MuJoCo/MJLab precision-insertion tasks, force-aware experts and demonstration collection. | [MIT code](https://github.com/Awilekong/FINEST/blob/main/LICENSE) — Current code documents CPU and GPU paths. Standard insertion tests start already grasped; full grasp-to-insertion behavior is a separate experimental mode. |
| [CALVIN](<https://github.com/mees/calvin>) | Language-conditioned, long-horizon manipulation in varied simulated environments. | [MIT](<https://github.com/mees/calvin/blob/main/LICENSE>) — Use the publisher’s environment splits and corresponding demonstration/observation conventions. |
| [Gymnasium-Robotics](<https://github.com/Farama-Foundation/Gymnasium-Robotics>) | MuJoCo robotic environments using Gymnasium, including manipulation and goal-conditioned tasks. | [MIT](<https://github.com/Farama-Foundation/Gymnasium-Robotics/blob/main/LICENSE>) — Environment IDs, observation dictionaries and action spaces are part of the task contract. |
| [Isaac Lab Arena](<https://github.com/isaac-sim/IsaacLab-Arena>) | Composable robotics environments and policy-evaluation workflows built on Isaac Lab. | [Apache-2.0 code](<https://github.com/isaac-sim/IsaacLab-Arena/blob/main/LICENSE.md>) — Upstream labels the inspected release alpha, with unstable APIs; Isaac Lab/Sim and assets have separate requirements. |
| [LIBERO](<https://github.com/Lifelong-Robot-Learning/LIBERO>) | Manipulation task suites for multitask transfer and lifelong robot learning. | [MIT](<https://github.com/Lifelong-Robot-Learning/LIBERO/blob/master/LICENSE>) — MuJoCo/robosuite environment dependencies, demonstrations and task assets need compatible versions. |
| [ManiSkill](<https://github.com/mani-skill/ManiSkill>) | SAPIEN-based robot manipulation and training, with parallel simulation and visual data collection. | [Apache-2.0 code](<https://github.com/mani-skill/ManiSkill/blob/main/LICENSE>) — The README separately identifies asset licensing, including CC BY-NC 4.0. |
| [Meta-World](<https://github.com/Farama-Foundation/Metaworld>) | Continuous-control manipulation benchmarks for multitask and meta reinforcement learning. | [MIT](<https://github.com/Farama-Foundation/Metaworld/blob/main/LICENSE>) — Use the maintained Farama project and its documented benchmark/version definitions. |
| [RoboCasa](<https://github.com/robocasa/robocasa>) | Kitchen and everyday manipulation simulation; current releases include RoboCasa365. | [MIT code](<https://github.com/robocasa/robocasa/blob/main/LICENSE>) — Environment versions, assets, human demonstrations and generated data are distinct artifacts. |
| [robosuite](<https://github.com/ARISE-Initiative/robosuite>) | MuJoCo-based manipulation environments with robot composition, controllers and teleoperation tools. | [MIT](<https://github.com/ARISE-Initiative/robosuite/blob/master/LICENSE>) — Task definitions, camera observations and action/controller configuration must match the policy. |
| [RoboTwin](<https://github.com/RoboTwin-Platform/RoboTwin>) | Bimanual robot manipulation environments, demonstration collection and policy evaluation tooling. | [MIT code](<https://github.com/RoboTwin-Platform/RoboTwin/blob/main/LICENSE>) — Uses the project’s simulator/asset stack; follow release-specific installation and asset instructions. |
| [SimplerEnv](<https://github.com/simpler-env/SimplerEnv>) | Simulation evaluation environments designed around real-robot manipulation settings and policies. | [MIT code](<https://github.com/simpler-env/SimplerEnv/blob/main/LICENSE>) — SAPIEN/ManiSkill variants have different setup paths. Simulation results still require validation against the intended real setting. |
| [VLABench](<https://github.com/OpenMOSS/VLABench>) | Language-conditioned robot manipulation and long-horizon reasoning task benchmarks. | [MIT code](<https://github.com/OpenMOSS/VLABench/blob/main/LICENSE.txt>) — Download required assets and use the documented task/evaluation release; preview or planned features are not assumed available. |

## Control, locomotion and robot-learning frameworks

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [Brax](<https://github.com/google/brax>) | JAX reinforcement-learning training utilities that can be paired with robot environments. | [Apache-2.0](<https://github.com/google/brax/blob/main/LICENSE>) — Upstream currently maintains brax/training; it recommends MuJoCo Playground and MJX/MuJoCo Warp for environments/physics. |
| [DeepMind Control Suite / dm_control](<https://github.com/google-deepmind/dm_control>) | MuJoCo-based control environments, composable tasks and an interactive viewer. | [Apache-2.0](<https://github.com/google-deepmind/dm_control/blob/main/LICENSE>) — A control/task library rather than a full robotics desktop application. |
| [DeepMind Robotics](<https://github.com/google-deepmind/dm_robotics>) | Robotics libraries for agent composition, manipulation, geometry and related simulation tasks. | [Apache-2.0](<https://github.com/google-deepmind/dm_robotics/blob/main/LICENSE>) — Unmaintained: upstream identifies 0.10.0 as the final release. Keep its documented dependency versions when reproducing older work. |
| [HumanoidBench](<https://github.com/carlosferrazza/humanoid-bench>) | Humanoid whole-body manipulation and locomotion tasks, with training implementations. | [MIT code](<https://github.com/carlosferrazza/humanoid-bench/blob/main/LICENSE>) — MuJoCo/MJX workflows and low-level policies have their own configuration and artifact requirements. |
| [HumanoidVerse](<https://github.com/LeCAR-Lab/humanoidverse>) | Multi-simulator humanoid learning workflows with modular simulator, task and algorithm layers. | [MIT code](<https://github.com/LeCAR-Lab/humanoidverse/blob/master/LICENSE>) — Select an actually supported backend and its terms; some documented configurations use older Isaac Gym/Sim releases. |
| [Isaac Lab](https://github.com/isaac-sim/IsaacLab) | Robot-learning workflows with task APIs spanning supported physics and rendering backends. | [BSD-3-Clause core](https://github.com/isaac-sim/IsaacLab/blob/main/LICENSE) — [v3.0.0](https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0) supports kit-less workflows with Newton and standalone Omniverse libraries; Isaac Sim remains an option. Follow the tagged release requirements; components and assets retain separate terms. |
| [LocoMuJoCo](<https://github.com/robfiras/loco-mujoco>) | Whole-body imitation/reinforcement-learning environments for humanoids, quadrupeds and human models. | [MIT code](<https://github.com/robfiras/loco-mujoco/blob/master/LICENSE>) — Motion datasets and body-model dependencies can require separate access or terms. |
| [MuJoCo Playground](<https://github.com/google-deepmind/mujoco_playground>) | Robot environments, reinforcement-learning tasks and hardware workflows from the MuJoCo team. | [Apache-2.0](<https://github.com/google-deepmind/mujoco_playground/blob/main/LICENSE>) — Uses the current MuJoCo ecosystem; follow the selected release’s backend and training instructions. |
| [safe-control-gym](<https://github.com/utiasDSL/safe-control-gym>) | PyBullet CartPole/quadrotor environments with symbolic dynamics, constraints and configurable disturbances. | [MIT](<https://github.com/utiasDSL/safe-control-gym/blob/main/LICENSE>) — A control-learning testbed; dynamics abstractions and disturbance settings are part of the experiment. |
| [Safety-Gymnasium](<https://github.com/PKU-Alignment/safety-gymnasium>) | Constraint-aware reinforcement-learning benchmarks with standardized environments and APIs. | [Apache-2.0](<https://github.com/PKU-Alignment/safety-gymnasium/blob/main/LICENSE>) — Check the chosen task’s reward, cost and constraint definitions when comparing algorithms. |

## Indoor navigation and embodied interaction

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [AI2-THOR](<https://github.com/allenai/ai2thor>) | Interactive indoor scenes and embodied-agent APIs built with Unity. | [Apache-2.0 code](<https://github.com/allenai/ai2thor/blob/main/LICENSE>) — Unity, scene data and task-specific artifacts have their own requirements. |
| [Habitat-Lab](<https://github.com/facebookresearch/habitat-lab>) | Task definitions, training/evaluation and interaction workflows built on Habitat-Sim. | [MIT code](<https://github.com/facebookresearch/habitat-lab/blob/main/LICENSE>) — A task/experiment layer above the simulator; datasets and embodiments are configured separately. |
| [Habitat-Sim](<https://github.com/facebookresearch/habitat-sim>) | Physics-enabled 3D simulation of scenes, robots, objects and sensors. | [MIT code](<https://github.com/facebookresearch/habitat-sim/blob/main/LICENSE>) — Scene datasets such as indoor scans have separate access and licensing conditions. |
| [iGibson](<https://github.com/StanfordVL/iGibson>) | Bullet-based indoor simulation with visual observations, interactive objects and scene randomization. | [MIT code](<https://github.com/StanfordVL/iGibson/blob/master/LICENSE>) — Pin the scene/data release and runtime; do not substitute OmniGibson configurations without checking compatibility. |
| [OmniGibson / BEHAVIOR-1K](<https://github.com/StanfordVL/BEHAVIOR-1K>) | Interactive household simulation and BEHAVIOR-1K everyday-activity benchmarking. | [MIT repository code](<https://github.com/StanfordVL/BEHAVIOR-1K/blob/main/LICENSE>) — OmniGibson is part of the current BEHAVIOR-1K repository; simulator dependencies and assets have separate terms. |

## Swarm and multi-robot simulation

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [ARGoS](<https://github.com/ilpincy/argos3>) | Multi-engine, modular simulation for heterogeneous robot swarms and collective behavior. | [MIT](<https://github.com/ilpincy/argos3/blob/master/doc/ARGoS_LICENSE.txt>) — Robot plugins, controllers and engine selections determine the actual simulated capabilities. |

## Autonomous driving, aerial and marine robotics

[PX4 simulation guide](https://docs.px4.io/main/en/simulation/) ·
[ArduPilot SITL guide](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html)

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [ArduPilot Software-in-the-Loop](<https://github.com/ArduPilot/ardupilot>) | Software-in-the-loop autopilot simulation for aircraft, rovers, underwater vehicles and other platforms. | [GPL-3.0](<https://github.com/ArduPilot/ardupilot/blob/master/COPYING.txt>) — Includes dynamics models and external-simulator interfaces; inspect the selected vehicle and sensor configuration. |
| [CARLA](<https://github.com/carla-simulator/carla>) | Autonomous-driving simulation with road scenarios, vehicles and sensor observations. | [MIT code](<https://github.com/carla-simulator/carla/blob/master/LICENSE>) — Unreal Engine and bundled/downloaded assets have separate terms and system requirements. |
| [Cosys-AirSim](<https://github.com/Cosys-Lab/Cosys-AirSim>) | Unreal-based drone and vehicle simulation with APIs and hardware-in-the-loop support. | [MIT code](<https://github.com/Cosys-Lab/Cosys-AirSim/blob/main/LICENSE>) — A distinct AirSim-derived project; its Unreal dependency and environment content require separate checks. |
| [Crazyflow](<https://github.com/learnsyslab/crazyflow>) | Batched, differentiable quadrotor simulation on CPU/GPU using JAX. | [MIT](<https://github.com/learnsyslab/crazyflow/blob/main/LICENSE>) — Uses analytical/abstracted dynamics; distinguish its control-model assumptions from rendered scene simulators. |
| [Flightmare](<https://github.com/uzh-rpg/flightmare>) | Quadrotor dynamics with a separate Unity rendering component and learning/control interfaces. | [MIT code](<https://github.com/uzh-rpg/flightmare/blob/master/LICENSE>) — Dynamics and rendering can be used separately; Unity/runtime requirements still apply to rendering. |
| [gym-pybullet-drones](<https://github.com/utiasDSL/gym-pybullet-drones>) | PyBullet quadrotor environments for control, reinforcement learning and simulation interfaces. | [MIT](<https://github.com/utiasDSL/gym-pybullet-drones/blob/main/LICENSE>) — A lightweight drone environment stack; choose the required controller and flight-interface configuration. |
| [PX4 Software-in-the-Loop](<https://github.com/PX4/PX4-Autopilot>) | Software-in-the-loop execution of the PX4 autopilot with built-in or external simulation backends. | [BSD-3-Clause](<https://github.com/PX4/PX4-Autopilot/blob/main/LICENSE>) — Autopilot-in-the-loop infrastructure; select a compatible vehicle/backend via the publisher’s simulation guide. |
| [Stonefish](<https://github.com/patrykcieslak/stonefish>) | Marine-robot simulation with hydrodynamics, underwater rendering and simulated sensors. | [GPL-3.0](<https://github.com/patrykcieslak/stonefish/blob/master/COPYING.txt>) — Built on Bullet-based dynamics; a marine-focused simulator with separately supplied scenarios/models. |
| [Virtual RobotX (VRX)](<https://github.com/osrf/vrx>) | Gazebo-based marine simulation with unmanned surface vehicles, WAM-V models and RobotX-style tasks. | [Apache-2.0 code](<https://github.com/osrf/vrx/blob/main/LICENSE>) — Select the branch matching the required ROS/Gazebo release and competition/task configuration. |

## Soft-body, tactile and differentiable simulation

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [SIM1](https://github.com/Sage-PhysicalAI/SIM1) | Dual-arm cloth manipulation and synthetic trajectory generation using Newton/Warp, with replay, filtering and rendering. | [Publisher-declared Apache-2.0 code](https://github.com/Sage-PhysicalAI/SIM1#license) — Its README separately assigns CC BY-NC-SA 4.0 to language data. Assets, generation checkpoints, Newton and rendering dependencies retain separate terms. |
| [DiffPD](<https://github.com/mit-gfx/diff_pd_public>) | Differentiable projective-dynamics research code with deformable-body and soft-robot examples. | [MIT](<https://github.com/mit-gfx/diff_pd_public/blob/master/LICENSE>) — The publisher documents an older tested build environment; some examples require additional related code or manual setup. |
| [DiffTactile](<https://github.com/Genesis-Embodied-AI/DiffTactile>) | Differentiable tactile/contact simulation modeling soft sensors, material behavior and manipulation. | [MIT](<https://github.com/Genesis-Embodied-AI/DiffTactile/blob/main/LICENSE>) — A specialized contact-learning simulator; validate the chosen sensor/material model and runtime. |
| [Elastra](https://github.com/WhymustIhaveaname/elastra) | MuJoCo simulation of elastic surfaces such as mattresses and trampolines, for training robot policies. Includes residual stand-up policies for the Unitree G1. | [MIT code](https://github.com/WhymustIhaveaname/elastra/blob/main/LICENSE) — Python 3.13, CPU only. Robot models, original controllers and reference motions are downloaded separately under their own terms; see its [THIRD_PARTY.md](https://github.com/WhymustIhaveaname/elastra/blob/main/THIRD_PARTY.md). |
| [PyElastica](<https://github.com/GazzolaLab/PyElastica>) | Cosserat-rod simulation of slender structures, assemblies and soft-robot systems. | [MIT](<https://github.com/GazzolaLab/PyElastica/blob/master/LICENSE>) — A specialized mechanics framework; actuators, constraints and visualization are configured for each model. |
| [SOFA](<https://github.com/sofa-framework/sofa>) | Finite-element and interactive multi-physics simulation for soft robotics and medical applications. | [LGPL-2.1-or-later core](<https://github.com/sofa-framework/sofa/blob/master/LICENSE-LGPL.md>) — Some applications/tutorials are GPL; plugins and components can specify additional licenses. |
| [SoftGym](<https://github.com/Xingyu-Lin/softgym>) | Fluid, cloth and rope manipulation environments with a Gym-style learning interface. | [BSD-3-Clause code](<https://github.com/Xingyu-Lin/softgym/blob/master/LICENSE.txt>) — Depends on NVIDIA FleX and a pinned research runtime; the code license does not cover that dependency. |
| [TACTO](<https://github.com/facebookresearch/tacto>) | Vision-based tactile-sensor rendering with DIGIT/OmniTact models and PyBullet integration. | [MIT](<https://github.com/facebookresearch/tacto/blob/main/LICENSE>) — Archived upstream. Its README states that contact deformation/friction dynamics are supplied by other physics engines. |

## Robot models and procedural scene tools

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [EmbodiedGen](https://github.com/HorizonRobotics/EmbodiedGen) | Image/text-to-asset and scene-generation tools with physics-oriented model preparation and simulator conversion paths. | [Apache-2.0 code](https://github.com/HorizonRobotics/EmbodiedGen/blob/master/LICENSE) — Model weights/services and source assets have separate terms; generated geometry needs physical/task qualification. |
| [MuJoCo Menagerie](<https://github.com/google-deepmind/mujoco_menagerie>) | Curated robot/sensor models derived from third-party descriptions, with MJCF, meshes, example scenes and model-specific provenance. It does not supply a general demonstration dataset. | [Per-model licenses](<https://github.com/google-deepmind/mujoco_menagerie/blob/main/LICENSE>) — Each model directory has its own license; do not infer one asset license from the repository name. |
| [NVIDIA kitchen manipulation MJCF assets](https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-Manipulation-Objects-Kitchen-MJCF) | Object and fixture collections with native MJCF, textures and decomposed collision meshes. | [CC BY 4.0 dataset card](https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-Manipulation-Objects-Kitchen-MJCF) — Category archives contain individual model variants; a physical asset still needs robot/controller and task bindings. |
| [ObjaTHOR](https://github.com/allenai/objathor) | External-asset annotation/import tooling for AI2-THOR. | [Apache-2.0 code](https://github.com/allenai/objathor/blob/main/LICENSE) — THOR-oriented pipeline; original object licenses, simulator dependencies and conversion requirements remain separate. |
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

## Related simulators with additional licensing or access conditions

These entries have proprietary engine components, custom research terms or
source-access requirements. Public examples or bindings can have a different
license from the engine; access restrictions and unverified source licenses
are stated explicitly.

| Project · official source | What it provides | Upstream license and practical conditions |
|---|---|---|
| [HoloOcean](<https://byu-holoocean.github.io/holoocean-docs/develop/index.html>) | Unreal-based marine robotics simulation with underwater sensors, sonar and configurable missions. | [Publisher access requirements](<https://byu-holoocean.github.io/holoocean-docs/develop/usage/installation.html>) — Repository access requires linked Epic Games/GitHub accounts. Source license not inspected in this review; follow the publisher’s access and Unreal terms. |
| [RaiSim2](<https://github.com/raisimTech/raisim2Lib>) | Robotics physics engine distributed as binary packages, with C++ examples, Python bindings and raisimGymTorch learning utilities. | [Component licensing](<https://github.com/raisimTech/raisim2Lib/blob/main/LICENSE.md>) / [COPYING](<https://github.com/raisimTech/raisim2Lib/blob/main/COPYING>) — Proprietary engine with license/activation requirements; specified example, binding and helper directories are MIT-licensed. Assets and third-party components retain their own terms. |
| [RLBench](<https://github.com/stepjam/RLBench>) | Vision-guided robot-learning tasks and demonstration generation using CoppeliaSim/PyRep. | [Custom research agreement](<https://github.com/stepjam/RLBench/blob/master/LICENSE>) — The inspected license limits use to non-commercial/internal/academic research. It is not labeled permissive open source here; CoppeliaSim has separate terms. |
| [RoboDK](https://robodk.com/index) | Industrial robot/workcell simulation and offline programming, including CAD/CAM workflows and program generation for robot controllers. | [Proprietary software agreement](https://robodk.com/license-agreement) — [Basic Guide](https://robodk.com/doc/en/Basic-Guide.html) and license excerpts inspected on 2026-12-14; advanced features and usage depend on the selected license. Review contact/force dynamics separately for tasks that require them. |

## Assets, demonstrations and generation paths

| Project | Where the content comes from | Published reuse path |
|---|---|---|
| [ManiSkill](https://maniskill.readthedocs.io/en/latest/user_guide/data_collection/index.html) | Task programs, motion planning, teleoperation and policy rollouts. | [Download HDF5/JSON demonstrations](https://maniskill.readthedocs.io/en/latest/user_guide/datasets/demos.html) or use collection tools. Compact trajectories can need native replay for images. |
| [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) | Curated third-party robot descriptions adapted to native MJCF, with per-model conversion notes. | Reuse robot/model files under their individual licenses; provide a controller, sensors and task before collecting robot demonstrations. |
| [RoboCasa](https://robocasa.ai/docs/build/html/assets/objects.html) | Curated and generated object assets; robot behavior from human demonstrations and MimicGen augmentation. | [Asset installation](https://robocasa.ai/docs/build/html/introduction/installation.html) and [task-selective LeRobot datasets](https://robocasa.ai/docs/build/html/datasets/using_datasets.html). Preserve human/generated and pretraining/target distinctions. |
| [RoboTwin](https://robotwin-platform.github.io/doc/usage/collect-data.html) | Task scripts, native motion planning and configured scene/embodiment variation. | Download pre-collected XPolicyLab trajectories or rerun collection; follow the documented legacy HDF5 migration and LeRobot conversion paths. |

Asset import, trajectory replay and running a learned policy are separate
integration steps. Preserve native robot/controller identity, action units and
frames, control frequency, camera names, reset conditions and success checks.
A dataset conversion should not silently change embodiment or retarget actions.
For asset conversion and generator tooling see
[Awesome Robotics Software and Tools](https://github.com/RoboGoGoGo/RoboTools#asset-preparation-and-data-generation);
for source datasets and object collections see
[Awesome Robot Datasets and Data Resources](https://github.com/RoboGoGoGo/RoboData#simulation-assets-and-robot-models).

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
The asset/generation additions and selected demonstration routes were checked
on **2026-12-05**; unchanged older entries retain the baseline review date.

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
- **Open-source license families:** inclusion is not restricted to MIT. DART and
  Nimble use BSD-2-Clause, PhysX/Chrono/PX4 use BSD-3-Clause, ODE offers BSD/LGPL
  options, ArduPilot and CoppeliaSim's core use GPL, and SOFA uses LGPL/GPL as
  documented. Each component's actual terms remain authoritative.
- **Release and maintenance boundaries:** Isaac Lab Arena labels its inspected
  release alpha. TACTO is archived on GitHub; DeepMind Robotics explicitly states
  it is no longer maintained. They remain discoverable with those statuses shown.
- **RoboVerse / MetaSim:** the inspected current README defines evaluation tiers
  and release-specific engine/task gates. Do not infer that all historically
  mentioned backends support every current task.
- **HoloOcean:** its public installation guide requires an Epic-linked GitHub
  account for repository access. Only its public documentation was inspected;
  no account was linked and its gated source license was not verified.

For dataset discovery, see [Awesome Robot Datasets and Data Resources](https://github.com/RoboGoGoGo/RoboData).
For research organizations, see [Awesome Robot Research Labs and Startups](https://github.com/RoboGoGoGo/RoboLabs).

## Contributing

Keep simulator and tool entries in the root README. The companion
[physics simulation organization directory](PHYSICS-LABS.md) covers research
groups and companies across physical domains, with its own counts and review notes.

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

## Licensing of original work

Original software is available under [Apache-2.0](LICENSE-APACHE); original
documentation and media are available under [CC BY 4.0](LICENSE-CONTENT).
See [LICENSING.md](LICENSING.md) for scope, existing licenses and third-party
exceptions.

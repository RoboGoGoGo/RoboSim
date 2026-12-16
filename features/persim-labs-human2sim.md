# Persim Labs raises $12 million to teach robot hands from human video

RoboGoGoGo · 16 December 2026 · Robotics research and funding

On its first pass through Für Elise, a robot at Persim Labs missed notes or struck extra keys 93 times. On its fifth pass, it made neither mistake. Between performances, the team went back to a simulated piano. That back-and-forth is at the heart of Human2Sim, the training method the Redwood City startup unveiled on December 16 alongside $12 million in seed funding.

[Persim Labs launch announcement](https://persimlabs.ai/blog/announcement/)

## What happened between the five performances

Persim reports that each run lasted 75.7 seconds. The error count fell from 93 to 21, then to five, one and zero. Most of the improvement came in the first change. By the second performance, the robot had already eliminated 72 of the original 93 errors.

The labels above the chart matter. The first run used a human motion adapted to the robot. The second combined reinforcement learning with edits. Persim labels the last three runs as edits to the trajectory, the path the hand follows over time. The team says it made all of those changes in simulation. The chart leaves open how much each intervention contributed and who or what made each edit.

A piano makes an unusually good witness to a certain kind of error. A finger can land a few millimeters off target and still look convincing on camera. Strike the neighboring key and the mistake shows up in the count. The score also has blind spots. A pianist could play the right keys with uneven timing or flatten every change in volume and still pass a test that counts only missing and extra notes.

Each point in the chart follows a different stage of development. To find out how often the final controller can play the piece cleanly, a lab could freeze its settings, reset the hand between performances and count the clean runs over a full afternoon.

[Persim’s training diagram and piano results, figures 1 and 2](https://persimlabs.ai/blog/announcement/#closing-loop)

## What a recording gives a robot hand

Consider the chopsticks in another of Persim’s examples. A recording can show the tips coming together and an object moving with them. It gives a much poorer account of how hard the fingers squeeze. A pair of chopsticks can slip even when the wrist follows precisely the path a person demonstrated.

Human2Sim starts by estimating where the hand and objects are in three dimensions, including when one briefly hides another. The team then maps the movement onto the joints the robot actually has. Roboticists call this retargeting. A shorter finger might require a different wrist angle to put the tip of the chopstick in the same place.

Persim reconstructs the scene in a simulator and renders the view the robot’s camera would see. The recording supplies a starting movement, a setting in which to try it and a way to score progress. A controller first learns by copying the adapted movement. Persim says it then varies the objects and surroundings across thousands of simulated copies of the task, training the controller through trial and error.

That last step gives the robot a chance to encounter something missing from a smooth demonstration. If the chopsticks start to slide, moving the wrist back along the original path may make matters worse. Practice can reward a different response. Persim leaves open how the system decides which contacts to reward when the camera cannot see them.

[Human2Sim reconstruction and retargeting examples](https://persimlabs.ai/blog/announcement/#human2sim-env)

## Why the real robot still matters

Persim says people supplied the demonstrations on ordinary video, without driving the robot by remote control or wearing tracking gloves. The company also says it trains the controller in simulation. The physical machine still influences what that controller learns. Persim uses its attempts on hardware to adjust the simulated world where the next round of training takes place.

Imagine a virtual piano key that sounds as soon as a fingertip touches it. If the real key needs a deeper press, a controller can collect a perfect score in simulation and leave gaps in the music on hardware. Correct the key travel in the simulator and the next round of practice rewards a different movement. That is one way calibration could help. Persim does not identify which physical parameters it changed for the piano.

For a prospective customer, the distinction has a price. Filming a person once may be easy. Building a new scene, checking contacts, running training and sending the result back to a physical workbench all take time. The announcement gives no per-task breakdown of computing time, engineering hours or hardware access. Those figures would help a buyer compare Human2Sim with paying an operator to demonstrate the task directly on a robot.

[Persim’s account of physical feedback and simulated practice](https://persimlabs.ai/blog/announcement/#closing-loop)

## A moving target on the sorting table

The piano supplies a fixed sequence. Persim’s waste-sorting clip introduces a different problem. Over 19.8 seconds the robot handles six items, two of which a person adds while it works. Persim assigns identifying the item and selecting a bin to one system. A second controls how the hand picks up the object and lets go.

That division gives an evaluator a way to diagnose failure. A crushed cup in the correct bin and an intact cup in the wrong bin tell different stories. A useful trial log would record the choice of bin, each grasp attempt, drops and the eventual destination. It would also record how often the person had to intervene.

Elsewhere in the preview, Persim credits GenRobot’s GR1.8k footage for first-person examples that include loading a dish rack and packing a box. Those clips show how the team processes recordings from homes. The company presents the physical robot trials separately. A reconstructed kitchen scene leaves open whether a hand can unload a rack it has never encountered.

[Sorting demonstration and physical trials](https://persimlabs.ai/blog/announcement/#results) · [First-person household examples](https://persimlabs.ai/blog/announcement/#human2sim-env)

## Where Human2Sim fits in robot learning

Researchers have been finding ways to reuse human video for years. In DexMV, Yuzhe Qin and colleagues recovered the poses of hands and objects, translated the movements into demonstrations for a simulated hand and used them to compare imitation learning algorithms. The project also published simulation and retargeting code.

In 2025, Weirui Ye and colleagues described Video2Policy. They reconstructed tasks from more than 100 videos spanning nine tasks and used a language model to help write rewards for reinforcement learning. Their work tackles a problem that comes up as soon as a lab moves beyond a single carefully prepared scene. Someone has to define what counts as success in each new one.

Persim puts particular emphasis on what happens after the first deployment to a real hand. Its piano chart lets readers see intermediate attempts. A useful comparison would give two teams the same starting motion and training budget, let one adjust its simulator from physical trials and see whether the advantage survives on a second instrument.

[DexMV paper](https://arxiv.org/abs/2108.05877) · [DexMV simulation code](https://github.com/yzqin/dexmv-sim) · [Video2Policy paper](https://arxiv.org/abs/2502.09886)

## What would make a second robot hand cheaper to train?

Persim says it raised the seed round from Spark Capital with participation from Abstract, Sunflower and Ardent. The company is recruiting in Redwood City for work on simulation, reinforcement learning and dexterous manipulation. It is seeking partners who build robot hands, developers of planning models and businesses with video of people performing jobs.

Each group has a different reason to care about reuse. A hand maker wants to know how much work it takes to switch hardware. A planning team needs to know how reliably the hand carries out each command. A business with a library of recordings needs an estimate of how many clips can become working tasks and how many require someone to film the job again.

At launch, Persim offered a waitlist and said its first model and dataset were forthcoming. One revealing test for that release would start with the same pianist’s video and two different robot hands. Publish the time and physical attempts each needs, freeze both controllers, then report every performance on a second keyboard. The most useful number for a factory deciding whether to buy a new hand may be how much of the first hand’s practice it gets to keep.

[Persim’s announcement and partner invitation](https://persimlabs.ai/blog/announcement/#team) · [Company and investors](https://persimlabs.ai/) · [Redwood City research roles](https://persimlabs.ai/join/)

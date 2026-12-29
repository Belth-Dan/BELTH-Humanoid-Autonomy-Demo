# BELTH Universal Autonomy

**One brain. One recovery. One task authority.**

A robot reaches a refrigerator, but its heading is just outside the required range. Should it try to open the door? Another robot stops on its way to a second destination. Once the operator authorises continuation, where should the mission resume?

Dan Simicorescu and BELTH BV developed BELTH Universal Autonomy in Belgium. The software plans and manages robot missions locally. The manufacturer supplies capabilities such as navigation, sensing and manipulation. BELTH plans how to use them, checks the outcome of each action and keeps track of what remains to be done.

One **mission planner**, one **Task Authority** and one **Recovery Manager** coordinate the work across compatible robot platforms. If an action falls short, BELTH uses current observations to decide whether it can correct the problem while preserving the original goal and verified progress.

[Watch the recorded Gazebo mission](https://belth.net/en/humanoid-autonomy-demo) · [Explore two missions](MISSION_EXAMPLES.md) · [Read the results](VALIDATION_RESULTS.md)

## Two simulated missions, one architecture

| Simulation | Operator objective | What BELTH did |
| --- | --- | --- |
| Humanoid manipulation in ROS 2 / Gazebo | Store a yoghurt pot in the refrigerator and leave the door closed. | Detected an arrival heading outside tolerance, corrected the approach through central recovery and verified all six steps after a single START. |
| Genisom M1 in the MATRiX simulator | Visit three destinations in the selected order and return Home. | Preserved verified progress through two deliberately introduced interruptions and verified all four arrivals, including Home. |

**Evidence as of 29 December 2026** · The Gazebo demonstration used development build r68 and completed 6/6 steps. The Genisom M1 ran release candidate 0.1.0rc12 with an M1 adapter. It completed 5/5 steps. The wider session passed [41/42 criteria](VALIDATION_RESULTS.md#why-the-mission-passed-and-one-session-check-did-not), with one issue in the shutdown check. Both missions ran in simulation. **Physical robot validation remains pending.**

## What makes the design universal?

An adapter tells BELTH which capabilities a robot supports and what its sensors can observe. The same mission logic can then work with different controllers, devices and tasks. Each platform still needs its own integration and validation.

Operators use the **BELTH Control Panel** to set goals and follow progress. The M1 simulation used this panel. The earlier Gazebo demonstration used a test interface. Inspection tasks involving simulated images have been exercised separately in offline software tests.

The mission software runs locally without a cloud service, a remote data centre or the training of a new model.

## Technical guide

| Document | What you will find |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | How the planner, Task Authority, Safety permissions, verification and central recovery interact |
| [Validation results](VALIDATION_RESULTS.md) | Simulation results, arrival checks, offline tests and their limits |
| [Mission examples](MISSION_EXAMPLES.md) | Two worked examples, from the operator's request to the final result |
| [Limitations and roadmap](LIMITATIONS_AND_ROADMAP.md) | What remains to be demonstrated, and how physical evaluation would proceed |

## Working with BELTH

Manufacturers and integrators can provide a robot model, software development kit and interface documentation. BELTH offers the first simulation integration free of charge. The current software release executes only in simulation. Supervised physical testing with a partner would require a separate software release, a separate approval and safety measures agreed with that partner. Commercial cooperation is discussed after successful results.

This documentation describes proprietary BELTH technology. It contains no executable runtime, no proprietary source code and no grant of a software licence. Product names identify the platforms evaluated and imply no endorsement by their manufacturers.

**BELTH BV** · Zottegem, Belgium · [belth.net](https://belth.net) · [info@belth.net](mailto:info@belth.net)

© 2026 BELTH BV. All rights reserved.

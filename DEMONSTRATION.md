[← Back to BELTH overview](README.md)

# BELTH — Autonomous Mission Demonstration

## One START. Complete Mission. Verified Results.

On 10 December 2026, BELTH successfully completed a recorded autonomous multi-step mission in ROS 2 / Gazebo.

The objective was to demonstrate mission-level autonomy, capability coordination, central recovery and outcome verification within a single continuous execution.

The physical assignment was selected as a practical test environment for the autonomy architecture.

**The demonstration is about the intelligence coordinating the robot, not the refrigerator itself.**

[**Watch the full DR2 demonstration on the official BELTH website →**](https://belth.net/en/humanoid-autonomy-demo)

## Mission Objectives

The robot was required to:

- Navigate to the refrigerator.
- Open the refrigerator door.
- Collect a yogurt container from the kitchen counter.
- Transport and place the container inside the refrigerator.
- Close the refrigerator door.
- Complete the mission with verified results.

From the supplied structured objectives, BELTH organised a runtime mission consisting of six execution steps.

## Recorded Mission Results

![BELTH DR2 recorded results: 1 START command, 0 additional operator commands, 6/6 verified mission steps, 1 central autonomous recovery, mission duration 18 min 47 sec, final state MISSION DONE](assets/belth-dr2-results.svg)

| Metric | Recorded result |
|---|---|
| Demonstration | DR2 |
| Date | 10 December 2026 |
| Environment | ROS 2 / Gazebo |
| Development build | r68 |
| Operator START commands | 1 |
| Additional operator commands | 0 |
| Verified execution steps | 6/6 |
| Central autonomous recoveries | 1 |
| Mission duration | 18 min 47 sec |
| Final mission state | DONE |

## What Happened During Execution

The initial navigation attempt did not satisfy the required arrival orientation.

BELTH detected the execution failure and selected one central recovery. The affected mission step was resumed from the robot's current state.

The corrected arrival was verified, allowing the original mission to continue without an additional operator command.

The remaining mission steps were subsequently executed and verified.

Additional execution-level adjustments were recorded during the mission. These must not be interpreted as additional central mission recoveries. The recorded central recovery count is one.

## Recorded Mission Timeline

![BELTH DR2 mission timeline from START to MISSION DONE: eleven recorded milestones in elapsed mission time, with the one central recovery highlighted between 00:28 and 00:37](assets/belth-dr2-mission-timeline.svg)

| Mission time | Recorded milestone |
|---|---|
| 00:00 | Mission START accepted |
| 00:28 | Execution failure detected |
| 00:28 | Central recovery selected |
| 00:32 | Mission step resumed |
| 00:37 | Corrected arrival verified |
| 05:14 | Refrigerator opening verified |
| 06:00 | Arrival at collection location verified |
| 12:35 | Object placement verified |
| 12:55 | Arrival for door closing verified |
| 18:38 | Refrigerator closure verified |
| 18:47 | MISSION DONE |

Times are relative to the accepted START command and are rounded down to whole seconds.

## Genuine Recorded Execution

The demonstration is supported by:

- One continuous original simulation recording.
- A complete 4× accelerated presentation with runtime telemetry.
- Timestamped mission events.
- Operator command records.
- Central recovery records.
- Runtime outcome verification records.
- A post-run simulator check confirming the refrigerator door was closed.

The accelerated presentation retains the complete recorded execution.

The telemetry consists of selected and, where necessary, summarised runtime events derived from the original DR2 records, rather than fictional or reconstructed decisions.

## What This Demonstration Establishes

The DR2 execution demonstrates:

- Mission-level organisation of supported capabilities.
- Autonomous progression through multiple execution steps.
- Detection of an unsuccessful execution outcome.
- Central automatic recovery from the current robot state.
- Continuation of the original mission.
- Runtime verification of execution results.
- Successful mission completion without additional operator commands.

## Demonstration Scope and Limitations

DR2 was performed in an isolated r68 development build using the Gazebo development Task Authority rather than the full Orchestrator.

This demonstration does not establish physical robot validation, cross-manufacturer compatibility or universal success across all possible tasks and failure conditions.

Physical robot integration and validation remain the next milestones.

## Why This Matters

Robot manufacturers already develop increasingly capable physical robotic platforms.

BELTH addresses a different challenge: organising those capabilities into complete autonomous missions and maintaining mission continuity when execution does not produce the expected result.

**The robot provides the physical skills. BELTH provides the mission autonomy.**

## Technical Collaboration

BELTH welcomes humanoid robot manufacturers and robotics integrators interested in evaluating this autonomy architecture on their own robotic platforms.

Website: https://www.belth.net

Email: info@belth.net

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](README.md)

[← Back to BELTH overview](README.md)

# BELTH — Universal Mission Recovery

## Intelligence Beyond Successful Execution

A robot's ability to execute a physical action is essential.

Its ability to continue an entire mission when execution does not produce the expected result is equally important.

BELTH addresses this challenge through a central mission-level recovery architecture.

**The original mission remains the objective, even when execution fails.**

## One Central Recovery Architecture

BELTH's recovery architecture is designed to operate across supported robot capabilities and mission types.

Its purpose is to:

- Detect unsuccessful execution outcomes.
- Evaluate the current situation.
- Assess supported corrective alternatives.
- Preserve the original mission objective.
- Continue from the current robot state when safe recovery is possible.
- Verify the corrected outcome.

The architecture is designed to avoid the need for a separate mission-level recovery system for every robot platform or individual task.

## Recorded Central Recovery — DR2

On 10 December 2026, BELTH demonstrated a central automatic recovery during a complete autonomous mission in ROS 2 / Gazebo.

The initial navigation attempt did not satisfy the required arrival orientation.

The mission-level system detected the unsuccessful outcome. BELTH's central recovery system selected one central recovery, and the affected mission step was resumed from the robot's current state.

The corrected arrival was verified before the mission proceeded.

No additional operator command was required.

![The one recorded DR2 central mission recovery in mission time: execution failure detected at 00:28.5, central recovery selected at 00:28.5, mission step resumed at 00:32.0, corrected arrival verified at 00:37.8, MISSION DONE at 18:47.6](assets/belth-central-recovery.svg)

| Mission time | Recorded event |
|---|---|
| 00:28.5 | Execution failure detected |
| 00:28.5 | Central recovery selected |
| 00:32.0 | Mission step resumed |
| 00:37.8 | Corrected arrival verified |
| 18:47.6 | Complete mission successfully verified |

The first four records describe one central recovery, not multiple recoveries.

The recorded mission completed all six execution steps.

**One START. One central automatic recovery. Zero additional operator commands. MISSION DONE.**

## Central Recovery vs. Physical Skill Corrections

BELTH distinguishes between:

- Mission-level decisions.
- Central mission recovery.
- Automatic adjustments within physical capabilities.
- Ordinary execution and sensor feedback.

These are different levels of robotic operation.

Additional corrective actions or recovery-related log entries do not necessarily represent additional central mission recoveries.

The DR2 demonstration recorded exactly one central recovery.

## Mission Continuity

BELTH's architecture is designed to preserve mission objectives and verified progress rather than unnecessarily restart the entire mission after an execution failure.

In DR2, the affected first mission step was resumed from the robot's current state, and the original mission subsequently reached successful completion.

The central recovery architecture is intended to support further recovery scenarios, subject to available capabilities, integration and validation.

## Safety and Operational Boundaries

Autonomous recovery must remain within the supported capabilities and applicable safety constraints of the robotic platform.

When no supported safe corrective action is available, autonomous continuation must not be forced.

## Relevance for Robot Manufacturers

Robot manufacturers provide the physical capabilities of their platforms.

BELTH provides a higher-level autonomy and recovery architecture designed to coordinate those capabilities into complete missions.

This allows manufacturers and integrators to evaluate a common mission-level recovery approach without having to develop every higher-level recovery mechanism independently.

## Validation Status

Central mission recovery has been demonstrated in ROS 2 / Gazebo using the isolated DR2 development build r68.

This recording demonstrates one successful central recovery scenario.

It does not establish recovery performance across every failure condition, task or physical robot platform.

Physical robot validation remains the next milestone.

## Intellectual Property

This document describes the purpose and demonstrated behaviour of BELTH's recovery architecture.

The underlying algorithms, decision mechanisms and software implementation remain proprietary.

**One central mission autonomy. One universal recovery architecture.**

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](README.md)

[← Back to BELTH overview](../README.md)

# BELTH — DR2 Outcome Record

## Six Execution Steps. Verified Results.

This document records the verified outcomes of the DR2 mission of 10 December 2026 in ROS 2 / Gazebo.

It contains selected evidence, not the complete internal records. See [DR2 Public Technical Evidence](DR2-EVIDENCE.md).

## Recorded Step Outcomes

| Step | Mission step | Elapsed mission time | Recorded result |
|---|---|---|---|
| 1 | Navigation to the refrigerator | 00:37.8 | Arrived and verified, after the central recovery |
| 2 | Opening the refrigerator door | 05:14.2 | Done and verified |
| 3 | Navigation to the collection location | 06:00.9 | Arrived and verified |
| 4 | Collecting the object and placing it in the refrigerator | 12:35.1 | Done and verified |
| 5 | Navigation to the door-closing position | 12:55.7 | Arrived and verified |
| 6 | Closing the refrigerator door | 18:38.3 | Done and verified |
| — | Mission completion | 18:47.6 | MISSION DONE. Final mission state DONE. |

All times are elapsed mission time, measured from the accepted START command. They are not playback times of the 4× presentation.

## How to Read the Fragments

| Label | Meaning |
|---|---|
| Verbatim fragment | Text reproduced exactly as recorded. |
| Redacted fragment | Text reproduced as recorded, with confidential details replaced by `[redacted]`. |
| Summary of recorded event | A description of a recorded event in BELTH's own words. No text is quoted. |

## Four Levels of Verification

The records distinguish four levels.

| Level | What it is |
|---|---|
| Robot-side observation | A reading made by the robot's own sensors during the mission. |
| Capability outcome verification | The check of a capability's result, as reported in recorded mission messages. |
| Mission-level verification | The mission level verifying the intended outcome after the capability reported success, and verifying the mission at completion. |
| Post-run simulator verification | A separate reading of the simulator's own record after the session. |

Capability-level and mission-level verification are not fully independent measurements. Both rely on the robot-side observations.

## 1. Robot-Side Observations

**Redacted fragment** (step 2, elapsed mission time 05:14.0)

```text
the door stands at [redacted]: opened
```

**Verbatim fragment** (step 4, elapsed mission time 12:31.3)

```text
object on the shelf: placed
```

**Verbatim fragment** (step 6, elapsed mission time 18:30.4)

```text
closure verdict: closed
```

These observations were made by the robot's own sensors from its current position. They are the information on which the verification levels below rely.

## 2. Capability Outcome Verification

The lines beginning with "done and verified by its own check" are recorded mission messages about the verification of a capability.

**Verbatim fragment** (step 2, elapsed mission time 05:14.2)

```text
done and verified by its own check: the door was opened; the base stands clear of it
```

**Verbatim fragment** (step 4, elapsed mission time 12:35.1)

```text
done and verified by its own check: the object stands on the shelf
```

**Redacted fragment** (step 6, elapsed mission time 18:38.3)

```text
done and verified by its own check: [redacted]
```

Summary of recorded event: the redacted part of the step 6 message records that the door was closed.

**Redacted fragment** (steps 1, 3 and 5, elapsed mission times 00:37.8, 06:00.9 and 12:55.7)

```text
arrived and verified: [redacted]
```

For the three navigation steps the records contain one arrival verification entry per step. They do not contain separate capability-level and mission-level entries for an arrival.

## 3. Mission-Level Verification

**Redacted fragment** (steps 2, 4 and 6, elapsed mission times 05:14.1, 12:35.1 and 18:38.3)

```text
after the capability [redacted] reported success, the outcome [redacted] is verified in the current state [redacted]
```

A capability reporting success and its intended outcome being verified are recorded as distinct events. They are not fully independent measurements.

Summary of recorded event: at mission completion, at 18:47.5, the closed-door outcome was verified once more in the current state before the mission was declared complete.

**Verbatim fragment** (mission completion, elapsed mission time 18:47.6)

```text
MISSION DONE: every step of the plan was executed and its result verified (6 steps)
```

**Verbatim fragment** (Task Authority state record, elapsed mission time 18:47.6)

```text
RUNNING -> DONE: MISSION DONE: every step of the plan was executed and its result verified
```

## 4. Post-Run Simulator Verification

**Verbatim fragment** (internal evidence summary, check after the run)

```text
the simulator's own record of the door at the end of the session: 0.0 degrees
```

**Verbatim fragment** (internal evidence summary, description of that check)

```text
the simulator's own record; never given to the robot
```

This separate simulator check confirmed that the refrigerator door was closed.

It did not independently confirm all six mission steps. The other step outcomes rest on the robot-side observations and the verification levels described above.

## What Has Been Redacted

The redacted parts contain measured values, positions, tolerance values, internal capability and outcome identifiers, sensor details and the description of a motion sequence.

## Scope

This record documents the outcomes of one recorded mission in an isolated ROS 2 / Gazebo development build, r68.

All verification during the run was performed by BELTH's own system. The post-run simulator check was performed by BELTH after the session.

It does not constitute an independently reproducible software test or an external certification.

Physical robot validation remains the next milestone.

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](../README.md)

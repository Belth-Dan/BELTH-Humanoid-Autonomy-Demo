[← Back to BELTH overview](../README.md)

# BELTH — DR2 Runtime Extracts

## Selected Runtime Records

This document presents selected runtime records of the DR2 mission of 10 December 2026 in ROS 2 / Gazebo.

The extracts are limited to the accepted START, the recorded central recovery and MISSION DONE.

They are selected evidence. They are not the complete internal log. See [DR2 Public Technical Evidence](DR2-EVIDENCE.md).

## How to Read the Extracts

| Label | Meaning |
|---|---|
| Verbatim fragment | Text reproduced exactly as recorded. |
| Redacted fragment | Text reproduced as recorded, with confidential details replaced by `[redacted]`. |
| Summary of recorded event | A description of a recorded event in BELTH's own words. No text is quoted. |

Each fragment reproduces the message text of one record, or a part of it.

All times are elapsed mission time, measured from the accepted START command. They are not playback times of the 4× presentation.

## Event Categories

| Category | Meaning in this document |
|---|---|
| Central mission autonomy | Mission-level organisation of the steps, progression from step to step and checking of step outcomes. |
| Central recovery | The mission-level recovery decision taken after an unsuccessful step outcome. DR2 recorded exactly one. |
| Physical capabilities | Navigation, door opening, object handling and door closing as executed by the robot's capabilities, including automatic adjustments within them. |
| Ordinary execution feedback | Progress, status and sensor messages, and communication heartbeats. |

## 1. Mission START Accepted

| Property | Record |
|---|---|
| Elapsed mission time | 00:00.0 |
| Decision authority or event category | Operator command, acknowledged by the Task Authority |

**Selected runtime evidence — Verbatim fragment** (Task Authority command record)

```text
start accepted: Mission by a runtime plan: started
```

**Selected runtime evidence — Verbatim fragment** (Task Authority state record)

```text
IDLE -> RUNNING: Mission by a runtime plan
```

**Observed result.** The mission state changed from IDLE to RUNNING. Execution of the first mission step began at 00:00.0.

## 2. Execution Failure Detected

| Property | Record |
|---|---|
| Elapsed mission time | 00:28.5 |
| Decision authority or event category | Central mission autonomy: check of the step outcome |

**Selected runtime evidence — Redacted fragment** (mission execution record)

```text
the mission stops here ([redacted]): from where the base arrived [redacted] the step is not finished: [redacted]
```

Summary of recorded event: the redacted part records that the arrival orientation was outside the required tolerance.

**Observed result.** The arrival of the first mission step, navigation to the refrigerator, was not accepted as finished. Execution stopped at this step.

## 3. Central Recovery Selected

| Property | Record |
|---|---|
| Elapsed mission time | 00:28.5 |
| Decision authority or event category | Central recovery: decision of the Task Authority's central recovery |

**Selected runtime evidence — Redacted fragment** (central recovery record, warning level)

```text
[redacted] stopped ([redacted]): from where the base arrived [redacted] the step is not finished: [redacted] Automatic recovery: [redacted]
```

Summary of recorded event: the Task Authority's published state recorded one recovery chosen from 00:28.7 and one recovery made from 00:32.0. Both counts remained one until the final state. The final saved state records one recovery chosen, one attempted, one made and none refused.

**Observed result.** One central recovery was selected for the affected step. No operator command was involved.

This record is the central recovery decision. The mission execution that followed it is recorded separately in section 4.

## 4. Mission Step Resumed

| Property | Record |
|---|---|
| Elapsed mission time | 00:32.0 |
| Decision authority or event category | Central mission autonomy: mission-level execution following the central recovery decision |

**Selected runtime evidence — Redacted fragment** (mission execution record)

```text
continuing the mission at [redacted], made again from where the base stands; the steps before it are kept: none
```

**Observed result.** The affected first step was started again from the robot's current position. The original mission continued. Because the affected step was the first step, there were no earlier steps to keep.

This record is mission-level execution following the central recovery decision. It is not a second recovery decision.

## 5. Corrected Arrival Verified

| Property | Record |
|---|---|
| Elapsed mission time | 00:37.8 |
| Decision authority or event category | Central mission autonomy: check of the step outcome |

**Selected runtime evidence — Redacted fragment** (mission execution record)

```text
arrived and verified: [redacted]
```

**Observed result.** The corrected arrival was accepted. The first mission step was recorded as arrived and verified.

## 6. Autonomous Mission Continuation

| Property | Record |
|---|---|
| Elapsed mission time | 00:37.8 |
| Decision authority or event category | Central mission autonomy: progression to the next step |

Summary of recorded event: the record of the second mission step, opening the refrigerator door, begins at 00:37.8, directly after the verified arrival. The Task Authority acknowledged no operator command between the accepted START and mission completion.

**Observed result.** The mission proceeded to the next step without an operator command. The remaining steps are documented in the [Outcome Record](DR2-OUTCOME-RECORD.md).

## 7. MISSION DONE

| Property | Record |
|---|---|
| Elapsed mission time | 18:47.6 |
| Decision authority or event category | Central mission autonomy: mission-level verification, followed by the Task Authority's state change |

**Selected runtime evidence — Verbatim fragment** (mission execution record)

```text
MISSION DONE: every step of the plan was executed and its result verified (6 steps)
```

**Selected runtime evidence — Verbatim fragment** (Task Authority state record)

```text
RUNNING -> DONE: MISSION DONE: every step of the plan was executed and its result verified
```

**Observed result.** All six execution steps were recorded as executed and verified. The mission state changed from RUNNING to DONE, 18 min 47 sec after the accepted START.

## Records Not Presented as Central Recovery

Summary of recorded event: additional arrival adjustments were recorded during the mission. They do not demonstrate separate central recovery decisions.

Automatic adjustments within the physical capabilities are a separate category. They are not reproduced here.

Ordinary sensor feedback is a further separate category. It is not reproduced here.

The recorded central recovery count remains one.

## What Has Been Redacted

The redacted parts contain internal step and status identifiers, positions, measured values, tolerance values and the description of the selected corrective action.

No log line in this document has been invented or reworded.

## Scope

These extracts document one recorded mission in an isolated ROS 2 / Gazebo development build, r68.

They do not constitute an independently reproducible software test or an external certification.

Physical robot validation remains the next milestone.

BELTH's autonomy software, algorithms and internal decision mechanisms remain proprietary.

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](../README.md)

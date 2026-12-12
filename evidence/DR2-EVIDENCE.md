[← Back to BELTH overview](../README.md)

# BELTH — DR2 Public Technical Evidence

## Demonstration Reference

| Property | Recorded information |
|---|---|
| Demonstration | DR2 |
| Date | 10 December 2026 |
| Environment | ROS 2 / Gazebo |
| Isolated development build | r68 |
| Mission duration | 18 min 47 sec |
| Final mission state | DONE |

## Purpose of the Public Evidence

The public evidence allows reviewers to trace the central statements about the DR2 demonstration back to records made during the recorded run:

- One accepted START command.
- Zero additional operator commands.
- One central automatic recovery.
- Six verified execution steps.
- Final mission state DONE.

## Selected Evidence, Not the Complete Package

The public documents contain selected evidence extracts.

They do not contain the complete internal evidence package. Complete logs, recorded state files, archives and configuration files are not published.

The complete internal evidence package remains confidential.

| Public evidence document | Content |
|---|---|
| [Runtime Extracts](DR2-RUNTIME-EXTRACTS.md) | Selected runtime records of the START, the central recovery and MISSION DONE |
| [Operator Record](DR2-OPERATOR-RECORD.md) | Operator commands, heartbeats and their confirmation |
| [Outcome Record](DR2-OUTCOME-RECORD.md) | The six verified execution steps and the final mission state |

## How Evidence Is Presented

Every item of evidence in these documents is labelled as one of three kinds:

| Label | Meaning |
|---|---|
| Verbatim fragment | Text reproduced exactly as recorded. |
| Redacted fragment | Text reproduced as recorded, with confidential details replaced by `[redacted]`. |
| Summary of recorded event | A description of a recorded event in BELTH's own words. No text is quoted. |

Each fragment reproduces the message text of one record, or a part of it. Other fields of the record, such as internal identifiers, are not reproduced.

All times are elapsed mission time, measured from the accepted START command. They are not playback times of the 4× presentation.

## How the Records Relate to Each Other

**Original recording.** One continuous recording of the simulation at its original timing. The capture draws the wall-clock time into every frame. The recording begins before the START and ends after mission completion.

**Accelerated presentation.** The same recording from its first frame to its last, played at 4× speed, with selected and, where necessary, summarised runtime events shown beside it. No interval is skipped.

**Runtime events.** Events time-stamped by the system during the run. Each entry carries a wall-clock time. Because the same clock is visible in the recording, an event can be related to the footage.

**Operator records.** The operator tool's own log of what it sent, and the Task Authority's record of what it acknowledged.

**Outcome verification.** The results recorded for each execution step and at mission completion.

**Post-run simulator check.** A separate reading of the simulator's own record after the session. It was not available to the robot during the mission.

The telemetry shown in the public presentation consists of selected and, where necessary, summarised runtime events derived from the original DR2 records. These summaries are not verbatim log lines. They are distinct from the verbatim and redacted evidence extracts in the documents listed above.

## Internal Evidence Integrity

The internal evidence package contains a SHA-256 checksum record.

In BELTH's internal verification, 26 of 26 listed files matched their recorded SHA-256 reference values.

Checksums help establish whether files remain unchanged relative to their recorded reference values. They do not independently establish the correctness of every technical claim.

This integrity check applies to the internal evidence package. It is not a checksum of the public documents.

## Limitations of the Evidence

The evidence documents one recorded mission in an isolated ROS 2 / Gazebo development environment.

DR2 used the Gazebo development Task Authority rather than the full Orchestrator.

The records were produced by BELTH's own system and tools during the run.

The selected information does not constitute an independently reproducible software test or an external certification.

It does not establish:

- Physical robot validation.
- Cross-manufacturer compatibility.
- Performance across every possible task or failure condition.
- Industrial safety certification.
- Independent reproduction of BELTH's proprietary software.

## Physical Robot Validation Pending

DR2 was performed in simulation.

Physical robot validation has not yet been performed and remains the next milestone.

## Confidentiality

BELTH's autonomy software, algorithms, internal decision mechanisms, configuration and implementation details remain proprietary.

The selected evidence is limited to what is needed to support the statements listed above.

Additional technical evaluation may be discussed directly with qualified OEM and integration partners.

## Contact

BELTH BV — Belgium

Website: https://www.belth.net

Email: info@belth.net

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](../README.md)

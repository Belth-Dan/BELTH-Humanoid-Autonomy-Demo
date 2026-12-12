[← Back to BELTH overview](README.md)

# BELTH — Technical Evidence and Verification

## Demonstrated Technology. Recorded Execution. Verified Results.

BELTH's DR2 demonstration is supported by recorded simulation footage, timestamped runtime events, operator command records and outcome verification records.

The purpose of this evidence is to provide technical transparency and allow reviewers to assess the demonstrated behaviour of BELTH's mission-level autonomy.

## Demonstration Reference

| Property | Recorded information |
|---|---|
| Demonstration | DR2 |
| Date | 10 December 2026 |
| Environment | ROS 2 / Gazebo |
| Development build | r68 |
| Mission duration | 18 min 47 sec |
| Final mission status | DONE |

## Evidence Sources

The original internal evidence package contains:

- A continuous recording of the complete simulation execution.
- A complete accelerated presentation with recorded runtime telemetry.
- Timestamped mission events.
- Operator command records.
- Central recovery records.
- Outcome verification records.
- Recorded task states.
- Post-run simulator verification information.
- File integrity checksums.

Selected, reviewed evidence is provided through this public showcase.

The complete internal evidence package remains confidential.

## Explore the Recorded Technical Evidence

The DR2 demonstration is supported by selected, verified records of actual mission execution.

| Evidence | Description |
|---|---|
| [DR2 Technical Evidence](evidence/DR2-EVIDENCE.md) | Evidence overview, integrity and validation scope |
| [Runtime Extracts](evidence/DR2-RUNTIME-EXTRACTS.md) | Recorded mission decisions, central recovery and autonomous continuation |
| [Operator Record](evidence/DR2-OPERATOR-RECORD.md) | One START and zero additional operator commands |
| [Outcome Record](evidence/DR2-OUTCOME-RECORD.md) | Six verified execution steps and final mission completion |

The public evidence contains selected and, where necessary, redacted records. BELTH's proprietary software and implementation remain confidential.

## Operator Command Verification

The operator tool recorded the following command and heartbeat statistics. The accepted START and absence of additional acknowledged commands are also supported by the Task Authority records. The heartbeat count originates from the operator tool's own log.

| Command information | Recorded result |
|---|---|
| START commands | 1 |
| Additional operator commands | 0 |
| Automatic communication heartbeats | 1,102 |

The separate command recorder captured no command messages and therefore provides no independent confirmation of the heartbeat count.

Communication heartbeats maintain the operator connection. They are not additional task instructions or corrective commands.

The recorded mission progressed to completion without requiring another operator command.

## Runtime Outcome Verification

BELTH's mission-level architecture evaluates execution outcomes using information provided by supported robot capabilities and their verification mechanisms.

The DR2 records contain verification of:

- Successful navigation outcomes.
- Refrigerator opening.
- Object placement on the intended shelf.
- Refrigerator closure.
- Successful mission completion.

A capability reporting successful execution and its intended outcome being verified are distinct concepts within the autonomy architecture.

## Central Recovery Verification

The recorded DR2 mission contains exactly one central recovery.

The execution failure was detected and the central recovery was selected at 00:28.5. The affected mission step was resumed from the robot's current state at 00:32.0, and the corrected arrival was verified at 00:37.8 before execution continued.

Additional execution-level adjustments and recovery-related log entries are not counted as additional central mission recoveries.

## Post-Run Simulator Verification

A separate check of the simulator's recorded state after execution confirmed that the refrigerator door was closed.

This post-run simulator check is distinct from the robot-side observations used during mission execution.

The simulator recorded the final door angle as 0.0 degrees.

This check provides additional confirmation of the final door state. It is not presented as an independent verification of every mission outcome or as third-party certification.

## Recording Integrity

The accelerated demonstration is derived from the continuous original recording.

Selected and, where necessary, summarised runtime events derived from the original DR2 records accompany the accelerated footage to illustrate the actual mission progression.

The original evidence package includes SHA-256 checksums for file integrity verification.

Checksums help establish whether files remain unchanged relative to their recorded reference values. They do not independently establish the correctness of every technical claim.

## Scope of the Evidence

The available evidence documents one complete autonomous mission in an isolated ROS 2 / Gazebo development environment.

It supports the demonstrated mission organisation, execution verification, central recovery and autonomous continuation observed in DR2.

It does not establish:

- Physical robot validation.
- Cross-manufacturer compatibility.
- Performance across every possible task or failure condition.
- Industrial safety certification.
- Independent reproduction of BELTH's proprietary software.

## Confidentiality and Technical Evaluation

BELTH's autonomy software, algorithms, internal decision mechanisms, configuration and implementation details remain proprietary.

This public showcase provides selected technical evidence without disclosing the underlying software.

Additional technical evaluation may be discussed directly with qualified OEM and integration partners.

## Contact

BELTH BV — Belgium

Website: https://www.belth.net

Email: info@belth.net

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](README.md)

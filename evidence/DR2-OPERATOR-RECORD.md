[← Back to BELTH overview](../README.md)

# BELTH — DR2 Operator Record

## One START. No Further Operator Commands.

This document records the operator interaction during the DR2 mission of 10 December 2026 in ROS 2 / Gazebo.

It separates what the operator tool reported from what the Task Authority confirmed.

It contains selected evidence, not the complete internal records. See [DR2 Public Technical Evidence](DR2-EVIDENCE.md).

## Summary

| Recorded item | Result | Reported by | Confirmed by the Task Authority |
|---|---|---|---|
| Accepted START commands | 1 | Operator tool | Yes. One START acknowledged as accepted. |
| Additional operator commands | 0 | Operator tool | Yes. No other command acknowledged. |
| Automatic communication heartbeats | 1,102 | Operator tool | No. The count is reported by the operator tool only. |
| Final mission state | DONE | Task Authority | Published by the Task Authority itself. |

In DR2 the START was issued through a test operator tool. The single START carried the structured mission objectives.

## How to Read the Fragments

| Label | Meaning |
|---|---|
| Verbatim fragment | Text reproduced exactly as recorded. |
| Redacted fragment | Text reproduced as recorded, with confidential details replaced by `[redacted]`. |
| Summary of recorded event | A description of a recorded event in BELTH's own words. No text is quoted. |

## Reported by the Operator Tool

The following fragments come from the operator tool's own log.

**Redacted fragment** (operator tool log, at the START)

```text
START SENT - one message, id [redacted]; nothing but the heartbeat is sent after it
```

**Verbatim fragment** (operator tool log, at the START)

```text
Answer: ACCEPTED - Mission by a runtime plan: started
```

**Verbatim fragment** (operator tool log, after mission completion)

```text
FINAL RESULT: DONE - MISSION DONE: every step of the plan was executed and its result verified
```

**Verbatim fragment** (operator tool log, after mission completion)

```text
sent by this tool: 1 START, 1102 heartbeats, 0 other commands
```

## Confirmed by the Task Authority

The following records come from the Task Authority, not from the operator tool.

**Verbatim fragment** (Task Authority command record, elapsed mission time 00:00.0)

```text
start accepted: Mission by a runtime plan: started
```

**Verbatim fragment** (internal evidence summary of the Task Authority's acknowledgements)

```text
operator commands acknowledged by the Task Authority: START 1, others 0
```

**Verbatim fragment** (internal evidence summary of the Task Authority's published state)

```text
FINAL STATE PUBLISHED BY THE TASK AUTHORITY: DONE
```

Summary of recorded event: every recorded snapshot of the Task Authority's published state after the START was accepted lists exactly one acknowledged operator command, the accepted START. The final saved state lists the same single acknowledgement.

## Communication Heartbeats

Communication heartbeats maintain the operator connection. They are not task instructions or corrective commands.

The count of 1,102 heartbeats originates from the operator tool's own log.

The Task Authority records do not contain a heartbeat count.

## Separate Command Recorder

A separate listen-only recorder was set up to capture command messages.

**Redacted fragment** (internal evidence summary of the command recorder)

```text
command messages heard on [redacted] by the listen-only recorder, by kind: {}
```

Summary of recorded event: the recorder's command record is empty.

The separate command recorder captured no command messages. It therefore provides no independent confirmation of the heartbeat count.

The accepted START is established by the Task Authority's acknowledgement and the operator tool's log, not by this recorder.

## What Has Been Redacted

The redacted parts contain an internal command identifier and an internal communication channel name.

## Scope

This record documents the operator interaction of one recorded mission in an isolated ROS 2 / Gazebo development build, r68.

It does not constitute an independently reproducible software test or an external certification.

Physical robot validation remains the next milestone.

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](../README.md)

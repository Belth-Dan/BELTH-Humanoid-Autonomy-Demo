![BELTH — Humanoid robot intelligence. Universal autonomy. Complete missions.](assets/belth-header.svg)

# BELTH — Universal Humanoid Autonomy

### THE ROBOT PROVIDES THE PHYSICAL SKILLS. BELTH PROVIDES THE AUTONOMY.

BELTH BV is a Belgian technology company that has developed a universal, locally operating mission-level autonomy and recovery architecture for humanoid robots.

Our technology is designed to transform supported robot capabilities into complete autonomous missions.

[**BELTH Universal Autonomy · Architecture, mission examples and validation results →**](docs/universal-autonomy/README.md)

## Watch BELTH Autonomy in Action

[**Watch the full DR2 demonstration on the official BELTH website →**](https://belth.net/en/humanoid-autonomy-demo)

One START. Six verified mission steps. One central autonomous recovery. Zero additional operator commands.

## One Mission Autonomy. One Universal Recovery Architecture.

The robot manufacturer provides the physical capabilities.

BELTH provides the intelligence that coordinates them:

- Mission planning and organisation.
- Autonomous capability coordination.
- Runtime outcome verification.
- Execution failure detection.
- Evaluation of supported corrective actions.
- Mission continuation from the current robot state when safe recovery is possible.

The autonomy system operates locally without requiring a cloud connection, a data centre or the training of a new model.

![BELTH Autonomy Architecture — conceptual overview: operator mission objectives, the BELTH Autonomy Brain and OEM robot capabilities](assets/belth-autonomy-architecture.svg)

## From Individual Skills to Complete Missions

A robot's ability to navigate, grasp or manipulate an object is only part of the challenge.

Coordinating those capabilities into a complete mission, verifying their results and responding to execution failures requires a higher level of autonomy.

That is what BELTH has developed.

## Demonstrated Results

**BELTH DR2 — 10 December 2026**

![BELTH DR2 recorded results: 1 START command, 0 additional operator commands, 6/6 verified mission steps, 1 central autonomous recovery, mission duration 18 min 47 sec, final state MISSION DONE](assets/belth-dr2-results.svg)

| Metric | Recorded result |
|---|---|
| Environment | ROS 2 / Gazebo |
| Development build | r68 |
| Operator START commands | 1 |
| Additional operator commands | 0 |
| Verified mission steps | 6/6 |
| Central autonomous recoveries | 1 |
| Mission duration | 18 min 47 sec |
| Final status | MISSION DONE |

During execution, BELTH detected that the robot's arrival orientation did not satisfy the required tolerance.

The central recovery system selected one central recovery, and the affected mission step was resumed from the robot's current state. The corrected arrival was verified, and the original mission continued without an additional operator command.

![The one recorded DR2 central mission recovery in mission time: execution failure detected at 00:28.5, central recovery selected at 00:28.5, mission step resumed at 00:32.0, corrected arrival verified at 00:37.8, MISSION DONE at 18:47.6](assets/belth-central-recovery.svg)

Additional execution-level adjustments were recorded during the mission. These are not counted as additional central mission recoveries. DR2 recorded exactly one central recovery.

## Demonstration and Technical Evidence

The public demonstration presents the complete recorded simulation at 4× speed, accompanied by selected and, where necessary, summarised runtime events derived from the original DR2 records.

Selected technical evidence accompanies the demonstration in this showcase to provide transparency and traceability.

The demonstration was performed using an isolated Gazebo development build.

Physical robot validation and integration across different manufacturers' platforms remain the next milestones.

## Explore the Recorded Technical Evidence

The DR2 demonstration is supported by selected, verified records of actual mission execution.

| Evidence | Description |
|---|---|
| [DR2 Technical Evidence](evidence/DR2-EVIDENCE.md) | Evidence overview, integrity and validation scope |
| [Runtime Extracts](evidence/DR2-RUNTIME-EXTRACTS.md) | Recorded mission decisions, central recovery and autonomous continuation |
| [Operator Record](evidence/DR2-OPERATOR-RECORD.md) | One START and zero additional operator commands |
| [Outcome Record](evidence/DR2-OUTCOME-RECORD.md) | Six verified execution steps and final mission completion |

The public evidence contains selected and, where necessary, redacted records. BELTH's proprietary software and implementation remain confidential.

## Explore BELTH Technology

| Documentation | Overview |
|---|---|
| [Technology](TECHNOLOGY.md) | Universal mission-level autonomy architecture |
| [Demonstration](DEMONSTRATION.md) | Recorded DR2 mission and execution timeline |
| [Central Recovery](RECOVERY.md) | Demonstrated mission-level failure recovery |
| [Technical Verification](VERIFICATION.md) | Recorded evidence and verification methods |
| [Partnerships](PARTNERSHIP.md) | OEM and robotics integration opportunities |
| [Copyright and IP](COPYRIGHT.md) | Proprietary technology and intellectual property |

## Technology Partnership

BELTH is looking for collaboration with humanoid robot manufacturers, robotics integrators and companies deploying robotic systems.

Our proposed OEM collaboration:

1. The partner provides the robot model, SDK and integration information.
2. BELTH performs the initial simulation integration free of charge.
3. Physical testing follows with the partner.
4. Commercial cooperation is discussed only after successful results.

**Your robot. Your physical capabilities. BELTH's autonomy.**

## About This Repository

This repository is a public technical showcase, not an open-source software project.

BELTH's autonomy software, algorithms and implementation remain proprietary.

No executable autonomy software, source code or software licence is provided.

## Contact

**BELTH BV — Belgium**

Website: https://www.belth.net

Email: info@belth.net

Copyright © 2026 BELTH BV. All rights reserved.

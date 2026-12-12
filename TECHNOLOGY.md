[← Back to BELTH overview](README.md)

# BELTH — Universal Autonomy Technology

## Beyond Individual Robot Skills

Navigation, perception, grasping and manipulation are essential robotic capabilities.

However, executing individual capabilities is not the same as autonomously completing an entire mission.

BELTH addresses this challenge through a universal mission-level autonomy and recovery architecture designed to operate above the robot's supported physical capabilities.

## Division of Responsibilities

![BELTH Autonomy Architecture — conceptual overview: operator mission objectives, the BELTH Autonomy Brain and OEM robot capabilities](assets/belth-autonomy-architecture.svg)

| Robot Manufacturer | BELTH |
|---|---|
| Physical robot platform | Mission-level autonomy |
| Navigation capabilities | Mission organisation |
| Manipulation capabilities | Capability coordination |
| Sensors and perception | Outcome verification |
| Robot SDK and interfaces | Failure evaluation |
| Supported physical actions | Central mission recovery |

BELTH is designed to complement the manufacturer's existing technology, not replace it.

## Central Mission Autonomy

BELTH organises mission objectives into coordinated execution using the capabilities available on the robotic platform.

The autonomy system manages:

- Mission objectives.
- Capability selection and coordination.
- Execution progress.
- Runtime outcome verification.
- Mission continuity.

The objective is not simply to execute commands, but to achieve verified mission outcomes.

## Universal Recovery Architecture

Physical execution does not always produce the expected result.

BELTH's central recovery architecture is designed to:

- Detect and evaluate execution failures.
- Assess the current robot state.
- Evaluate supported corrective alternatives.
- Preserve the original mission objective.
- Continue execution when safe recovery is possible.

When no supported safe recovery is available, autonomous continuation must not be forced.

Central mission recovery is distinct from corrective behaviour implemented internally within individual physical robot skills.

## Local Autonomy

BELTH's autonomy architecture operates locally.

It does not require:

- A cloud connection.
- A remote data centre.
- Training a new AI model to run the autonomy system.

This architecture is intended to support local deployment, operational independence and integration with existing robotic platforms.

## Designed for Platform Independence

BELTH is designed around the separation between mission intelligence and physical robot capabilities.

The central autonomy and recovery architecture is intended to remain consistent across supported robot platforms and mission types.

Individual platforms require integration with their available capabilities, SDK, feedback mechanisms and safety constraints.

Platform independence is an architectural objective. Cross-manufacturer physical validation has not yet been completed.

## Operator Interaction

The BELTH Control Panel is designed to provide operators with an interface for mission management, execution monitoring and operator intervention when required.

The objective is to make mission-level robot operation accessible without requiring operators to programme individual physical movements.

## Demonstrated Technology

BELTH has demonstrated mission-level execution, outcome verification and central automatic recovery in ROS 2 / Gazebo.

The recorded DR2 demonstration used an isolated development build and completed six mission steps with one START command and zero additional operator commands.

Physical robot integration and validation are the next milestones.

## Integration Opportunities

BELTH is seeking technical collaboration with humanoid robot manufacturers and robotics integrators interested in extending their platforms with mission-level autonomy.

**One central mission autonomy. One universal recovery architecture.**

**Your robot. Your physical capabilities. BELTH's autonomy.**

## Intellectual Property

This document describes BELTH's technology at a conceptual level only.

The underlying software, algorithms, internal decision mechanisms and implementation remain proprietary.

Copyright © 2026 BELTH BV. All rights reserved.

[← Back to BELTH overview](README.md)

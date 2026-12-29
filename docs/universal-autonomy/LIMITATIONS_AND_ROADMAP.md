[Overview](README.md) · [Architecture](ARCHITECTURE.md) · [Validation results](VALIDATION_RESULTS.md) · [Mission examples](MISSION_EXAMPLES.md)

# Limitations and roadmap

**Status as of 29 December 2026** — Results from simulation and from offline software tests are available. No physical validation, physical deployment or production approval is claimed.

## What the evidence supports

| Question | Current boundary |
| --- | --- |
| Will the same autonomy work on every robot? | The architecture is designed for reuse across manufacturers. Each platform still needs a compatible adapter, declared capabilities, truthful observations and its own validation. |
| Can BELTH recognise any new skill automatically? | The runtime rechecks the availability of known capabilities. A previously unknown skill needs a defined meaning, interface and verifiable outcome before it can be used. |
| Does every mission recover automatically? | Recovery depends on the available evidence and on permitted corrective actions. A mission remains suspended when safe continuation cannot be established. |
| Is the operator interface the same in both demonstrations? | DR2 used a test operator tool. The M1 simulation used the BELTH Control Panel. The published DR2 video does not show the M1 mission. |
| Was camera inspection demonstrated on M1? | No. The reported MATRiX mission concerned navigation. Separate software checks exercised image handling with simulated data sources. |
| How accurate is physical navigation? | Not yet measured. The four M1 arrivals come from a single simulation session. Repeatability and physical accuracy remain unmeasured. |
| What do the offline results establish about performance at scale? | The reported acceptance checks do not establish long-duration reliability, sustained performance under load or behaviour with several robots or mixed software versions. |
| Does BELTH provide a certified emergency stop? | No. BELTH's software inhibits a restart after an emergency stop and refuses to start without the required permissions, but none of these mechanisms is a Safety function. Independent robot and site safeguards must provide and validate physical protection. |
| Can the operator describe any task in ordinary language? | No. The demonstrated runtime accepts structured objectives. General natural-language input and automatic route optimisation are outside the demonstrated scope. |

## Physical integration preparation

For the M1 integration, isolated SDK initialisation, simulated interface checks and communication tests have been reported complete (see [Validation results](VALIDATION_RESULTS.md), section 4). A connection to an actual robot, native host compatibility, controller behaviour and physical Safety interfaces still require confirmation. Release candidate 0.1.0rc12 requires an explicit declaration of simulated command authority. It does not authorise physical execution.

| Proposed stage | Evidence needed to proceed |
| --- | --- |
| Confirm the platform | Identify the robot, firmware, supported commands, feedback, map frames and operating constraints. |
| Establish protection and control | Confirm exclusive command authority, independent protection, standstill feedback, restart conditions and the responses to loss of communication or power. |
| Authorise a bounded evaluation | Agree the site, test scope, supervision, criteria and stop conditions with the responsible parties. A separate physical authorisation is required. |
| Evaluate individual capabilities | Check outcomes against physical observations and assess variability under controlled conditions. |
| Evaluate complete missions | Measure progression, interruptions and recovery over repeated trials. Report the exact conditions, failures and limitations. |

The schedule depends on the platform and the test environment. A planned trial is not a completed validation. No date and no commercial deployment are guaranteed.

## Longer-term direction

BELTH aims to simplify the integration of new capabilities while keeping one central planner, one Task Authority and one Recovery Manager. Future work includes capability descriptions that are easier to validate, compatibility management across versions, and a consistent presentation of supported tasks to operators.

These items describe development goals. They do not claim that a third-party installer, unrestricted runtime extensions or a marketplace is available today.

[Contact BELTH](mailto:info@belth.net) · [Recorded Gazebo demonstration](https://belth.net/en/humanoid-autonomy-demo)

© 2026 BELTH BV. All rights reserved.

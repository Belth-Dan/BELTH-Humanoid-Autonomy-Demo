[Overview](README.md) · [Mission examples](MISSION_EXAMPLES.md) · [Validation results](VALIDATION_RESULTS.md) · [Limitations](LIMITATIONS_AND_ROADMAP.md)

# How BELTH governs a mission

An operator asks for an outcome. Each execution is an attempt to achieve it. BELTH records both. A cancelled drive stays cancelled even if a fresh observation later shows that the robot reached its destination. A later interruption does not erase an earlier verified step.

## Decision and feedback paths

The Control Panel sends the operator's goals to BELTH. The planner uses the capabilities declared by the robot manufacturer (OEM). Every action passes through the **Task Authority**, which checks Safety permissions, exclusive command authority and release of the previous execution.

```mermaid
flowchart TD
    C["Operator goals via Control Panel"] --> P["Mission planner"]
    K["Available OEM capabilities"] --> P
    P --> T["Task Authority"]
    S["Safety and command authority"] --> T
    T --> A["OEM adapter"]
    A --> R["Robot or simulator"]
    R --> V["Verify observations against goal"]
    V -->|Goal verified| D["Record progress"]
    V -->|Goal unmet or uncertain| M["Recovery Manager"]
    D --> T
    D -->|All goals verified| F(["Mission complete"])
    M --> T
    M -->|No permitted option| H(["Suspend mission"])

    classDef belth fill:#103354,stroke:#5799B3,color:#FFFFFF
    classDef gate fill:#FFF3DB,stroke:#AB690A,color:#523106
    classDef oem fill:#EDF3F7,stroke:#687E8E,color:#14304A
    classDef done fill:#DDF6EA,stroke:#15795C,color:#0C4C39
    class C,P,T,V,M,D belth
    class S,H gate
    class A,R,K oem
    class F done
```

Both return paths lead back to the Task Authority. After a verified step, it checks the next planned action. If the goal remains unmet, the Recovery Manager can propose a correction. That proposal goes through the same checks. BELTH authorises only one action at a time.

The adapter returns the robot's observations for verification. The panel reports progress and accepts operator requests, including pause, stop, reset and continuation. A status message cannot authorise movement. Independent physical protection would have to remain effective even if the mission software, communications or storage failed.

## Where responsibilities meet

| Responsibility | BELTH | Manufacturer and integrator |
| --- | --- | --- |
| Capability recognition | Interpret known capability declarations, their required inputs, prerequisites and measurable outcomes. Recheck availability before planning and before execution. | Describe the supported skills and expose truthful robot state. |
| Planning | Bind each task to the correct subject and destination. Arrange prerequisites and preserve the requested order. | Supply supported locations, coordinate frames and operating constraints. |
| Execution | Authorise one action at a time through the same Task Authority, including recovery actions. | Execute through the robot controller. Report progress, interruption and termination. |
| Verification | Evaluate evidence against the requested result, including the applicable timing and tolerance rules. | Provide observations, measurement context and explicit limitations. |
| Recovery | Retain verified progress, reassess the current state, and either choose a supported correction or suspend the mission. | Expose valid actions, describe failures and report any correction made within a skill. |

A platform can declare a prerequisite about the robot itself, such as standing up before it walks. A destination belongs to the navigation step. Keeping the two concepts separate avoids inventing a location for a change of posture.

## What counts as evidence?

A command acknowledgement only establishes that a request was accepted. It is not evidence of the outcome.

BELTH distinguishes two kinds of arrival evidence.

- **Adapter verification.** When a robot explicitly offers no pose reporting and no BELTH tolerance profile applies, the adapter can verify an arrival on its own. The result identifies this limitation.
- **Additional verification by BELTH.** BELTH compares a current, time-stamped pose with the intended destination in the same coordinate frame. The measurement must be within its declared validity period. Both position and heading must meet the applicable limits, and the adapter's own check must agree. This was the approach used in the M1 simulation.

A missing or stale measurement from a declared source cannot substitute for a valid observation. An adapter cannot widen a BELTH tolerance profile. Both evaluations can use the same underlying sensor data, so agreement does not establish independent physical ground truth.

An outcome requested as fresh, such as a new inspection image, requires evidence from the current mission. A previous image cannot satisfy that request merely because it shows the same instrument.

## Stops, permissions and recovery

| Condition | Behaviour |
| --- | --- |
| Temporary protective hold | A running mission is held while a required permission is withheld. It can continue automatically when the permission returns and all other checks pass. |
| Emergency stop or latched stop | Restart is inhibited. Clearing the signal at its source releases nothing. Each latch is released only by its own owner. |
| Safety reset | Requires the operator's explicit acknowledgements, verified standstill, current Safety evidence that the cause has cleared, and a live operator connection. Release also requires command authority. Reset leaves the robot at rest. The operator must explicitly request continuation. |
| Refused START, continuation or resume | BELTH reports the refusal immediately and queues no action. Restoring permission does not trigger a start. The operator must issue a new request. |
| Loss of exclusive command authority | The active execution is asked to end and the mission is suspended. BELTH never requests the authority back. Nothing resumes until the robot grants it again and the operator continues. |
| Stop or cancellation | An acknowledgement does not establish standstill. STOPPED is reported only when the robot's current measurement confirms rest. |
| Process restart | A persistent software record retains the restart inhibition across a process restart. Verified progress is preserved within a session. The operator must submit a new mission after a process restart. |

These behaviours were exercised in offline tests with simulated robots and simulated Safety sources. The protective hold, the emergency stop and the reset sequence were also used in the simulated M1 mission.

The Recovery Manager cannot waive a veto, invent missing evidence or turn a cancelled execution into a successful one. None of these software mechanisms is an independently validated physical Safety function.

[Physical validation boundary](LIMITATIONS_AND_ROADMAP.md)

© 2026 BELTH BV. All rights reserved.

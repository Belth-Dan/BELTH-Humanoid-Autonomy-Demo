[Overview](README.md) · [Architecture](ARCHITECTURE.md) · [Mission examples](MISSION_EXAMPLES.md) · [Limitations](LIMITATIONS_AND_ROADMAP.md)

# Validation results

**BELTH BV · 29 December 2026**

BELTH reports the results of two simulator sessions and separate offline software checks. Some checks cover the same behaviour at different stages. Each count applies only to its own section.

| Section | Kind of evidence | Software |
| --- | --- | --- |
| 1 | Recorded simulation in ROS 2 / Gazebo | BELTH development build r68 |
| 2 | Simulation session of Genisom M1 in MATRiX | BELTH release candidate 0.1.0rc12 with an M1 adapter |
| 3 | Offline software tests | BELTH release candidate 0.1.0rc12 |
| 4 | Offline integration-preparation checks for M1 | M1 shutdown check and separate preparation for physical integration |

## 1. Recorded simulation · LAB 1

| ROS 2 / Gazebo · DR2 · 10 December 2026 | Result |
| --- | --- |
| Software | Isolated development build r68 |
| Operator input | 1 accepted START, 0 further operator commands |
| Mission completion | 6/6 execution steps verified, final state DONE |
| Central recovery | 1 correction, for an arrival heading outside the required tolerance |
| Failure detected / step resumed / arrival verified | 00:28.5 / 00:32.0 / 00:37.8 |
| Elapsed mission time | 18 min 47.6 s |
| Separate post-run simulator check | Final door angle 0.0° |

The single central recovery is counted separately from adjustments made within individual skills. Mission verification and capability checks can use the same robot-side observations. The separate simulator reading was taken after the run, was never given to the robot, and confirms the door closure only.

[Operator record](https://github.com/Belth-Dan/BELTH-Humanoid-Autonomy-Demo/blob/main/evidence/DR2-OPERATOR-RECORD.md) · [Runtime events](https://github.com/Belth-Dan/BELTH-Humanoid-Autonomy-Demo/blob/main/evidence/DR2-RUNTIME-EXTRACTS.md) · [Outcome record](https://github.com/Belth-Dan/BELTH-Humanoid-Autonomy-Demo/blob/main/evidence/DR2-OUTCOME-RECORD.md)

## 2. Genisom M1 · one MATRiX simulation session

| Measure | Observed result |
| --- | --- |
| Software | BELTH release candidate 0.1.0rc12 with an M1 adapter, operated through the BELTH Control Panel |
| Mission steps | 5/5 completed, including stand-up and Home |
| Arrivals | 4/4 verified for both position and heading |
| Execution history | 7 attempts, including 5 successful and 2 cancelled |
| Elapsed time | 429.4 s, including the planned interruptions and operator waiting time |
| Reset to explicit CONTINUE | 42.7 s at rest, an operator waiting interval |
| Formal session criteria | **41/42** |

### What "verified arrival" means

| Target | Position | Heading | Result |
| --- | --- | --- | --- |
| Destination 1 | Within limit | Within limit | Verified |
| Destination 2 | Within limit | Within limit | Verified |
| Destination 3 | Within limit | Within limit | Verified |
| Home | Within limit | Within limit | Verified |

For each arrival, BELTH compared the robot's reported position and heading at rest with the intended destination. Both had to fall within limits defined in advance for this simulated navigation capability. A success report from the navigation skill alone was not accepted as an arrival. Offline boundary tests confirmed that an arrival just outside a limit is refused, even when the adapter reports success.

A separate analysis of the session's odometry reached the same verdict for all four arrivals. Odometry is the robot's estimate of its movement. Both checks use data from the same simulation, so neither provides independent physical ground truth. The limits are specific to this simulated capability and are not a hardware or general navigation specification.

### Why the mission passed and one session check did not

The Control Panel closed normally before the test launcher could confirm its exit. This affected a shutdown criterion outside the five mission steps. BELTH corrected the check and verified the correction separately offline. The MATRiX session was not repeated, so the original result remains **41/42**.

Sections 2 and 4 draw on BELTH BV’s technical media summary of 28 December 2026. These figures are reported from the summary without a separate review of raw OEM logs.

## 3. Offline software checks · LAB 1

Release candidate 0.1.0rc12 is BELTH's current simulation integration baseline.

| Scope | Recorded result | Interpretation |
| --- | --- | --- |
| Universal software regression | 3,407 passed, 0 failed | Source-level test suite of the universal modules |
| Runtime host tests | 383 passed, 0 failed | Host interface and behaviour |
| Simulation integration kit | 562 checks across 46 scenarios, 29/29 acceptance items | The same suite passed after both installation methods and is counted once |
| Installation verification | All 13 parts passed with each method | Standard-library and pip installation paths |
| Negative controls | 8/8 rejected as intended | Deliberately invalid conditions made the acceptance test fail, as required |

These tests used simulated robot stand-ins and simulated Safety sources, on one machine and one Python version. These offline checks involved no physical robot, live manufacturer integration, Gazebo simulator or ROS host. The 562 checks do not represent 562 robot missions. One offline inspection example plans the navigation, captures simulated images at two locations and returns to the dock. These acceptance counts do not establish sustained performance under load, long-duration reliability or behaviour in multi-robot or mixed-version deployments.

## 4. Offline checks · M1 integration preparation

The first row concerns the shutdown check from the simulation session. The remaining rows cover a separate development effort to prepare for physical integration. All checks were offline, without a physical robot. The simulation release in section 3 does not permit physical execution.

| Area | Reported checks | Evidence boundary |
| --- | --- | --- |
| Session shutdown check | 24/24 | Offline verification of the corrected check |
| SDK and host preparation | 114/114 regressions | Isolated initialisation and connection-failure handling, without a robot |
| Observation and image handling | 163/163 tests and 19/19 ROS 2 checks | Simulated data sources |
| Navigation interface | 189/189 tests and 19/19 ROS 2 checks | Simulated navigation service |
| Communications | 19/19 checks on a two-router configuration | Isolated test network |

**No physical validation has been performed.** These results do not establish stopping distance, safety certification, live camera performance, production reliability or compatibility with every robot model.

© 2026 BELTH BV. All rights reserved.

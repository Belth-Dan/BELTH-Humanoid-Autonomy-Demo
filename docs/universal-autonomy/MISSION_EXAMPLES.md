[Overview](README.md) · [Architecture](ARCHITECTURE.md) · [Validation results](VALIDATION_RESULTS.md) · [Limitations](LIMITATIONS_AND_ROADMAP.md)

# Two missions from request to outcome

At each transition, does the evidence support the next action? The two simulations illustrate that decision after an inaccurate arrival and after an emergency stop.

## 1. Manipulation in ROS 2 / Gazebo

**Operator goal** — Move a yoghurt pot from the kitchen counter to the refrigerator shelf and leave the door closed.

On 10 December 2026, a test operator interface supplied the structured objectives in a single START. The software was BELTH development build r68. BELTH planned six execution steps from the objectives.

| Step | What happened | Elapsed from START |
| --- | --- | ---: |
| 1 | Arrival at the refrigerator verified after a corrected approach. | 00:37.8 |
| 2 | Door opened and the opening verified. | 05:14.2 |
| 3 | Arrival at the collection point verified. | 06:00.9 |
| 4 | Pot collected and its placement on the shelf verified. | 12:35.1 |
| 5 | Arrival at the door-closing position verified. | 12:55.7 |
| 6 | Door closed and the closure verified. | 18:38.3 |

**The key decision.** At 00:28.5 the robot's arrival heading at the refrigerator was outside the required tolerance. Opening the door from that pose would have assumed a prerequisite that had not been met. Central recovery selected a correction, and the same step resumed at 00:32.0. BELTH verified the corrected arrival at 00:37.8 before proceeding to open the door.

BELTH checked the closed door once more at 18:47.5 and recorded DONE at 18:47.6. No further operator command was issued. A separate post-run Gazebo check confirmed the final door angle only.

[Watch DR2 at 4×](https://belth.net/en/humanoid-autonomy-demo) · [Read the event extracts](https://github.com/Belth-Dan/BELTH-Humanoid-Autonomy-Demo/blob/main/evidence/DR2-RUNTIME-EXTRACTS.md)

## 2. Genisom M1 in MATRiX · Three destinations and Home

**Operator goal** — Visit three selected destinations in order and return Home.

The operator used the BELTH Control Panel with release candidate 0.1.0rc12 and an M1 adapter. The mission included a standing prerequisite and an automatically added return to Home. Two interruptions were introduced deliberately.

| Step | What happened | Outcome |
| --- | --- | --- |
| 1. Stand up | The robot satisfied its posture prerequisite. | Ready for navigation |
| 2. Destination 1 | A temporary protective interruption held motion. Once motion was permitted again, the mission continued automatically. | First arrival verified |
| 3. Destination 2 | A simulated emergency stop suspended the mission before the robot reached the target. | After the reset and a separate operator continuation, the robot resumed the approach and the arrival was verified. |
| 4. Destination 3 | The mission continued in the original order. | Third arrival verified |
| 5. Home | The robot returned to its home position. | Fourth arrival verified and mission complete |

**The key decision.** Clearing the emergency signal did not restart the mission. The operator acknowledged the RESET, and the robot remained at rest for 42.7 seconds until a separate CONTINUE. Destination 1 remained verified. Destination 2 was still outstanding, so the robot still had to reach it.

Five steps were completed in seven execution attempts. Both interrupted attempts remain recorded as cancelled. The original session passed 41 of 42 formal criteria. The [validation results](VALIDATION_RESULTS.md#why-the-mission-passed-and-one-session-check-did-not) explain the separate shutdown issue.

**Why the distinction matters.** In a separate offline test of release candidate 0.1.0rc12, a simulated robot came to rest within the authorised arrival limits of its destination after an interruption. A fresh measurement then verified the arrival without repeating the drive, and the interrupted execution stayed recorded as cancelled. In the MATRiX session the robot had stopped before reaching destination 2, so the approach had to be completed.

The public DR2 video is a separate Gazebo recording. The M1 example is a written account of the MATRiX simulation.

© 2026 BELTH BV. All rights reserved.

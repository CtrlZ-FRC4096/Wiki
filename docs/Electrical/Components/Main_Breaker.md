---
title: Main Breaker
parent: Components
nav_order: 8
---

# Main Breaker

**Component type:** 120 A circuit breaker (the robot's main power switch)<br>
**Vendor/Manufacturer:** Littelfuse (allowed starting in 2027), Eaton (Cooper) Bussmann, or Optifuse. See the allowed part numbers below.

## 1. Overview & Purpose

The main breaker does two jobs:

1. **It is the robot's on/off switch.** Every robot has exactly one, and it is how you turn the robot on and off.
2. **It protects the whole electrical system.** If the robot draws too much total current for too long, the breaker heats up and trips, cutting all power before the main wires overheat.

The rules require it to be **quickly and safely accessible from the outside of the robot**, because field staff may need to turn the robot off in an emergency. It does not count as accessible if it is behind a panel or door, or on, under, or right next to a moving mechanism. It is strongly recommended to label it clearly, and to place or shield it so a game piece can't hit it and switch the robot off mid-match.

## 2. Key Specifications

| Spec | Value |
|:--|:--|
| Rating | 120 A |
| Voltage | 12 V robot system |
| Type | Thermal, manual reset |
| Communication | None |

**Allowed part numbers:** the game manual lists the exact breakers that are legal as the main breaker. Any breaker not on the list is illegal, even if it is also rated 120 A.
- The 2026 manual (rule R609) allows Cooper Bussmann CB185-120, CB185F-120, CB285-120, CB285F-120, and CB285120F, and Optifuse 153120 and 253120.
- **Starting in 2027, Littelfuse 120 A breakers are also allowed** (see the [Littelfuse Hi-Amp breaker datasheet](https://www.littelfuse.com/assetdocs/hi-amp-thermo-circuit-breakers-datasheet?assetguid=846e7428-3620-43e0-967a-30bee7ae9495 "Littelfuse Hi-Amp Breaker Datasheet"){:target="_blank"}).

Always check the current season's manual for the exact part numbers. Only a **120 A** breaker is allowed: the same style of breaker in a 150 A rating is not legal.

A thermal breaker does **not** trip the instant you go over 120 A. It trips once it has heated up, so short bursts well above 120 A (like a drivetrain accelerating) are normal. Long, heavy current draw (pushing matches, stalled motors) is what trips it.

## 3. Wiring & Connections

The main breaker sits on the **positive** side, between the battery and the power distribution (PDH or PDP):

**Battery + → SB50 connector → main breaker (BATT terminal) → main breaker (AUX terminal) → PD positive input**

- All of the main power path (battery, SB50 connector, main breaker, and PD) must use **6 AWG copper wire or larger** (R609).
- Attach the wires with 6 AWG ring terminals on the breaker's studs. WPILib's wiring guide uses a 7/16" wrench or nut driver. Use lock washers so the nuts can't vibrate loose.
- **Every terminal and lug must be fully insulated** (R607). Use heat shrink and the breaker's terminal covers. A loose wrench across exposed main breaker terminals can short the battery.

## 4. Operation

- **To turn the robot ON:** push the lever down until it latches into the housing.
- **To turn the robot OFF:** press the red button. The lever pops out.
- **After a trip:** the lever pops out by itself. Wait a minute for the breaker to cool, then push the lever back in.

## 5. LED Status Indicators

None. Whether the lever is latched or popped out shows you its state.

## 6. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Robot shuts off completely during heavy driving or pushing | The breaker tripped thermally from sustained high current. | Look for binding mechanisms or stalled motors, and set current limits in code. Let it cool, then reset it. |
| Robot loses power when it hits something | Loose ring terminal nuts on the breaker, or the breaker was hit and switched off. | Tighten the nuts with lock washers. Move or shield the breaker so it can't be bumped off. |
| Breaker won't stay latched right after tripping | It's still hot. | Wait a minute, then try again. |
| Robot fails inspection | Not reachable from outside the robot, exposed terminals, or a part number that isn't on the allowed list. | Move the breaker, insulate the terminals, or replace it with an allowed part. |

## 7. Official Documentation

- [2026 FRC Game Manual](https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf "2026 FRC Game Manual"){:target="_blank"}: rules R607, R609, and R612
- [WPILib: Introduction to FRC Robot Wiring](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-1/intro-to-frc-robot-wiring.html "WPILib Robot Wiring"){:target="_blank"}

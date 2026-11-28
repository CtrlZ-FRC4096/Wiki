---
title: Pigeon
parent: Components
nav_order: 10
---

# Pigeon 2.0

**Component type:** IMU (gyroscope, accelerometer, magnetometer) on CAN<br>
**Vendor/Manufacturer:** CTR Electronics (CTRE)

<center><img src="/assets/images/electrical/pigeon2.webp" width="30%" alt="CTRE Pigeon 2.0 IMU"></center>

## 1. Overview & Purpose

The Pigeon 2.0 measures which way the robot is facing (its **heading**, or yaw) and how it is tilting and accelerating. The heading is essential for swerve drive. Field-oriented driving ("push forward and the robot goes away from you, no matter which way it faces") and our odometry both depend on it. A heading that drifts means the robot slowly loses track of where it is on the field.

## 2. Key Specifications

| Spec | Value |
|:--|:--|
| Supply voltage | 6–28 V (12 V nominal) |
| Supply current | 40 mA typical at 12 V |
| Communication | CAN 2.0, or CAN FD on a CANivore |
| Yaw drift | About 0.12°/hour sitting still; about 0.4°/minute while moving |
| Boot calibration | None needed. It gives good heading right away, even if the robot is moving. |

Specs are from the [Pigeon 2.0 User's Guide](https://ctre.download/files/user-manual/Pigeon2%20User's%20Guide.pdf "Pigeon 2.0 User's Guide"){:target="_blank"}.

## 3. Wiring & Connections

The Pigeon comes with wires already attached:

| Wire | Signal |
|:--|:--|
| Red | + power (12 V) |
| Black | Ground |
| Yellow ×2 | CAN H (both yellows are connected inside) |
| Green ×2 | CAN L (both greens are connected inside) |

Power it from a low-current fused channel on the PDH. Wire the CAN pairs **in** from the previous device and **out** to the next.

**Mounting:** where the Pigeon is mounted affects its accuracy.

- **Mount it rigidly** to the chassis, as close to the robot's **center of rotation** as you can. Hard, sustained spinning far from the center can throw off the heading.
- **Keep it away from magnets and motors**, including CANcoder and Through-Bore encoder magnets. Strong magnets can permanently throw off the Pigeon's built-in compass.
- After the mounting is final, run the **mount calibration** in Phoenix Tuner X so it knows which way it is installed.

## 4. LED Status Indicators

| LED pattern | Meaning | Action needed |
|:--|:--|:--|
| Off | No power. | Check the red/black power leads and fuse. |
| Blinking alternating red | No valid CAN. | Check the CAN H (yellow) and CAN L (green) wiring, and that the robot controller is on. |
| Blinking alternating orange | Sees CAN, but no Phoenix robot program is running. | Deploy robot code that uses Phoenix. |
| Blinking simultaneous orange | Good CAN; robot disabled. | None. Normal while disabled. |
| Blinking alternating green | Good CAN; robot enabled. | None. |
| Alternating red/orange | Damaged hardware. | Run a self-test in Tuner X and contact CTRE. |
| One LED alternating green/orange | Bootloader. | Update the firmware in Tuner X. |

Codes are from the [CTRE Pigeon 2.0 documentation](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/pigeon2/index.html "Pigeon 2.0 Hardware Reference"){:target="_blank"}.

## 5. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Red blinking LEDs, or the Pigeon is missing in Tuner X | CAN wiring problem. | Check the CAN connectors and wires. Make sure the CAN ID in code matches Tuner X. |
| Heading drifts over a match | Mounted far from the center of rotation, near motors or magnets, or loose and vibrating. | Move it closer to the center, away from magnets, and mount it rigidly. Redo the mount calibration. The gyro is factory calibrated, so no temperature or gyro calibration is needed. |
| Heading is off by a little every full turn | Gyro sensitivity error. | Spin the robot exactly 10 turns against a wall, see how far off the heading is, and enter the correction in Tuner X (see section 3.3 of the user's guide). |
| All CAN devices go red when the Pigeon is on a CANivore | Known issue with Pigeons made in September 2022. | Use the "Pigeon 2 Workaround" in Tuner X and update the firmware. See [CTRE's troubleshooting page](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/pigeon2/pigeon-issues.html "Pigeon 2.0 Troubleshooting"){:target="_blank"}. |

## 6. Official Documentation

- [CTRE Pigeon 2.0 hardware reference](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/pigeon2/index.html "Pigeon 2.0 Hardware Reference"){:target="_blank"}
- [Pigeon 2.0 User's Guide (PDF)](https://ctre.download/files/user-manual/Pigeon2%20User's%20Guide.pdf "Pigeon 2.0 User's Guide"){:target="_blank"}

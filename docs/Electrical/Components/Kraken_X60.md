---
title: Kraken X60
parent: Components
nav_order: 2
---

# Kraken X60

**Component type:** Brushless motor with a built-in motor controller (Talon FX)<br>
**Vendor/Manufacturer:** WCP (motor), with CTRE's Talon FX controller built in

<center><img src="/assets/images/electrical/kraken_x60.webp" width="40%" alt="WCP Kraken X60 motor"></center>

## 1. Overview & Purpose

The Kraken X60 is our main high-power motor, used on drivetrains (swerve drive and steer) and heavy mechanisms like elevators, arms, and shooters. It is brushless, and its motor controller, a CTRE **Talon FX**, is built into the back of the motor. That means:

- There is no separate motor controller to mount or wire. Power goes straight from the PDH to the motor.
- Commands come over the **CAN bus**, and the motor reports its position, speed, current, and temperature back over CAN.
- It has a built-in encoder, so you get position and velocity feedback without adding a sensor.

It is set up in Phoenix Tuner X and controlled in code with Phoenix 6, the same as our other CTRE devices.

## 2. Key Specifications

| Spec | Standard | FOC (needs Phoenix Pro) |
|:--|:--|:--|
| Free speed | 6,000 RPM | 5,800 RPM |
| Free current | 2 A | 2 A |
| Stall torque | 7.09 N·m | 9.37 N·m |
| Stall current | 366 A | 483 A |
| Peak power | 1,108 W | 1,405 W |

- **Supply:** 12 V nominal, from a PDH channel with a 40 A breaker.
- **Communication:** CAN bus.
- **Weight:** 1.2 lb. **Diameter:** 60 mm.

The 366 A is the **stall** current: what the motor would pull if it were held still at full power. It is not a continuous rating. In practice the 40 A breaker, the main breaker, and the battery limit the current long before then, which is why we set **current limits** in code.

FOC (Field Oriented Control) is a Phoenix Pro feature that gives more torque at a slightly lower top speed.

Specs are from the [WCP Kraken X60 documentation](https://docs.wcproducts.com/welcome/electronics/kraken-x60 "WCP Kraken X60 Documentation"){:target="_blank"}.

## 3. Wiring & Connections

Each Kraken X60 comes with:

- **Power leads:** 18" of 10 AWG red and black wire, screwed to the motor's power terminals. Red goes to + and black to − on a 40 A PDH channel.
- **CAN leads:** an 18" 22 AWG twisted yellow/green Y-harness, screwed to the CAN terminals. It has two CAN connections, so the bus can come **in** on one and go **out** on the other to the next device (daisy-chaining).

The terminal screws are small, so torque them gently: **0.9 N·m** for the power screws (#6-32) and **0.6 N·m** for the CAN screws (#4-40). WCP warns: *do not use longer screws in either location. Longer screws may damage the controller.*

We put connectors on the ends of the leads (Anderson Powerpoles for power, and Molex SL connectors for CAN) so a motor can be swapped without re-crimping.

<center><img src="/assets/images/electrical/talonfx_can_daisy_chain.webp" width="60%" alt="Two Talon FX motors and a CANcoder daisy-chained on the CAN bus"></center>

## 4. LED Status Indicators

The Talon FX has two status LEDs on the back of the motor.

| LED pattern | Meaning | Action needed |
|:--|:--|:--|
| Off | No power. | Check the red/black power leads and the breaker. |
| Blinking alternating red | No valid CAN signal. | Check the CAN H (yellow) and CAN L (green) wiring, and that the robot controller is on. |
| Blinking alternating orange | Sees CAN, but no Phoenix robot program is running. | Deploy robot code that uses Phoenix. |
| Blinking simultaneous orange | Good CAN; robot is disabled. | None. Normal while disabled. |
| Both solid orange | Enabled, output is neutral (0). | None. |
| Blinking simultaneous green | Driving forward. Blink rate follows output. | None. |
| Blinking simultaneous red | Driving in reverse. Blink rate follows output. | None. |
| Offset alternating red/off | A soft limit is reached. | Check the soft-limit settings. (The X60 does not support wired limit switches.) |
| Offset orange/off | Thermal cutoff: the motor is too hot. | Let it cool, and set stator current limits. |
| Alternating red/green | A Phoenix Pro feature is being used without a license. | License the motor or stop using the Pro feature. |
| Alternating red/orange | Damaged hardware. | Run a self-test in Tuner X and contact CTRE. |
| One LED alternating green/orange | Bootloader. | Update the firmware in Tuner X. |

If the pattern doesn't exactly match a row, it may be switching between two codes, most often between good and bad CAN. Codes are from the [CTRE Talon FX documentation](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/talonfx/index.html "Talon FX Hardware Reference"){:target="_blank"}.

## 5. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Motor drops off CAN, or the whole chain after it does | A cracked or loose Molex SL connector on the CAN leads. | Inspect and re-crimp or replace the connector. Strain-relieve the CAN wires so they can't flex at the connector. |
| Motor cuts out when the robot gets hit | A Powerpole connector pulled apart. | Zip-tie or clip each Powerpole pair together so it can't separate. |
| Motor works and then stops in a long match | Thermal cutoff (offset orange/off LEDs) or a tripped breaker. | Set stator current limits and look for a jam or stall. |
| Robot browns out when many motors accelerate together | Too much total current. | Set supply current limits on the motors. |

## 6. Official Documentation

- [WCP Kraken X60 documentation](https://docs.wcproducts.com/welcome/electronics/kraken-x60 "WCP Kraken X60 Documentation"){:target="_blank"}
- [CTRE Talon FX hardware reference](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/talonfx/index.html "Talon FX Hardware Reference"){:target="_blank"}
- [CTRE motor test data](https://motors.ctr-electronics.com/dyno/dynometer-testing/ "CTRE Motor Testing Lab"){:target="_blank"}

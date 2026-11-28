---
title: Kraken X44
parent: Components
nav_order: 6
---

# Kraken X44

**Component type:** Brushless motor with a built-in motor controller (Talon FX)<br>
**Vendor/Manufacturer:** WCP (motor), with CTRE's Talon FX controller built in

<center><img src="/assets/images/electrical/kraken_x44.webp" width="40%" alt="WCP Kraken X44 motor"></center>

## 1. Overview & Purpose

The Kraken X44 is the smaller version of the [Kraken X60]({% link docs/Electrical/Components/Kraken_X60.md %} "Kraken X60 Page"). It is 44 mm across instead of 60 mm and weighs 0.75 lb instead of 1.2 lb. It is a drop-in, lower-power replacement for the X60, for mechanisms where space and weight matter more than raw power: intakes, indexers, rollers, and light arms.

Like the X60, it has a CTRE **Talon FX** controller built in. It is wired, configured, and programmed exactly the same way: power from the PDH, commands over CAN, and set up with Phoenix Tuner X and Phoenix 6.

## 2. Key Specifications

| Spec | Standard | FOC (needs Phoenix Pro) |
|:--|:--|:--|
| Free speed | 7,758 RPM | 7,368 RPM |
| Free current | 3 A | 3 A |
| Stall torque | 4.11 N·m | 5.01 N·m |
| Stall current | 279 A | 329 A |
| Peak power | 835 W | 966 W |

- **Supply:** 12 V nominal, from a PDH channel with a 40 A breaker.
- **Communication:** CAN bus.
- **Weight:** 0.75 lb. **Diameter:** 44 mm.

Compared with the X60, the X44 spins faster but has a bit more than half the torque. Like the X60, the stall current is not a continuous rating, so set current limits in code.

Specs are from the [WCP Kraken X44 documentation](https://docs.wcproducts.com/welcome/electronics/kraken-x44 "WCP Kraken X44 Documentation"){:target="_blank"}.

## 3. Wiring & Connections

Wiring is the same as the Kraken X60:

- **Power:** 18" 10 AWG red and black leads to a 40 A PDH channel. The terminal screws are #6-32, torqued to **0.9 N·m**.
- **CAN:** an 18" 22 AWG yellow/green Y-harness for daisy-chaining. The terminal screws are #4-40, torqued to **0.6 N·m**.
- Do not use longer screws than the ones supplied, because they can damage the controller.

<center><img src="/assets/images/electrical/talonfx_can_daisy_chain.webp" width="60%" alt="Talon FX motors and a CANcoder daisy-chained on the CAN bus"></center>

## 4. LED Status Indicators

The X44 uses the same Talon FX blink codes as the X60. See the [Kraken X60 LED table]({% link docs/Electrical/Components/Kraken_X60.md %}#4-led-status-indicators "Kraken X60 Page"). The most common codes are:

- **Alternating red:** no CAN signal.
- **Alternating orange:** CAN is OK but no Phoenix robot code is running.
- **Simultaneous orange:** disabled, which is normal.
- **Offset orange/off:** too hot.

## 5. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Motor drops off CAN | A cracked Molex SL connector on the CAN leads. | Inspect and replace the connector. Strain-relieve the CAN wires. |
| Motor cuts out when hit | A Powerpole connector pulled apart. | Zip-tie or clip the Powerpole pair together. |
| Motor overheats on a roller or intake | It's working too hard for its size, or a jam is stalling it. | Set stator current limits, clear the jam, or use an X60 there. |

## 6. Official Documentation

- [WCP Kraken X44 documentation](https://docs.wcproducts.com/welcome/electronics/kraken-x44 "WCP Kraken X44 Documentation"){:target="_blank"}
- [CTRE Talon FX hardware reference](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/talonfx/index.html "Talon FX Hardware Reference"){:target="_blank"}

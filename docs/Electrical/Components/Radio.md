---
title: Radio
parent: Components
nav_order: 4
---

# Radio

**Component type:** Robot radio (Wi-Fi client)<br>
**Vendor/Manufacturer:** Vivid-Hosting VH-109. Support goes through WCP.

<center><img src="/assets/images/electrical/vh109_radio.webp" width="35%" alt="Vivid-Hosting VH-109 robot radio"></center>

## 1. Overview & Purpose

The radio is the robot's wireless link to the driver station. On the field, it connects to the field's access point over **6 GHz Wi-Fi (Wi-Fi 6E)**, and the field passes the traffic on to our driver station laptop. Every enable/disable command, joystick input, and dashboard value goes through it. If the radio drops out, the robot is disabled until it reconnects. That makes the radio's wiring and placement some of the most important work on the robot.

The radio also has a 2.4 GHz band. That band is only used when the radio is set up to make its own network for practice, and Vivid-Hosting does not recommend that because of poor performance.

## 2. Key Specifications

| Spec | Value |
|:--|:--|
| Supply voltage | 12 V nominal, works from 4.5–19 V |
| Current draw | 0.5 A at 12 V |
| Wireless | Wi-Fi 6E (6 GHz) to the field; 2.4 GHz for standalone practice |
| Ethernet | 4 ports: **RIO**, **AUX1**, **AUX2** (10/100 Mbps), **DS** (gigabit) |

Specs are from the [Vivid-Hosting radio documentation](https://frc-radio.vivid-hosting.net/ "VH-109 Documentation"){:target="_blank"}.

## 3. Wiring & Connections

**Power:** there are two ways to power the radio. **Use only one.**

- **12 V into the Weidmuller connector** from the robot's power distribution, or
- **Passive PoE into the RIO port**, for example from a REV Radio Power Module (RPM).

Vivid-Hosting warns: *do not use both the RPM and 12 VDC to power the radio. Doing this can damage your radio.*

**Ethernet:**

| Port | Connect to | Notes |
|:--|:--|:--|
| RIO | The robot controller | This port also accepts PoE power in. |
| AUX1 / AUX2 | Coprocessors, cameras, or a network switch | Can supply PoE out (off by default, turned on with DIP switches on the bottom). Most cameras cannot handle the RPM's 18 V PoE, so leave PoE off unless the device is rated for it. |
| DS | A laptop, for setting up the radio | The only gigabit port. |

Vivid-Hosting suggests **avoiding an Ethernet switch** when possible. If you need one, keep the robot controller plugged directly into the RIO port and put the switch on an AUX port. Never plug a switch into the RIO port without a power injector, or power can feed back into the switch and damage it.

<center><img src="/assets/images/electrical/vh109_wiring_poe.webp" width="60%" alt="Wiring with PoE devices on the AUX ports"></center>

<center><img src="/assets/images/electrical/vh109_wiring_switch.webp" width="60%" alt="Wiring with an Ethernet switch on an AUX port"></center>

*Diagrams: Vivid-Hosting.*

## 4. Mounting

The 6 GHz signal is easy to block, so where the radio sits matters a lot. From Vivid-Hosting's mounting guide:

- Mount it **high and on the outside** of the robot, with the status LEDs facing out. LEDs pointing down is not acceptable.
- Keep anything else at least **12 inches** away, except on the back side (opposite the LEDs).
- Mount it against a **metal tube or plate**, which acts as a heatsink. A hot radio has more lag: about 5 ms normally, up to about 40 ms when hot.
- Do not fully enclose it in a case, and keep it away from motors if you can.
- Attach it with zip ties through the side notches or with VHB tape.

## 5. LED Status Indicators

The LEDs are labeled **PWR**, **SYS**, **2.4G**, **6G**, and **RIO**.

| PWR | SYS | Meaning |
|:--|:--|:--|
| Off | — | No power. |
| Solid | Off | Booting. |
| Solid | 1 Hz blink | Powered, but cannot reach the field (cannot ping 10.TE.AM.4). Normal when not connected to a field. |
| Solid | Solid | Connected: can reach the field. |
| Solid | 20 Hz blink | Firmware is being flashed. **Do not unplug it.** |
| Solid | 50 Hz blink | Flashing finished, running its "first boot". |
| Solid | 20 Hz blink, and 2.4G and 6G also blinking at 20 Hz | The radio is set up as an access point but is running from a battery. Wireless stays off until you fix this and power-cycle it. |

LED meanings are from Vivid-Hosting's [LED status page](https://frc-radio.vivid-hosting.net/overview/led-status-indications "VH-109 LED Status Indications"){:target="_blank"}.

## 6. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Robot loses connection during a match | A loose power or Ethernet connector. | Secure and strain-relieve the cables so they can't swing or wiggle loose. |
| Laggy or dropped connection | Bad placement: blocked by metal or mechanisms, or the radio is overheating. | Follow the mounting rules above. |
| Can't open the radio's setup page at radio.local | Laptop network settings. | Turn off Wi-Fi and other network connections, disable the firewall, and make sure FRC Game Tools is installed. See the [WPILib radio programming guide](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html "WPILib Radio Programming"){:target="_blank"}. |
| Camera or other device stopped working after PoE was turned on | The device can't handle the PoE voltage. | Turn PoE off on that AUX port, or use a device rated for it. |

The radio keeps running down to 4.5 V, so a battery voltage dip (brownout) is much less likely to reboot it than a loose connection.

## 7. Official Documentation

- [Vivid-Hosting VH-109 documentation](https://frc-radio.vivid-hosting.net/ "VH-109 Documentation"){:target="_blank"}
- [Wiring your radio](https://frc-radio.vivid-hosting.net/overview/wiring-your-radio "VH-109 Wiring"){:target="_blank"}
- [Mounting your radio](https://frc-radio.vivid-hosting.net/overview/mounting-your-radio "VH-109 Mounting"){:target="_blank"}
- [WPILib radio programming guide](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-3/radio-programming.html "WPILib Radio Programming"){:target="_blank"}

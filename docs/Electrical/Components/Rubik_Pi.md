---
title: Rubik Pi
parent: Components
nav_order: 17
---

# Rubik Pi

**Component type:** Vision coprocessor (single-board computer)<br>
**Vendor/Manufacturer:** Thundercomm. Sold as the *RUBIK Pi 3*.

<center><img src="/assets/images/electrical/rubik_pi.webp" width="35%" alt="RUBIK Pi 3 single-board computer"></center>

## 1. Overview & Purpose

The Rubik Pi is a small computer that runs our vision processing, separate from the main robot controller. It takes images from the robot's cameras, finds targets such as AprilTags, and sends the results over the network to the robot code. The robot code uses those results to estimate where the robot is on the field and to line up on targets.

Vision runs on a separate computer because image processing takes a lot of CPU. Running it on the robot controller would slow down the code that drives the robot. The Rubik Pi has a Qualcomm QCS6490 processor (8 cores, up to 2.7 GHz), 8 GB of RAM, and a 12 TOPS AI accelerator, which is plenty for multiple cameras.

## 2. Key Specifications

| Spec | Value |
|:--|:--|
| Power input | USB-C Power Delivery, **12 V at 3 A** (36 W) |
| Network | 1 × Gigabit Ethernet (RJ45) |
| USB | 2 × USB 3.0 Type-A, 1 × USB 2.0 Type-A, 1 × USB-C (USB 3.1, with DisplayPort) |
| Cameras | USB cameras, or 2 × MIPI CSI ribbon-cable camera connectors |
| Other | HDMI out, 40-pin GPIO header, 4-pin PWM fan header, M.2 slot for an NVMe SSD |
| Storage | 128 GB built in |
| Operating temperature | 0–50 °C |

Specs are from the [RUBIK Pi 3 product page](https://www.thundercomm.com/rubik-pi-3/en/docs/about-rubikpi "RUBIK Pi 3 Product Page"){:target="_blank"}.

## 3. Wiring & Connections

**Power:** the Rubik Pi is powered only through its **USB-C PD** port (the one labeled for power delivery, not the USB-C data port). The supply must be able to provide **12 V at 3 A or more**. A typical USB-C phone charger is not enough: if the supply cannot deliver at least 12 V at 2.25 A, the Rubik Pi drops into a low-power mode (see the LED table below).

**Signal:**

| Connection | Cable | Goes to |
|:--|:--|:--|
| Network | Ethernet (RJ45) | The robot radio, so the robot code and the driver station can see the vision results |
| Cameras | USB (use the USB 3.0 Type-A ports) | Vision cameras, one cable per camera |

## 4. LED Status Indicators

The Rubik Pi has one RGB LED. By default it shows a green "heartbeat" blink whose speed follows the CPU load.

| LED | Meaning | Action needed |
|:--|:--|:--|
| Green heartbeat | Normal operation. | None. |
| Rapid green heartbeat | High CPU load. | Normal while vision is running. If it never slows down, check for overheating. |
| Red heartbeat | Low-power mode: the supply is giving less than 12 V at 2.25 A. | Check the USB-C PD supply and cable. |
| Solid blue | Fastboot (flashing) mode. | Only expected while reflashing the OS. Power-cycle to boot normally. |
| No heartbeat | Booting up, asleep, or crashed. | Wait for boot. If it stays dark, power-cycle it. |

LED meanings are from the [RUBIK Pi 3 user manual](https://www.thundercomm.com/rubik-pi-3/en/docs/rubik-pi-3-user-manual/1.0.0-u/peripherals-and-interfaces/led "RUBIK Pi 3 LED Documentation"){:target="_blank"}.

## 5. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Won't boot, red heartbeat, or USB cameras drop out | Not enough power. | Use a 12 V, 3 A USB-C PD supply. Do not power it from a laptop or desktop USB port. |
| Vision slows down or the board resets during long runs | Overheating. Without a fan the processor gets hot under heavy load. | Add a fan on the 4-pin PWM fan header. The fan speeds up with CPU temperature. |
| Robot code gets no vision data | Ethernet unplugged or plugged into the wrong port. | Check the Ethernet cable to the radio. |

## 6. Official Documentation

- [RUBIK Pi 3 user manual](https://www.thundercomm.com/rubik-pi-3/en/docs/rubik-pi-3-user-manual/1.0.1-d/get-started/ "RUBIK Pi 3 User Manual"){:target="_blank"}
- [RUBIK Pi 3 product page and specs](https://www.thundercomm.com/rubik-pi-3/en/docs/about-rubikpi "RUBIK Pi 3 Product Page"){:target="_blank"}

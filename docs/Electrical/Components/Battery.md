---
title: Battery
parent: Components
nav_order: 5
---

# Battery

**Component type:** 12 V sealed lead-acid (SLA) battery<br>
**Vendor/Manufacturer:** MK Battery ES17-12 (sold by AndyMark as am-0844)

<center><img src="/assets/images/electrical/battery_es17_12.webp" width="35%" alt="MK Battery ES17-12 12 V sealed lead-acid battery"></center>

## 1. Overview & Purpose

The battery is the robot's only power source during a match. Everything on the robot runs from it through the main breaker and the power distribution.

A healthy, fully charged battery matters more than most people expect. A good one holds its voltage when motors pull hundreds of amps. A tired or half-charged one sags, causing brownouts, slow mechanisms, and lost matches. That's why we track, charge, and rotate our batteries carefully.

## 2. Key Specifications

| Spec | Value |
|:--|:--|
| Nominal voltage | 12 V |
| Capacity | 18 Ah at a slow 20-hour discharge (only about 9.6 Ah at an 18 A discharge) |
| Max discharge | 270 A for 5 seconds |
| Internal resistance | About 12 mΩ (new) |
| Terminals | Nut-and-bolt style (M5 bolts) |
| Weight | About 13 lb |
| Charging | 14.4–15.0 V, 5.4 A max charge current |

Capacity drops at high current. On a robot pulling 50+ A, you get much less than the 18 Ah on the label. The internal resistance also matters: every ampere the motors draw drops the battery's voltage, and that sag gets worse as the battery ages.

Specs are from the [MK ES17-12 datasheet](https://documents.andymark.com/cacc1eb873bfa1d6bda7b8a738560a16992dd936cd4f6e119a512326d85e2759/am-0844%20ES17-12%20User%20Guide.pdf "ES17-12 Datasheet"){:target="_blank"}.

**FRC rules (2026 game manual, R601–R607):**

- Exactly one 12 V non-spillable SLA battery, rated 17–18.2 Ah, with nut-and-bolt terminals.
- It must be secured so it can't come loose even if the robot flips over.
- Every terminal must be fully insulated.
- Chargers must have the matching Anderson SB connector and may not average more than **6 A** of charge current.

## 3. Wiring & Connections

The battery connects to the robot through a red **Anderson SB50** connector, using **6 AWG** wire.

- Bolt the ring terminals (lugs) to the battery terminals with the nut and bolt. We use **Nord-Lock washers** so vibration can't loosen them.
- Cover each terminal completely with heat shrink or terminal boots. A loose wrench across bare battery terminals can cause a dangerous short.
- See [Battery Lugs]({% link docs/Electrical/Skills/Battery_Lugs.md %} "Battery Lugs Page") and [SB50 Battery Terminals]({% link docs/Electrical/Skills/SB50_Battery_Terminals.md %} "SB50 Battery Terminals Page") for how to make these connections.

## 4. LED Status Indicators

None. Check a battery's state with the battery beak or the voltage shown on the driver station.

## 5. Common Issues & Troubleshooting

| Problem | Likely cause | Fix |
|:--|:--|:--|
| Robot browns out or feels slow | The battery isn't fully charged, or it's old and its internal resistance has gone up. | Charge it fully. If it is still weak, test it and retire it from competition use. |
| Robot loses power when hit | Loose terminal bolts or a loose SB50 connection. | Tighten the bolts with Nord-Lock washers, and check the SB50 crimp and housing. |
| Battery case cracked or swollen | It was dropped or damaged. | Remove it from service right away. Don't charge or use it. |
| Battery dead after sitting a while | Self-discharge. A stored battery loses about 8% in the first month and about 20% in six months. | Keep batteries on a charger or top them up before events. |

## 6. Official Documentation

- [MK ES17-12 datasheet (AndyMark)](https://documents.andymark.com/cacc1eb873bfa1d6bda7b8a738560a16992dd936cd4f6e119a512326d85e2759/am-0844%20ES17-12%20User%20Guide.pdf "ES17-12 Datasheet"){:target="_blank"}
- [2026 FRC Game Manual](https://firstfrc.blob.core.windows.net/frc2026/Manual/2026GameManual.pdf "2026 FRC Game Manual"){:target="_blank"}: rules R601–R607

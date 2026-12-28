---
title: Simulation
parent: Code
nav_order: 6
last_modified_date: 2026-12-27
---

# Robot Simulation Setup Guide
{: .no_toc }

Run the 2026 robot code on your own computer and drive the robot on a virtual field. You do not need the real robot.

<details open markdown="block">
  <summary>Contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

## What you need

- A 64-bit Windows computer
- [Python 3.14](https://www.python.org/downloads/), [Git](https://git-scm.com/downloads) and [VS Code](https://code.visualstudio.com/)
- [AdvantageScope](https://docs.advantagescope.org/overview/installation/), version 26
- An Xbox controller and a USB cable

The [Setup]({% link docs/Code/Getting Started/setup.md %}) page has more detail about these tools.

## 1. Get the code

Open PowerShell in your code folder:

```powershell
git clone https://github.com/CtrlZ-FRC4096/Robot-2026.git
cd Robot-2026
git switch tracking-hub
cd robot
```

{: .important }
> Use the **tracking-hub** branch. It has the competition code. The default branch, **main**, is older and its simulation does not start with the current libraries.

## 2. Install the libraries

Run these commands from the **Robot-2026/robot** folder:

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python -m pip install "robotpy[apriltag,commands2]==2026.2.2" "robotpy-pathplannerlib>=2026,<2027" "phoenix6>=26,<27" photonlibpy numpy robotpy-pykit
```

{: .note }
> These commands are for simulation only. The branch's `pyproject.toml` asks for RobotPy 2026.2.1.1, which does not install on Windows with Python 3.14. Version 2026.2.2 does. Do not use `robotpy sync` here, because it does not install PathPlanner or Phoenix 6 for this branch. To deploy to the robot, follow the [Setup]({% link docs/Code/Getting Started/setup.md %}) page with a mentor.

## 3. Start the simulation

```powershell
.\.venv\Scripts\python -m robotpy sim
```

A simulation window opens. Keep the terminal open while you drive. To stop, disable the robot, then press **Ctrl+C** in the terminal.

These messages are normal:

- `Tried to register an already-registered subsystem`
- `Joystick Button ... missing`, until you connect a controller
- `Cannot enable physics support`

## 4. Connect the controller

Do these steps in the simulation window:

1. Connect the Xbox controller with the USB cable.
2. Find the controller under **System Joysticks**. Drag it to **Joystick[0]**.
3. Make sure that **Map gamepad** is selected.
4. In the **FMS** panel, select a **Blue** alliance station.
5. Under **Robot State**, select **Teleoperated**.

## 5. See the robot in AdvantageScope

1. Open AdvantageScope and select **File > Connect to Simulator > NetworkTables 4**.
2. Select **+** at the top right, then add a **3D Field** tab.
3. Select the **2026** field. AdvantageScope downloads detailed fields in the background, so it can take a few minutes to appear.
4. Drag **/SmartDashboard/RobotPose** to **Poses**. Set the type to **Robot**, the format to **Pose2d** and the units to **degrees**. Then select a stock robot model.
5. Drag **/FuelSimulation/Fuels** to **Poses**. Set the type to **Game Piece** and select **Fuel**.

To change the camera, right-click the field. **Orbit Field** and **Driver Station** are the most useful views.

### Use our robot model

A stock robot is enough for driving practice. Our 2026 model is named **Jonez**. Ask a code mentor for its complete asset folder.

1. In AdvantageScope, select **Help > Show Assets Folder**.
2. Create a folder named `Robot_Jonez`, and copy the asset files into it. Do not rename them.
3. In the 3D Field tab, change the robot model to **Jonez**.
4. To also show the moving parts, select **File > Import Layout** and choose **2026 robot sim layout.json**.

{: .warning }
> The `config.json` for Jonez lists 33 moving parts, so the folder needs `model.glb` and every file from `model_0.glb` to `model_32.glb`. If one is missing, AdvantageScope does not load the robot. To show only the body, delete the `components` list from `config.json`.

## 6. Drive

These are the main **driver1** controls on the tracking-hub branch:

| Control | Action |
|:--------|:-------|
| Left stick | Drive |
| Right stick, left and right | Turn |
| Right stick, press and hold | Turn faster |
| Left trigger, hold | Run the intake |
| Right trigger, hold | Aim at the target and shoot |
| Right bumper, hold | Drive to the trench |
| Left bumper | Return the intake and shooter to their default states |
| A, B, X, Y | Turn to a fixed heading |
| Back | Turn the snake intake on or off |

Try one cycle: hold the left trigger and drive over some fuel, then hold the right trigger to shoot. Watch **/SmartDashboard/Sim/Fuel in Hopper**. The robot starts with 8 fuel and holds a maximum of 24.

The bindings change often. The correct list is always in `robot/oi.py`. Look for lines that start with `@self.driver1`.

## Troubleshooting

| Problem | What to do |
|:--------|:-----------|
| `No matching distribution found for robotpy-halsim-gui` | You are installing the version in `pyproject.toml`. Use the command in step 2. |
| `No module named 'pathplannerlib'` or `'phoenix6'` | Run the install command in step 2 again. `robotpy sync` does not install these with RobotPy 2026.2.2. |
| `No module named 'shapely'`, or `'bool' object has no attribute 'value'` | You are on **main**. Run `git switch tracking-hub`. |
| `No module named 'robotpy'` | Start Python with `.\.venv\Scripts\python`, from the **robot** folder. |
| AdvantageScope stays on "Searching" | Make sure that the simulation is still running, and look for an error in the terminal. |
| The robot does not move | Make sure that **Teleoperated** is selected and that the controller is on **Joystick[0]**. |
| The robot model does not show in a log from the real robot | The code publishes `RobotPose` only in simulation. Use a different pose from the log. |

## Limits of the simulation

- The simulation does not have real motors, so the mechanisms do not move like the real ones. Do not use it to tune gains.
- Cameras do not correct the robot position.

If you cannot solve a problem, post the first error message and your branch name in **#code** on Slack.

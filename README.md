![Hardware Canvas — an engineering canvas for AI agents](banner.png)

**English** · [简体中文](README.zh-CN.md) · [Share feedback](https://github.com/Kersan-Liang/hardware-canvas/issues)

Hardware Canvas brings requirements, circuit schematics, and 3D models together on an infinite canvas. Start with a prompt for your AI agent, then keep each design decision next to the parts and drawings it affects.

> **Project preview** — This repository contains screenshots and documentation. The source code has not been published yet.

## A robotic arm on a linear rail

Imagine starting with this request.

> Design a robotic arm that can travel along a workbench and pick up parts at two stations.

Before choosing a motor, you and your agent need to agree on the payload, the distance between stations, and how far the gripper must reach. The canvas keeps those constraints in view as you compare designs.

![Robotic arm workspace with component groups, circuit diagrams, and seven stages from requirements to validation](workspace.png)

The middle row follows the arm from the original workspace photo through concept modeling, assembly, and validation. Above it are the component library and circuit diagrams. Below it, the rail, joints, and gripper each have their own group.

If the stations move farther apart, start with the rail. Check its travel, then revisit cable routing and the positions of the limit switches. The related drawings and models are on the same canvas.

## Planned first source release

| Component | What you can do with it |
| --- | --- |
| Requirements card | Work through open questions with an AI agent and record agreed constraints. |
| Schematic card | Review circuit diagrams alongside the hardware they control. |
| Demo model upload card | Bring a 3D model onto the canvas to compare it with the design brief. |

## What would you build?

[Open an issue](https://github.com/Kersan-Liang/hardware-canvas/issues/new) with a hardware task you want to try. Include the starting prompt and the first decision you would want the agent to check with you.

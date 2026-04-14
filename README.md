# Human Action Recognition with Graph Neural Networks

**GNN-based human action recognition and 3D motion forecasting for industrial human-robot collaboration.**

## Paper

> **Exploiting Spatio-Temporal Human-Object Relations Using Graph Neural Networks for Human Action Recognition and 3D Motion Forecasting**
>
> Dimitrios Lagamtzis, Fabian Schmidt, Jan Seyler, Thao Dang, Steffen Schober
>
> *2023 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, pp. 7832–7838, IEEE, 2023

## What is this?

This project presents a novel Graph Neural Network architecture designed for industrial human-robot collaboration (HRC) environments. It combines two critical capabilities:

1. **Human Action Recognition** — classifying what a human operator is doing in a shared workspace
2. **3D Motion Forecasting** — predicting the operator's future motion trajectory

By jointly solving both tasks using spatio-temporal graphs that encode human-object relations, the system enables robots to anticipate human intent and react safely and efficiently.

## Technical Approach

- **Graph Neural Networks (GNNs)** model the spatio-temporal relationships between human body joints, objects, and the workspace
- **3D spatial information** and **object labels** are fused into a unified graph representation
- The architecture jointly optimises for action classification and motion prediction
- Designed for real-time inference in industrial HRC settings

## Context

This work was carried out at **Festo SE & Co. KG** as part of the company's research into safe and intelligent human-robot collaboration for industrial automation. It builds on Festo's broader AI initiatives including:

- [GripperAI](https://github.com/JRS1986/GripperAI-RealSense) — RL-based robotic picking deployed at Wurth Logistics
- [Rapid²](https://github.com/JRS1986/rapid-squared) — AI rapid-prototyping platform with Nvidia Omniverse/Isaac Sim

## Outcomes

- Published at **IROS 2023**, the premier international conference on intelligent robots and systems
- 8 citations across subsequent research (2023–2026)
- Contributes to safer and more efficient human-robot collaboration in industrial settings

> **Note:** This is a public-facing overview of the research. The full implementation is proprietary to Festo SE & Co. KG.

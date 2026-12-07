# 🤖 Robot Arm — Teaching a Real Robot to Copy Me

**Project 3 of my self-taught journey into autonomous driving & embodied AI.**
(👉 [Project 1: racecar-brain](https://github.com/ineslakzit/racecar-brain) ·
[Project 2: robot-eyes](https://github.com/ineslakzit/robot-eyes))

## The idea

Projects 1 & 2 lived inside a computer. This one is **real hardware**.

I ordered a **SO-ARM101** — an open-source robot arm kit (leader + follower
arms + camera, ~$299) built for the Hugging Face **LeRobot** ecosystem.
The plan: teach the arm to pick up objects by *copying me* — I move the
leader arm with my hand, the follower copies, cameras record everything,
and an AI policy learns from my demonstrations (**imitation learning** —
the same "copy the teacher" idea as Project 1, but on a physical robot).

## Status

📦 **Dec 6, 2026 — hardware ordered** (Seeed Studio, shipping to Canada,
~2–3 weeks). While it ships: preparing the software environment (LeRobot
needs Python 3.10+), planning the first tasks, and documenting everything
in [DEVLOG.md](DEVLOG.md).

## Plan

| Stage | Goal |
|-------|------|
| 3A | Environment setup: modern Python + LeRobot, tested in simulation |
| 3B | Unbox, calibrate, first teleoperation (leader → follower) |
| 3C | Record a dataset of demonstrations (pick up a cube) |
| 3D | Train an imitation-learning policy → arm does it by itself |
| 3E | The honest part: where it fails, why, and what I'd try next |

## 中文简介

这是我的第三个自学项目:让真实的机械臂模仿我的动作。
硬件是 SO-ARM101(主臂 + 从臂 + 摄像头),软件是 Hugging Face 的 LeRobot。
我会记录遥操作示教数据,训练模仿学习策略,让机械臂自己完成任务。
完整的失败与调试过程都会记录在 DEVLOG.md 里。

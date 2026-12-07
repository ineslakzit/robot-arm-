# 📓 Robot Arm — Build Diary

## Day 1 — Dec 7, 2026: The arm is on its way 📦

Ordered the SO-ARM101 (Assembled, leader + follower + camera) from Seeed
Studio yesterday (~$299 + ~CAD $65–100 border fees to Canada — worth
researching BEFORE ordering, customs surprises are real).

Why a physical arm instead of simulation: sim-only videos look like games,
and the hard valuable problems (calibration, lighting, jitter, missed grasps)
only exist in the real world. "Real robot experience" is literally a job
requirement at embodied-AI companies.

While it ships (2–3 weeks), the plan:
1. Install a modern Python (LeRobot needs 3.10+, my Mac came with 3.9)
2. Get LeRobot running in SIMULATION first — free practice before hardware
3. Study the LeRobot docs + community datasets

First lesson of the day: the Python that ships with macOS is old on purpose
(Apple ships it for the system, not for you). Real projects install their
own fresh Python. Doing that today with `uv` (a tool that installs modern
Python per-user, no admin password needed).

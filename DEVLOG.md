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

## Day 2 (part 2) — Dec 7, 2026: First virtual robot run 🦾

Ran LeRobot's PushT simulation with a pretrained diffusion policy
(lerobot/diffusion_pusht) — a robot brain that learned to push a T-shaped
block into a target zone purely by copying human demonstrations.

Result over 2 episodes: 1 success, 1 failure (success rate 50%; the
published benchmark is ~78% over many more trials).

What this taught me:
- The brain was NEVER programmed with "push left, then turn" rules — it
  copied demonstrations, same idea as my racecar (behavior cloning), but
  for a robot. The recipe I'll use on my real arm is identical.
- Success rate (successes / trials) is THE metric in robot learning.
- Even good robot brains fail regularly. The job is pushing the number up.

Videos: media/sim_pusht_success.mp4 and media/sim_pusht_fail.mp4
(both kept on purpose — failures are data, not shame).

## Day 3 — Dec 30, 2026: New machine, real arms, first calibration 🦾

Big day. The correct SO-ARM101 kit finally arrived (assembled: white
follower + black leader + camera — after the wrong-kit adventure, always
check the SKU before checkout). Physically set both arms up following a
setup video.

Also: fresh computer (Windows, ASUS Zenbook 14), so the whole toolchain
had to be rebuilt: Miniforge + Python 3.10 + LeRobot 0.4.4 + the Feetech
servo driver (same versions as the old Mac — same recipes, new kitchen).

First contact: each arm shows up as a "COM port" (Windows' name for a USB
gadget). Pinged the follower on COM7 — all 6 motors answered with their
factory-set IDs (1-6). The kit comes pre-configured, so the motor-ID
setup step could be skipped.

Calibrated BOTH arms (homing offsets + min/max range per joint — teaching
the computer where each joint's "middle" and "ends" are). Honest log: the
follower took 3 attempts. Attempt 1: wiggled too shy (shoulder covered 3%
of its range). Attempt 2: joint-by-joint coaching, better but the wrist
never moved in its window. Attempt 3: live on-screen scoreboard showing
MIN/NOW/MAX per joint — that worked. Lesson: calibration quality is
visible in the numbers immediately; ranges don't lie.

Next: teleoperation — move the black leader arm by hand and the white
follower copies it live. This is how demonstration data gets recorded.

## Day 4 — Jan 1, 2027: GitHub plumbing + the daily green square 🟩

Set up git on the new PC: fresh SSH key, cloned the project repos.
Also formalizing the daily-commit habit: one REAL commit per day (devlog
line, radar note, progress — never empty filler). A streak of honest days
beats a streak of green squares with nothing behind them.

新年快乐 — first commit of 2027.

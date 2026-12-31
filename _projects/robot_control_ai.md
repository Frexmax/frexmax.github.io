---
layout: page
title: RobotControlAI
description: Deep reinforcement learning for a simulated robot arm that reaches, pushes and lifts objects
img: assets/img/projects/robot_control_ai.jpg
og_image: /assets/img/og/robot_control_ai.jpg # link-preview card (1200x630)
importance: 3
category: AI
github: https://github.com/Frexmax/RobotControlAI
---

**Year:** 2026

RobotControlAI trains a simulated **Franka Panda** robot arm to **reach** a target position and to **push** and **lift** a cube to a goal, using
**DDPG** (Deep Deterministic Policy Gradient). The physics simulation runs in [PyBullet](https://pybullet.org/).

{% include figure.liquid loading="eager" path="assets/img/projects/robot_control_ai.jpg" alt="Simulated Franka Panda robot arm on a table in PyBullet, holding a small cube in its gripper" title="The PyBullet simulation" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    The simulated Franka Panda arm in PyBullet, holding the cube in its gripper.
</div>

## Highlights

- **Four tasks:** reach, push, rise (lift), and a two-stage variant that first grasps the cube and then lifts it to a goal, with a
  separate network for each stage.
- **DDPG training loop** with target networks, Polyak averaging and Ornstein-Uhlenbeck exploration noise.
- **Replay buffers:** uniform, prioritized, and Hindsight Experience Replay (HER) for sparse-reward, goal-conditioned training.
- **Parallel data collection** across multiple worker processes through a vectorized environment.
- State and goal normalization, a reward-based exploration schedule, and logging of reward, loss and reach rate during training.
- Pretrained checkpoints for each task, so a trained policy can be watched in the PyBullet viewer without training from scratch.

**Stack:** Python, TensorFlow/Keras, PyBullet, NumPy, Numba

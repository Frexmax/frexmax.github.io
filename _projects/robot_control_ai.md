---
layout: page
title: RobotControlAI
description: Deep reinforcement learning for a simulated robot arm that reaches, pushes and lifts objects
importance: 3
category: AI
github: https://github.com/Frexmax/RobotControlAI
---

RobotControlAI trains a simulated **Franka Panda** robot gripper to **reach**, **push** and **lift** a cube to a goal position, using
**DDPG** (Deep Deterministic Policy Gradient). The physics simulation runs in [PyBullet](https://pybullet.org/).

## Highlights

- **Four tasks:** reach, push, rise (lift), and a two-stage variant that first catches the cube and then lifts it to a goal, with a
  separate network for each stage.
- **DDPG training loop** with target networks, Polyak averaging and Ornstein-Uhlenbeck exploration noise.
- **Replay buffers:** uniform, prioritized, and Hindsight Experience Replay (HER) for sparse-reward, goal-conditioned training.
- **Parallel data collection** across multiple worker processes through a vectorized environment.
- State and goal normalization, a reward-based exploration schedule, and logging of reward, loss and reach rate during training.
- Pretrained checkpoints for each task, so a trained policy can be watched in the PyBullet viewer without training from scratch.

**Stack:** Python, TensorFlow/Keras, PyBullet, NumPy, Numba

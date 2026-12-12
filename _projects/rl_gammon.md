---
layout: page
title: RL-Gammon
description: A reinforcement learning backgammon agent, built to compete in the ICGA Computer Olympiad
importance: 2
category: AI
github: https://github.com/AttackingOrDefending/RL-Gammon
---

RL-Gammon is a reinforcement learning agent for **backgammon**, developed together with
[AttackingOrDefending](https://github.com/AttackingOrDefending).

The project combines several approaches to learning and playing the game:

- **Temporal-difference learning** of value models, in the spirit of TD-Gammon
- **MuZero-style self-play**, including Gumbel-based action selection
- **Search** over backgammon's chance nodes with star-minimax, plus rollouts and anytime search under a time budget
- Dedicated handling of **doubling-cube decisions** and the **endgame**

The game itself runs on [OpenSpiel](https://github.com/google-deepmind/open_spiel). The repository also includes tooling to enter the bot in
the **ICGA Computer Olympiad**: it converts between the Olympiad's move format and OpenSpiel's internal actions, and can play fully
autonomously through the Discord Computer Olympiad Interface (DCOI).

The codebase is tested with pytest and checked with mypy and ruff in CI.

**Stack:** Python, PyTorch, OpenSpiel

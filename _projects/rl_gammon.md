---
layout: page
title: RL-Gammon
description: A reinforcement learning backgammon agent, built to compete in the ICGA Computer Olympiad
img: assets/img/projects/rl_gammon_board.png
og_image: /assets/img/og/rl_gammon.jpg # link-preview card (1200x630)
importance: 2
category: AI
github: https://github.com/AttackingOrDefending/RL-Gammon
---

**Year:** 2026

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

{% include figure.liquid loading="eager" path="assets/img/projects/rl_gammon_dashboard.jpg" alt="RL-Gammon ICGA dashboard showing a won game against Joueur_Olympiad: the board at turn 38, win-probability, gammon, pip-count, think-time, search-depth and luck charts, both players' clocks, the evaluation and gnubg's verdict on the move" title="The ICGA dashboard" class="img-fluid rounded z-depth-1" %}

<div class="caption">
    The ICGA dashboard replaying a game RL-Gammon won against Joueur_Olympiad: the board at any turn, charts of win probability (ours
    against gnubg), gammon chances, pip count, think time, search depth and luck, both players' clocks, and gnubg's verdict on each move.
</div>

The codebase is tested with pytest and checked with mypy and ruff in CI.

**Stack:** Python, PyTorch, OpenSpiel

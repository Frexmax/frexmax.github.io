---
layout: page
title: BoardGameAI
description: AlphaZero-style self-play agents for Tic-Tac-Toe, Connect 4 and Checkers
img: assets/img/projects/checkers.png
og_image: /assets/img/og/board_game_ai.jpg # link-preview card (1200x630)
importance: 1
category: AI
github: https://github.com/Frexmax/BoardGameAI
---

**Year:** 2023

BoardGameAI trains reinforcement learning agents to play three board games of increasing difficulty: **Tic-Tac-Toe**, **Connect 4** and
**Checkers**. Each agent learns purely through self-play, using an Actor-Critic neural network guided by Monte Carlo Tree Search (MCTS), the
same general approach popularized by AlphaZero. No human game data is used: the agent starts from random play and improves by playing against
itself.

<div class="row justify-content-sm-center">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/checkers.png" title="Checkers environment" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The Checkers environment, one of three games implemented from scratch with PyGame and NumPy.
</div>

## How it works

Each training iteration repeats the same cycle:

1. **Self-play:** the current best model, combined with MCTS, plays full games against itself across multiple worker processes, recording
   board states, MCTS-refined move probabilities and game outcomes.
2. **Training:** samples from a replay buffer train the Actor-Critic network to predict both a move distribution (policy) and an expected
   outcome (value).
3. **Testing:** the new network plays against a random agent as a sanity check.
4. **Tournament:** the new network plays the previous best and only replaces it if it wins a large enough share of games, so training never
   regresses.

All three games share the same training, MCTS and Actor-Critic code; each game only supplies its own environment behind a common
`reset` / `step` / `render` interface. Multiprocessing speeds up self-play, and Numba JIT-compiles move generation.

**Stack:** Python, TensorFlow/Keras, NumPy, Numba, PyGame, Matplotlib

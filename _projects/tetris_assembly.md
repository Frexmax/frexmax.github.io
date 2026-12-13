---
layout: page
title: Tetris in x86-64 Assembly
description: A complete Tetris game written in 6,699 lines of x86-64 assembly
img: assets/img/projects/tetris.png
og_image: /assets/img/og/tetris_assembly.jpg # link-preview card (1200x630)
importance: 1
category: software
github: https://github.com/Frexmax/Tetris-x86-64-Assembly
---

**Year:** 2024

A full Tetris game written in **x86-64 assembly**, built for the Computer Organisation course (CSE1400) at TU Delft together with
[batm0use](https://github.com/batm0use). The game logic spans 6,699 lines of assembly, relying on careful use of CPU instructions, registers
and the stack; the [raylib](https://www.raylib.com/) library is called for the window, graphics, music and keyboard input.

<div class="row justify-content-sm-center">
    <div class="col-sm-5 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/tetris.png" title="Tetris start screen" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The start screen, with the next block, score, level and top-5 high scores.
</div>

## Gameplay

The gameplay follows the original, with a few differences:

- The level increases every 5 blocks, gradually speeding up the falling blocks.
- Each point in the score corresponds to one cleared row.
- The top 5 scores are saved between games.

Blocks are rotated with the up arrow, moved with the left and right arrows, and dropped faster with the down arrow.

**Stack:** x86-64 assembly (AT&T syntax, assembled with GCC), raylib, Make, Linux

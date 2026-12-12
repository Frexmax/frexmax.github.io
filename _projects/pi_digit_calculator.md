---
layout: page
title: Pi Digit Calculator
description: A web app that computes digits of π in background tasks with Flask and Celery
img: assets/img/projects/pi_calculator.png
importance: 2
category: software
github: https://github.com/Frexmax/PI-Digit-Calculator
---

A web application that calculates digits of **π** asynchronously, built as part of an application to the JetBrains _PostTagger Reimagined_
internship.

<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/pi_calculator.png" title="Result page" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The result page after a calculation has finished.
</div>

## How it works

- The user enters how many digits they need (1 to 50) in a **Flask** web form.
- The request enqueues a **Celery** task that performs the calculation in the background, so the web server never blocks.
- The result page polls a `/check_progress` endpoint, which reports the task's state, its progress from 0 to 1, and the result once it is
  ready.

The whole stack runs with **Docker Compose**, and GitHub Actions CI builds the app, runs the tests, type-checks the code with mypy and builds
the Docker image.

**Stack:** Python, Flask, Celery, Docker Compose, GitHub Actions, mypy

---
layout: default
title: "Mechanical ventilation control at NeurIPS 2021"
description: "The two tasks proposed for the 2021 mechanical ventilation control competition, with the original paper and public code."
permalink: /deluca-lung-old/
---

# Machine learning for mechanical ventilation control

[Earlier projects](/projects/#earlier-projects) · NeurIPS 2021 competition archive

The [Venti project](/venti/) studied how to control a mechanical ventilator connected to an artificial lung. The 2021 competition proposal invited researchers to tackle two parts of that problem.

1. **Learn a simulator.** Given the inputs to the ventilator and the corresponding sensor readings, predict how the system responds to new inputs.
2. **Learn a controller.** Choose inputs that make the measured pressure follow a target waveform across different settings of the artificial lung.

The proposed first phase used recorded measurements and pretrained simulators. The second phase called for remote experiments with the physical apparatus.

## Ventilator pressure prediction

The [2021 Kaggle competition](https://www.kaggle.com/competitions/ventilator-pressure-prediction) focused on the first task. Given a sequence of control inputs and the artificial lung settings, teams predicted the pressure at each step of a breath. The competition has closed.

[Baseline paper](https://arxiv.org/abs/2102.06779) · [Archived research code](https://github.com/google/deluca-lung) · [Venti project and citation](/venti/)

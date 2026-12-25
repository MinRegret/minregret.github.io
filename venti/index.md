---
layout: default
title: "Venti: Learning to control ventilators"
description: "A 2021 study of learning-based control on a mechanical ventilator connected to an artificial lung."
permalink: /venti/
---

# Venti

[Earlier projects](/projects/#earlier-projects) · 2021

How closely can a controller follow a target pressure waveform as the properties of a lung change? We studied this question on a mechanical ventilator connected to an artificial lung.

We trained a simulator on measurements from the apparatus, then used the simulator to train neural network controllers. In our experiments, these controllers tracked the target pressure more accurately than the hand-tuned PID controllers we tested. They also adapted better across different settings of the artificial lung.

The code and experiments are preserved for research and teaching. The software is not intended for clinical use.

[Paper](https://arxiv.org/abs/2102.06779) · [Archived code](https://github.com/google/deluca-lung) · [Controller demo](https://github.com/MinRegret/deluca-lung/blob/main/demo/2021-07-18%20controller%20demo.ipynb) · [Google project page](https://sites.google.com/view/gbrainprinceton/projects/ml-for-ventilation)

## Competition

The [2021 competition proposal](/deluca-lung-old/) described two tasks based on the experiment. Participants would learn a simulator from measurements or design a controller that could follow a target pressure waveform.

## Citation

```bibtex
@article{suo2021machine,
  title   = {Machine Learning for Mechanical Ventilation Control},
  author  = {Suo, Daniel and Agarwal, Naman and Xia, Wenhan and
             Chen, Xinyi and Ghai, Udaya and Yu, Alexander and
             Gradu, Paula and Singh, Karan and Zhang, Cyril and
             Minasyan, Edgar and LaChance, Julienne and Zajdel, Tom and
             Schottdorf, Manuel and Cohen, Daniel and Hazan, Elad},
  journal = {arXiv preprint arXiv:2102.06779},
  year    = {2021},
  url     = {https://arxiv.org/abs/2102.06779}
}
```

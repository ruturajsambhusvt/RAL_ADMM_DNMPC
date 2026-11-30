# Distributed NMPC for Cooperative Payload Transportation

Source of the project page for

> **ADMM-Based Safety-Critical Distributed NMPC for Cooperative Transportation by Quadrupedal Robots**
> Ruturaj S. Sambhus, Kapi Ketan Mehta, Yicheng Zeng, Kaveh Akbari Hamed
> *IEEE Robotics and Automation Letters*, vol. 12, no. 1, pp. 256–263, 2027

[Project page](https://ruturajsambhusvt.github.io/RAL_ADMM_DNMPC/) ·
[Paper](https://doi.org/10.1109/LRA.2026.3752374) ·
[arXiv](https://arxiv.org/abs/2607.17007) ·
[Video](https://youtu.be/w8hg52T8Luc)

Each robot in the team solves its own nonlinear MPC with local copies of the shared payload trajectory and of every interaction wrench. ADMM drives the copies to consensus at 60 Hz, while acceleration-level holonomic coupling constraints and higher-order control barrier functions for obstacle avoidance stay inside every local problem.

## Code

The code is not released yet. This repository will link to it, or hold it, when it is.

This repository holds the website, in `docs/`, served by GitHub Pages.

## Citation

```bibtex
@article{sambhus2027admm,
  author  = {Sambhus, Ruturaj S. and Mehta, Kapi Ketan and
             Zeng, Yicheng and Akbari Hamed, Kaveh},
  title   = {{ADMM}-Based Safety-Critical Distributed {NMPC} for
             Cooperative Transportation by Quadrupedal Robots},
  journal = {IEEE Robotics and Automation Letters},
  volume  = {12},
  number  = {1},
  pages   = {256--263},
  year    = {2027},
  doi     = {10.1109/LRA.2026.3752374}
}
```

## Acknowledgment

The work of R. S. Sambhus and K. Akbari Hamed is supported by the National Science Foundation under Grant 2423725.

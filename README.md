<div align="center">

<p align="center">
  <a href="https://energywam.github.io"><img src="assets/logo.webp" alt="EnergyWAM logo" height="88"/><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg"/><source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.svg"/><img src="assets/wordmark-light.svg" alt="EnergyWAM" height="72"/></picture></a>
</p>

### JEPA-Based World Action Modeling with Spatiotemporal Planning Potentials for Autonomous Driving

**Yulong Bai**<sup>1</sup>, **Jiatong Du**<sup>1</sup>, **Xiao Chen**<sup>1</sup>, **Hui Sun**<sup>2</sup>, **Qian Zhang**<sup>2</sup>, **Yanjun Huang**<sup>1*</sup>

<sup>1</sup>Tongji University &nbsp;&middot;&nbsp; <sup>2</sup>Horizon Robotics &nbsp;&middot;&nbsp; <sup>*</sup>Corresponding author

[![Project Page](https://img.shields.io/badge/Project_Page-EnergyWAM-efb45d?style=for-the-badge&logo=googlechrome&logoColor=171007)](https://energywam.github.io)
![arXiv](https://img.shields.io/badge/arXiv-Coming_Soon-555555?style=for-the-badge&logo=arxiv&logoColor=white)
![Models](https://img.shields.io/badge/Models-Coming_Soon-555555?style=for-the-badge&logo=huggingface&logoColor=white)

<br/>

<a href="https://energywam.github.io">
  <img src="assets/teaser.webp" alt="EnergyWAM HUGSIM Extreme closed-loop driving demo with predicted planning potentials" width="100%"/>
</a>

**Project Page:** [https://energywam.github.io](https://energywam.github.io) &nbsp;&middot;&nbsp; *Click the animation above to explore interactive NAVSIM planning potentials, full HUGSIM closed-loop videos, and complete benchmark tables.*

</div>

---

## Release Plan

> **Code and pretrained checkpoints are coming soon.** Please stay tuned and star/watch this repository for updates.

- [x] Release the [project page](https://energywam.github.io) with interactive NAVSIM planning potentials and HUGSIM closed-loop demos
- [ ] Release the paper on arXiv
- [ ] Release training and evaluation code (NAVSIM v2 & HUGSIM)
- [ ] Release pretrained checkpoints

---

## Abstract

World action models unify scene prediction and ego-motion planning. While scene prediction describes how the spatial layout of the environment will change, planning also requires anticipating how those changes will shape the ego vehicle’s motion choices. We present EnergyWAM, which uses continuous-valued spatiotemporal planning potentials to represent this spatial influence and a joint-embedding predictive architecture to model scene evolution in visual latent space. Current obstacle and lane potentials provide dense supervision for an energy context inferred from historical multi-view images and driving conditions. Conditioned on this context and trained with truncated joint rollouts that expose the model to its own intermediate predictions, EnergyWAM jointly generates future obstacle potentials, visual latents, and ego trajectories, while feeding learned energy features back through cross-attention and channel modulation to guide both visual prediction and motion planning. EnergyWAM achieves an Extended Predictive Driver Model Score of 92.1 on NAVSIM v2 and a zero-shot closed-loop driving score of 0.4664 across 436 scenarios on HUGSIM. Ablation studies further demonstrate that integrating energy prediction and feedback into world action models and adopting truncated joint rollout training improve planning performance on both benchmarks.

---

## Method Overview

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/framework-dark.png"/>
    <source media="(prefers-color-scheme: light)" srcset="assets/framework-light.png"/>
    <img src="assets/framework-light.png" alt="EnergyWAM architecture and training stages" width="100%"/>
  </picture>
</p>

EnergyWAM builds on a JEPA-based multi-view visual backbone to encode historical observations into visual context and uses driving-conditioned spatial queries—supervised by current obstacle and lane potentials—to extract a reusable energy context. Inside the 12-block Joint Energy, Visual, and Action (EVA) Flow Predictor, the energy stream reads cross-stream context and feeds updated energy features back via cross-attention and channel modulation to jointly denoise future visual latents, obstacle potentials, and ego trajectories. Training proceeds in two stages: Stage 1 aligns visual and energy representations with continuous-time flow interpolation, and Stage 2 activates the action stream under truncated joint rollouts aligned to four-step inference.

---

## Main Results

| Benchmark | Setting | Scenarios | Metric | EnergyWAM |
| :--- | :--- | :---: | :---: | :---: |
| **NAVSIM v2 (NAVTEST)** | Single-stage | 12,146 | EPDMS (%) &uarr; | **92.1** |
| **HUGSIM** | Zero-shot closed-loop | 436 | HD &uarr; | **0.4664** |

Full comparison tables against state-of-the-art end-to-end planners, VLA models, and world action models (Tables I & II) are available on the [Project Page](https://energywam.github.io/#results).

---

## Citation

If you find EnergyWAM helpful for your research, please consider citing:

```bibtex
@misc{energywam,
  title  = {{EnergyWAM}: {JEPA}-Based World Action Modeling with Spatiotemporal Planning Potentials for Autonomous Driving},
  author = {Yulong Bai and Jiatong Du and Xiao Chen and Hui Sun and Qian Zhang and Yanjun Huang},
  year   = {2027},
  url    = {https://energywam.github.io}
}
```

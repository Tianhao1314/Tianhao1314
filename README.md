# Tianhao Wu · 吴天昊

I’m seeking a PhD position in **world models for embodied AI**. I’m completing an M.Sc. in Mechatronics at FAU Erlangen-Nürnberg, with graduation expected in February 2027.

[Research website](https://tianhao1314.github.io/) · [中文主页](https://tianhao1314.github.io/cn.html) · [Email](mailto:Tianhao.Wu.Mechatronik@outlook.com)

## Master’s research · Point cloud color compression

I led the design and implementation of a codec that achieved **state-of-the-art (SOTA) rate–distortion performance** in my 10-bit 8iVFB and Owlii tests. It used fewer bits than both MPEG G-PCC v23 and Unicorn at matched color quality on all eight static test frames.

**Average attribute bitrate saved by my model** · Four frames per dataset, one from each sequence. I computed BD-rate over the quality range shared by each pair of curves.

| Reference codec | Quality matched | 8iVFB | Owlii |
| --- | --- | ---: | ---: |
| MPEG G-PCC v23 | YUV-PSNR | **34.4%** | **38.5%** |
| MPEG G-PCC v23 | Y-PSNR | 39.9% | 41.7% |
| Unicorn | YUV-PSNR | 17.1% | 14.6% |
| Unicorn | Y-PSNR | 20.1% | 17.4% |

[![Attribute BD-rate for each of the eight frames, with G-PCC v23 and Unicorn as references. All values are negative for both metrics.](https://raw.githubusercontent.com/Tianhao1314/Tianhao1314/main/research/figures/bd-rate.svg)](https://tianhao1314.github.io/#rd-explorer)

Against Unicorn, YUV bitrate savings ranged from **5.3% on Soldier** to **34.5% on Redandblack**. [Inspect all eight rate–distortion curves and the measured points](https://tianhao1314.github.io/#rd-explorer).

I extended [Unicorn](https://github.com/NJUVISION/Unicorn) in PyTorch and trained a single model across nine rate settings. I redesigned how the encoder uses a coarse reconstruction to represent color prediction errors. By training matched variants and counting bits at each resolution, I found that spending more bits at coarse scales reduced the total bitrate.

[How I tested the idea](https://github.com/Tianhao1314/Tianhao1314/blob/main/research/point-cloud-color.md) · [Compare the results](https://tianhao1314.github.io/#compression) · [中文研究介绍](https://tianhao1314.github.io/cn.html#compression)

## PhD interests · What should a robot remember before it acts?

A robot can push the same object near its center or near an edge. What geometry, motion and contact information must a compact 3D representation retain to predict the different outcomes?

In compression, I measured how much information a model needs to reconstruct a scene. In a separate teleoperation simulation, I learned equations for how position and stiffness change over time. For my PhD, I want to study which details a model needs to predict the consequences of a sequence of actions.

## Other selected work

| Area | Work and evidence |
| --- | --- |
| [Motion prediction and system identification](https://github.com/Tianhao1314/semg-impedance-prediction) | I compared five models on synthetic muscle and motion signals. In a separate SINDy analysis with supplied muscle inputs, a change in signal generation increased the number of active terms from **44 to 83** even as mean position error at 100 ms stayed at **7.0 mm**. [Robustness study](https://github.com/Tianhao1314/semg-impedance-prediction#robustness-ablation-may-2026) |
| [Multiscale 3D representations](https://github.com/Tianhao1314/pcc-corpus-probe) | I built a tool to compare occupancy distributions by octree level. [Explore a synthetic example](https://tianhao1314.github.io/#experiment) where similar means hide different spatial patterns. |
| [PCGCv2 reproduction](https://github.com/Tianhao1314/pcgcv2-reproduction) | I evaluated the authors’ geometry compression checkpoints at 28 operating points on 8iVFB. The largest D1 or D2 PSNR difference from their reference tables was **0.0025 dB**. [Report](https://github.com/Tianhao1314/pcgcv2-reproduction/blob/main/report/PCGCv2_Reproduction_Report.pdf) |

## Research tools and writing

- [Rate–distortion evaluation](https://github.com/Tianhao1314/pcc-eval-toolkit) · BD-rate validity checks, matched-quality comparisons and tests for codec consistency.
- [Training on shared GPUs](https://github.com/Tianhao1314/slurm-resilient-training) · Slurm job dependencies and checkpoint recovery across time limits.
- [Multimodal prediction and dynamics](https://tianhao1314.github.io/notes.html#multimodal) · Notes on what a predictor observes and how to inspect its predictions.
- [Point cloud compression notes](https://github.com/Tianhao1314/pcc-notes) · Five chapters, a reading map and an English–Chinese glossary.

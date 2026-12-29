# Tianhao Wu · 吴天昊

I’m seeking a PhD position in **world models for embodied AI**. I’m completing an M.Sc. in Mechatronics at FAU Erlangen-Nürnberg, with graduation expected in February 2027.

[Research website](https://tianhao1314.github.io/) · [中文主页](https://tianhao1314.github.io/cn.html) · [Email](mailto:Tianhao.Wu.Mechatronik@outlook.com)

## Master’s research · Learning to compress point cloud colors

**I led the method design and experiments.** I extended the [Unicorn](https://github.com/NJUVISION/Unicorn) codec in PyTorch, trained one model across nine rate settings and evaluated the resulting bitstreams.

Unicorn used a coarse reconstruction to predict color. I noticed that the next stage saw only the prediction error. I redesigned that stage to use the coarse reconstruction too, then trained matched variants to isolate the effect. I traced the savings to a shift in how the encoder spent its bits across resolutions.

My full model reduced attribute BD-rate by **17.1% on 8iVFB** and **14.6% on Owlii** relative to the public Unicorn models at matched YUV-PSNR. Each result averages four static frames with 10-bit geometry.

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

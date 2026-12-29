# Tianhao Wu · 吴天昊

I study **3D vision and learned point cloud compression**. I’m finishing an M.Sc. in Mechatronics at FAU Erlangen-Nürnberg (expected February 2027) and seeking a PhD position in computer vision.

[Research website](https://tianhao1314.github.io/) · [中文主页](https://tianhao1314.github.io/cn.html) · [Email](mailto:Tianhao.Wu.Mechatronik@outlook.com)

At FAU’s Multimedia Communications and Signal Processing chair, I designed and implemented models for compressing point cloud color, trained them on a shared GPU cluster, and ran controlled experiments to measure the trade-off between bitrate, reconstruction quality and decoding time.

## Selected work

| Research question | What I built or tested |
| --- | --- |
| [How do two point cloud datasets differ?](https://github.com/Tianhao1314/pcc-corpus-probe) | I built a Python tool that compares occupancy distributions across octree levels. [Explore a synthetic example](https://tianhao1314.github.io/#experiment) where similar means hide different distributions. |
| [When is a bitrate comparison valid?](https://github.com/Tianhao1314/pcc-eval-toolkit) | I implemented BD-rate and BD-quality checks, a matched-quality comparison for single measurements, and tests for codec reproducibility. |
| [Can I reproduce PCGCv2’s geometry results?](https://github.com/Tianhao1314/pcgcv2-reproduction) | I evaluated the authors’ released checkpoints at 28 operating points on 8iVFB. The largest D1 or D2 PSNR difference from their reference tables was **0.0025 dB**. [Report](https://github.com/Tianhao1314/pcgcv2-reproduction/blob/main/report/PCGCv2_Reproduction_Report.pdf) |

## Engineering and earlier work

- [Training across Slurm time limits](https://github.com/Tianhao1314/slurm-resilient-training) — Bash templates for resuming GPU jobs from checkpoints and coordinating writers.
- [Prediction for robotic teleoperation](https://github.com/Tianhao1314/semg-impedance-prediction) — a simulation comparing five sequence models over three prediction horizons using synthetic sEMG and motion signals.
- [Point cloud compression notes](https://github.com/Tianhao1314/pcc-notes) — five chapters, a reading map and an English–Chinese glossary.

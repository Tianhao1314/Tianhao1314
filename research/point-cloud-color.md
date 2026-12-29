# Where should a point cloud encoder use context?

[Research profile](https://github.com/Tianhao1314) · [Interactive results](https://tianhao1314.github.io/#compression) · [中文介绍](https://tianhao1314.github.io/cn.html#compression)

At FAU Erlangen-Nürnberg, I led the method design, implemented the codec in PyTorch, trained the models and ran the experiments. I built on [Unicorn](https://github.com/NJUVISION/Unicorn) and studied how to encode color when the decoder already knows the position of each point.

## Full codec results

My codec achieved **state-of-the-art (SOTA) rate–distortion performance** in my comparison of static point cloud color codecs on 10-bit 8iVFB and Owlii. It had the lowest average attribute bitrate at matched quality among the codecs I evaluated on both test sets. The figures below show the mean bitrate savings relative to two reference codecs I ran directly.

| Reference codec | Quality matched | 8iVFB | Owlii |
| --- | --- | ---: | ---: |
| MPEG G-PCC v23 | YUV-PSNR | **34.4%** | **38.5%** |
| MPEG G-PCC v23 | Y-PSNR | 39.9% | 41.7% |
| Unicorn | YUV-PSNR | 17.1% | 14.6% |
| Unicorn | Y-PSNR | 20.1% | 17.4% |

- **MPEG G-PCC v23.** I ran TMC13 v23 under the C1 test condition, with lossless octree geometry and lossy RAHT attributes. I used six attribute quantization settings (22, 28, 34, 40, 46 and 51) and a chroma offset of zero.
- **Unicorn.** I combined the three public models over their respective rate ranges. My model covered the same nine operating points with one set of weights.

Each reference has its own rate–distortion curve. I computed the BD-rate against each reference separately, using only the quality interval shared with my model. For G-PCC, the overlap spanned 58–73% of the combined quality range across the frame and metric pairs. The percentages describe color bits only. Geometry bits are excluded.

## Frame-level results

The table gives positive savings. The chart uses signed BD-rate, so a point further left indicates fewer color bits at matched quality. Each dataset mean gives the four frames equal weight.

![Frame-level BD-rate against G-PCC v23 and Unicorn for color and luminance. Every frame shows a reduction.](figures/bd-rate.svg)

The mean hides a wide spread. Relative to Unicorn at matched YUV-PSNR, my model saved **5.3% on Soldier** and **34.5% on Redandblack**. These measurements describe the sampled frames. They do not measure temporal compression or stability over an entire sequence.

### Rate–distortion curves

I used Akima interpolation of log attribute bitrate as a function of PSNR to compute BD-rate. The lines here simply connect measurements. Each plot uses a logarithmic bitrate axis. Higher PSNR at the same bitrate is better.

[Choose a frame and inspect measured values and integration intervals](https://tianhao1314.github.io/#rd-explorer) · [中文交互图](https://tianhao1314.github.io/cn.html#rd-explorer)

![Color quality versus attribute bitrate on four 8iVFB and four Owlii frames, with six G-PCC, nine Unicorn and nine proposed-model points per frame.](figures/rd-yuv.svg)

<details>
<summary>Show the eight luminance curves (Y-PSNR)</summary>

![Luminance rate–distortion curves for the same eight frames and three codecs.](figures/rd-y.svg)

</details>

Test data came from 8iVFB © 8i Corporation, E. d’Eon et al., MPEG m40059 (2017), and [Owlii](https://mpeg.expert/pcc/index.html%3Fpage_id=1083.html) © Owlii Inc., Y. Xu, Y. Lu and Z. Wen, *Owlii Dynamic human mesh sequence dataset*, ISO/IEC JTC1/SC29/WG11 m41658, 120th MPEG Meeting, Macau, October 2017.

## The design decision

Imagine two points with the same error in predicted color. One might belong to a smooth surface and the other to a sharp boundary. Should the encoder keep the same information about both?

The baseline already used a coarse reconstruction to predict color. I found that the next step, which decides how to represent the remaining error, saw only that error. I proposed using the coarse reconstruction at this step, then implemented and tested the change. That information was already available at both ends of the codec.

## How I isolated the effect

I trained two variants that differed in whether this stage received the extra input. I then counted bits at each resolution. The model learned to spend more bits on a coarse description of the scene. The finer levels needed fewer bits to encode corrections, and the savings there outweighed the extra cost. I had set a rate penalty for the whole representation, leaving the model free to distribute bits across levels.

I also tested whether decoding a subset of values first could help compress the rest. It saved bits without changing the reconstructed colors, but decoding took **43–44% longer** on an NVIDIA A100. For a latency-sensitive application, I would evaluate that cost separately from the gain in compression.

## Controlled experiments

Giving the encoder the additional input saved **12.5% on each dataset** at matched YUV-PSNR. Each row below isolates one change. The baselines differ from those in the full codec comparison, so the percentages cannot be added.

| Change and reference | 8iVFB · YUV | Owlii · YUV | 8iVFB · Y | Owlii · Y |
| --- | ---: | ---: | ---: | ---: |
| Encoder context vs. the matched variant without it | 12.5% | 12.5% | 13.9% | 13.3% |
| Two-pass vs. single-pass entropy coding in the same codec | 3.6% | 4.6% | 3.6% | 4.6% |

## How I checked the results

- **Training.** When I trained across all rates from scratch, some runs stopped transmitting useful detail. I addressed this by training at a fixed rate first and then extending the model to multiple rates. One model then covered all nine settings used for the 10-bit tests.
- **Test scope.** I used one static frame from each of four sequences per dataset, with 10-bit geometry and 8-bit color. The full model saved bits on all eight frames at matched YUV-PSNR.
- **Bit accounting.** I measured actual attribute bitstreams, including headers and side information. In timing runs, I checked that decoding reproduced the encoder’s reconstruction bit for bit.
- **Quality.** Y measures luma. YUV combines the three component PSNRs with weights of 6, 1 and 1. I computed BD-rate over the shared quality interval for each frame and averaged the four results per dataset. I checked the main comparisons using both Akima and PCHIP interpolation.

My [public evaluation toolkit](https://github.com/Tianhao1314/pcc-eval-toolkit) illustrates the measurement procedure with synthetic curves and tests.

# Where should a point cloud encoder use context?

[Research profile](https://github.com/Tianhao1314) · [Interactive results](https://tianhao1314.github.io/#compression) · [中文介绍](https://tianhao1314.github.io/cn.html#compression)

In my master’s research at FAU Erlangen-Nürnberg, I led the method design, implemented the changes in PyTorch, trained the models and ran the experiments. I built on the public [Unicorn codec](https://github.com/NJUVISION/Unicorn) for point cloud attributes. I focused on the bits needed to represent color when the decoder already knows where each point is.

## The design decision

Imagine two points with the same error in predicted color. One might belong to a smooth surface and the other to a sharp boundary. Should the encoder keep the same information about both?

The baseline already used a coarse reconstruction to predict color. I found that the next step, which decides how to represent the remaining error, saw only that error. I proposed using the coarse reconstruction at this step, then implemented and tested the change. That information was already available at both ends of the codec.

## How I isolated the effect

I trained two variants that differed in whether this stage received the extra input. I then counted bits at each resolution. The model learned to spend more bits on a coarse description of the scene. The finer levels needed fewer bits to encode corrections, and the savings there outweighed the extra cost. I had set a rate penalty for the whole representation, leaving the model free to distribute bits across levels.

I also tested whether decoding a subset of values first could help compress the rest. It saved bits without changing the reconstructed colors, but decoding took **43–44% longer** on an NVIDIA A100. For a latency-sensitive application, I would evaluate that cost separately from the gain in compression.

## What the comparisons measure

In the encoder experiment, the extra input alone reduced attribute BD-rate by an average of **12.5% on each dataset** at matched YUV-PSNR. The table reports **attribute bitrate savings** in my master’s experiments. I compared the models at matched quality, first using color (YUV) and then luma (Y).

| Change and reference | 8iVFB · YUV | Owlii · YUV | 8iVFB · Y | Owlii · Y |
| --- | ---: | ---: | ---: | ---: |
| Encoder context vs. the matched variant without it | 12.5% | 12.5% | 13.9% | 13.3% |
| Two-pass vs. single-pass entropy coding in the same codec | 3.6% | 4.6% | 3.6% | 4.6% |
| Full model vs. the three public Unicorn models across their respective rate ranges | **17.1%** | **14.6%** | **20.1%** | **17.4%** |

The first comparison isolates one choice on separately trained models. The last measures the full system, including other changes and a different training schedule. The comparisons have different baselines, so their percentages cannot be added.

## How I checked the results

- **Training.** When I trained across all rates from scratch, some runs stopped transmitting useful detail. I addressed this by training at a fixed rate first and then extending the model to multiple rates. One model then covered all nine settings used for the 10-bit tests.
- **Test scope.** I used one static frame from each of four sequences per dataset, with 10-bit geometry and 8-bit color. The full model saved bits on all eight frames at matched YUV-PSNR.
- **Bit accounting.** I measured actual attribute bitstreams, including headers and side information. Geometry was identical across methods and excluded from the rate. In timing runs, I checked that decoding reproduced the encoder’s reconstruction bit for bit.
- **Quality.** Y measures luma. YUV combines the three component PSNRs with weights of 6, 1 and 1. I computed BD-rate over the shared quality interval for each frame and averaged the four results per dataset. I checked the main comparisons with a second interpolation method.

My [public evaluation toolkit](https://github.com/Tianhao1314/pcc-eval-toolkit) illustrates the measurement procedure with synthetic curves and tests.

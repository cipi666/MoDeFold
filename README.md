<div align="center">

# MoDeFold

### Modal-Degradation Joint Unfolding for All-in-One Medical Image Restoration

**International Conference on Learning Representations (ICLR 2027)**

[Ping Chen](https://openreview.net/profile?id=~Ping_Chen8)<sup>*</sup> · [Xiangming Wang](https://openreview.net/profile?id=~Xiangming_Wang1)<sup>*</sup> · [Yuxiang Jiang](https://openreview.net/profile?id=~Yuxiang_Jiang2) · [Yungeng Liu](https://openreview.net/profile?id=~Yungeng_Liu1)<br>
[Yongyong Chen](https://openreview.net/profile?id=~Yongyong_Chen1)<sup>†</sup> · [Jie Liu](https://openreview.net/profile?id=~Jie_Liu12) · [Jingyong Su](https://openreview.net/profile?id=~Jingyong_Su3) · [Haijin Zeng](https://openreview.net/profile?id=~Haijin_Zeng1)<sup>†</sup>

Harbin Institute of Technology, Shenzhen

<sup>*</sup> Equal contribution &nbsp;&nbsp; <sup>†</sup> Corresponding authors

[Overview](#overview) · [Results](#results) · [Citation](#citation)

</div>

> **Release status**  
> This repository currently contains the project overview. We are preparing the training and evaluation code for release.

## Overview

A CT scan can contain low-dose noise, streak artifacts, or both. At the same time, the appearance of healthy tissue varies across CT, MRI, and PET. How can a single restoration model decide which image features to preserve and which to correct?

**MoDeFold** learns a joint representation of the imaging modality and the degradation, then uses it to adapt a structural prior before each image enters a shared unfolding network.

1. **Learn what varies.** Two contrastive objectives supervise the same image token. One groups observations by imaging modality and the other by degradation type.
2. **Adapt the content prior.** The token modulates modality-specific features before vector quantization. During training, paired clean images provide reference codes that guide this adaptation.
3. **Guide the restoration updates.** The model fuses the continuous content features with the same token. The resulting condition guides channel attention and the correction at each unfolding stage in both frequency branches.

## Results

On our four-dataset benchmark, a single MoDeFold model improves mean PSNR by **1.126 dB** over R2R, the strongest baseline by mean PSNR.

| Dataset | Modality | Degradation | PSNR (dB) ↑ | SSIM ↑ |
| :--- | :--- | :--- | ---: | ---: |
| ACDC | Cardiac MRI | Low resolution | 27.6824 | 0.7831 |
| BraTS2021 | Brain MRI | Low resolution | 31.1950 | 0.9112 |
| COVID19CTscans | Thoracic CT | Low-dose noise | 36.0758 | 0.9700 |
| HCC-TACE-Seg | Abdominal CT | Low-dose noise and streaks | 44.3118 | 0.9829 |
| **Dataset mean** | | | **34.8163** | **0.9118** |

We average the per-image scores within each dataset and give all four datasets equal weight.

On the AMIR benchmark, a separate all-in-one model achieves **32.14 dB** for MRI super-resolution, **33.81 dB** for CT denoising, and **37.38 dB** for PET synthesis.

## Citation

```bibtex
@inproceedings{chen2027modefold,
  title     = {{MoDeFold}: Modal-Degradation Joint Unfolding for All-in-One Medical Image Restoration},
  author    = {Ping Chen and Xiangming Wang and Yuxiang Jiang and Yungeng Liu and
               Yongyong Chen and Jie Liu and Jingyong Su and Haijin Zeng},
  booktitle = {International Conference on Learning Representations},
  year      = {2027}
}
```

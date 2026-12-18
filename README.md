<div align="center">

# MoDeFold

### Modal-Degradation Joint Unfolding for All-in-One Medical Image Restoration

**International Conference on Learning Representations (ICLR 2027)**

[Ping Chen](https://openreview.net/profile?id=~Ping_Chen8)<sup>&#42;</sup> · [Xiangming Wang](https://openreview.net/profile?id=~Xiangming_Wang1)<sup>&#42;</sup> · [Yuxiang Jiang](https://openreview.net/profile?id=~Yuxiang_Jiang2) · [Yungeng Liu](https://openreview.net/profile?id=~Yungeng_Liu1)<br>
[Yongyong Chen](https://openreview.net/profile?id=~Yongyong_Chen1)<sup>†</sup> · [Jie Liu](https://openreview.net/profile?id=~Jie_Liu12) · [Jingyong Su](https://openreview.net/profile?id=~Jingyong_Su3) · [Haijin Zeng](https://openreview.net/profile?id=~Haijin_Zeng1)<sup>†</sup>

Harbin Institute of Technology, Shenzhen

<sup>&#42;</sup> Equal contribution &nbsp;&nbsp; <sup>†</sup> Corresponding authors

[Method](#method) · [Benchmark Data](#benchmark-data) · [Results](#results) · [Citation](#citation)

</div>

## Method

**MoDeFold** restores medical images with a shared unfolding network. Two contrastive objectives train a single image token to capture both imaging modality and degradation type. The token modulates modality-specific content features before vector quantization. Paired high-quality images provide clean reference codes during training. The model then fuses the continuous content features with the token to guide attention and restoration updates in both frequency branches.

## Benchmark Data

### MoDeFold benchmark

Sign in to Hugging Face and accept the access conditions on the [IMed-361M dataset page](https://huggingface.co/datasets/General-Medical-AI/IMed-361M). Download the four archives below from the [file list](https://huggingface.co/datasets/General-Medical-AI/IMed-361M/tree/main) or use the [Hugging Face CLI](https://huggingface.co/docs/huggingface_hub/en/guides/cli).

```bash
hf auth login
hf download General-Medical-AI/IMed-361M \
  ACDC.zip BraTS2021.zip COVID19CTscans.zip HCC-TACE-Seg.zip \
  --repo-type dataset --local-dir ./data/IMed-361M
```

**Preparing the restoration pairs.** IMed-361M provides the reference images. We generate degraded inputs offline and use the same pairs for all methods. For MRI we combine Fourier truncation with bicubic resampling. For CT we simulate Poisson–Gaussian noise and add directional streaks for HCC-TACE-Seg. Appendix D describes the simulation parameters and the 7:1:2 train/validation/test split.

The source archives do not include the MoDeFold split files or generated pairs. After generating the degraded images, record the relative paths in each dataset's `dataset.json` using `clean_image` (or `image`) for the reference and `degraded_image` for the input.

**Prior pretraining only.** The two prior encoders also use `FLARE22.zip`, `MMWHS_CT.zip`, `MMWHS_MR.zip`, and `PAPILA.zip` from the same collection. The unfolding network is trained and evaluated on the four datasets listed in the command above.

### AMIR benchmark

Download the preprocessed MRI super-resolution, CT denoising, and PET synthesis pairs from the [official AMIR repository](https://github.com/Yaziwel/All-In-One-Medical-Image-Restoration-via-Task-Adaptive-Routing#dataset) via [Google Drive](https://drive.google.com/drive/folders/12Qdkdms14Kfv3P60clyCURtnoFpLhFnX?usp=sharing) or [Baidu Netdisk](https://pan.baidu.com/s/1oBBG_Stcn7cfO8U49S146w?pwd=3x13) (access code `3x13`). Use the provided data splits and image pairs directly. The synthetic degradations above apply only to the MoDeFold benchmark.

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

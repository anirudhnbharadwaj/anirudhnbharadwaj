<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
      <img src="assets/banner-light.svg" width="100%" alt="Anirudh Narasimha Bharadwaj. Deep learning for 3D medical imaging: image registration, generative MRI enhancement, efficient foundation models.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0B1220?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://anirudhnbharadwaj.vercel.app/Anirudh_Bharadwaj_CV.pdf"><img src="https://img.shields.io/badge/CV-1F3A5F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Curriculum Vitae" /></a>
  <a href="https://www.linkedin.com/in/anirudh-n-bharadwaj-288116214/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:anirudhbharadwaj13@gmail.com"><img src="https://img.shields.io/badge/Email-C14438?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/M.S.%20Computer%20Vision-UCF%2C%20December%202026-FFC904?style=flat-square&logoColor=black" alt="M.S. Computer Vision, UCF, December 2026" />
  <img src="https://img.shields.io/badge/Open%20to-PhD%20positions%20and%20research%20roles%2C%202027-0369A1?style=flat-square" alt="Open to PhD positions and research roles in 2027" />
</p>

I build deep learning methods for 3D medical imaging, and the experiments that show why they work. I
completed my **M.S. in Computer Vision at the University of Central Florida** on December 11, 2026
(GPA 3.875 / 4.00), and I am the first author of a registration study under review at **IPMI 2027**.
Before that I spent two years delivering **ISO 13485** computer vision software for medical devices.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-dark.svg">
    <img src="assets/metrics-light.svg" width="100%" alt="105 of 115 brain MRI cases won against the strongest retrained baseline. 5.5M parameters in INR-Flow, 12% of the strongest baseline. 1.45 times faster DINOv3 segmentation with BALM at equal validation Dice. 188 of 197 zero-shot OASIS pairs ahead of the matched U-Net.">
  </picture>
</p>

**Right now**

- Taking **INR-Flow** through review at IPMI 2027
- Taking **certified MRI enhancement** to real paired low-field scans, after a flow matching study on two scanner vendors
- Open to **PhD positions and research roles** in medical imaging and computer vision in 2027

## Featured

### [BALM: boundary-aware token merging for a frozen DINOv3](https://github.com/anirudhnbharadwaj/BALM)

<table>
<tr>
<td width="48%" valign="top">
  <a href="https://github.com/anirudhnbharadwaj/BALM"><img src="assets/balm-report-latency.png" alt="Macro Dice against measured latency: BALM leads lower input resolution at every matched latency from 24 ms" /></a>
</td>
<td valign="top">

A frozen **DINOv3 ViT-B/16** segments brain tumors with **100 of its 225 tokens** at the full model's
validation accuracy. A **769-parameter** probe reads the first block, finds the tumor, and tells the
model where to spend its compute.

- **0.8347 vs 0.8346** macro Dice, **1.45× faster**
- **+0.075 to +0.13 Dice** over lower resolution at matched latency
- Boundary-token error stays at the full model's **10.8%**
- Four minutes of decoder fine-tuning lifts it to **0.8448**

I designed and built the method, its ablations and the 3D evaluation pipeline, in a team of four.

[Code](https://github.com/anirudhnbharadwaj/BALM) · [Report](https://github.com/anirudhnbharadwaj/BALM/blob/main/report.pdf) · [Project page](https://anirudhnbharadwaj.vercel.app/projects/balm)

</td>
</tr>
</table>

### [INR-Flow: what drives accuracy in learned registration](https://github.com/anirudhnbharadwaj/INR-Flow-Registration)

<table>
<tr>
<td width="48%" valign="top">
  <a href="https://github.com/anirudhnbharadwaj/INR-Flow-Registration"><img src="assets/inr-flow-registration.png" alt="INR-Flow: one brain registered to an atlas, with deformation grids and Jacobian maps" /></a>
</td>
<td valign="top">

*Disentangling the Drivers of Learned Deformable Medical Image Registration.* **First author, under
review at IPMI 2027.**

- Wins **105 of 115** IXI cases against the strongest of eight retrained baselines, with **12%** of its parameters
- Five backbones from 0.27M to 47M parameters under one setup, 28 ablations
- Zero-shot on OASIS, leads the matched U-Net on **188 of 197** pairs
- An exact decomposition of what a network contributes and what refinement recovers

[Overview](https://github.com/anirudhnbharadwaj/INR-Flow-Registration) · [Project page](https://anirudhnbharadwaj.vercel.app/work#inr-flow) · [Summary](https://anirudhnbharadwaj.vercel.app/notes/what-drives-registration)

</td>
</tr>
</table>

### [Measured, or imagined? Certifying enhanced MRI](https://anirudhnbharadwaj.vercel.app/projects/identity-certified-mri)

<table>
<tr>
<td width="48%" valign="top">
  <a href="https://anirudhnbharadwaj.vercel.app/projects/identity-certified-mri"><img src="assets/certified-brain.png" alt="Enhanced brain MRI from several methods, with identity and detail measured by spatial scale" /></a>
</td>
<td valign="top">

A calibrated certificate for the finest detail in a generated scan that belongs to the patient,
with a set limit on the error rate. It builds on the comparison of [Khole et al. (2026)](https://arxiv.org/abs/2609.36837).

- Certified **3.1 mm** against a designed limit of 3.2 mm on **209 brains**
- Certified rendering raises a generative sampler from **22.19 to 24.01 dB**
- Flow matching certified to **2.2 mm** on Philips and **2.6 mm** on an unseen GE scanner
- Demonstrated on real paired **64 mT and 3 T** scans and on **150 cardiac studies**

[Project page](https://anirudhnbharadwaj.vercel.app/projects/identity-certified-mri) · [Notes](https://anirudhnbharadwaj.vercel.app/notes)

</td>
</tr>
</table>

## Publications

| | Venue | Role |
|---|---|---|
| **Disentangling the Drivers of Learned Deformable Medical Image Registration** | IPMI 2027, under review | First author |
| **[VISTA: A Benchmark for Spatio-Temporal Interaction Understanding in Videos](https://openaccess.thecvf.com/content/CVPR2026W/PVUW/html/Aparcedo_VISTA_A_Benchmark_for_Spatio-Temporal_Interaction_Understanding_in_Videos_CVPRW_2026_paper.html)**, [arXiv](https://arxiv.org/abs/2605.01391), [code](https://github.com/aaparcedo/VISTA) | CVPR 2026 Workshop (PVUW) | Co-author |

## More medical imaging

| Repository | What it does | Result |
|---|---|---|
| **[SAM + LoRA](https://github.com/anirudhnbharadwaj/Efficient-Fine-Tuning-of-SAM-with-LoRA)** | Adapts a 643.7M-parameter foundation model to nuclei segmentation on NuInsSeg by training **1.04%** of its weights | Dice 0.823, AJI 0.625, PQ 0.572 |
| **[From Nuclei to Tissue](https://github.com/anirudhnbharadwaj/From-Nuclei-to-Tissue-A-Panoptic-Approach-in-Melanoma-Histopathology)** | Two specialist models for tumor-infiltrating lymphocytes in melanoma | AJI 0.62, PQ 0.54, macro F1 0.65 |
| **[BraTS 2021](https://github.com/anirudhnbharadwaj/BraTS-2021)** | Attention U-Net against a standard U-Net with everything else fixed | HD95 12 to **10 mm** at equal Dice (0.88) |
| **[3D U-Net](https://github.com/anirudhnbharadwaj/3D-U-Net-for-Brain-Tumor-Segmentation)** | Five-fold volumetric tumor segmentation in MONAI, reported per case | Whole tumor Dice 0.618 |
| **[Pneumonia, ResNet-34](https://github.com/anirudhnbharadwaj/Pneumonia-Classification-using-ResNet-34)** | Transfer learning on chest radiographs with per-class analysis | 82% accuracy, 0.99 pneumonia recall |

## Signals and classical vision, written from scratch in MATLAB

| Repository | What it shows |
|---|---|
| **[Wiener Filter](https://github.com/anirudhnbharadwaj/Wiener-Filter)** | Deconvolution under average, Gaussian and motion blur, with controlled changes to the assumed noise and angle |
| **[Median Filter](https://github.com/anirudhnbharadwaj/Median-Filter)** | A switching filter that detects impulses first, so clean pixels survive |
| **[Fourier vs Haar](https://github.com/anirudhnbharadwaj/Image-Compression_Fourier-vs-Haar-Wavelets)** | Two bases at ratios from 2 to 50, with Haar ahead by **6 to 14 dB** SNR at 2 to 1 |
| **[Color Transformations](https://github.com/anirudhnbharadwaj/Color-Transformations)** | Palette transfer by matching mean and covariance through the SVD |

## Toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,matlab,cpp,ts,react,nextjs,docker,linux,git,latex&theme=dark" alt="Python, PyTorch, MATLAB, C++, TypeScript, React, Next.js, Docker, Linux, Git, LaTeX" />
</p>

**Medical imaging.** 3D MRI and CT, diffeomorphic registration, super-resolution, segmentation, k-space
and low-field degradation models, MONAI, ANTs, NiftyReg, FreeSurfer, SimpleITK.

**Deep learning.** Flow matching, implicit neural representations, U-Nets and vision transformers,
DINOv3, SAM, LoRA, token merging, Hugging Face, Optuna, Weights and Biases, multi-GPU training on H100
and A100 with SLURM.

**Evaluation.** Matched-control ablations, exact paired tests with Holm correction, subject-level
bootstrap, zero-shot tests on unseen cohorts, latency benchmarking.

<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app"><b>anirudhnbharadwaj.vercel.app</b></a>
  &nbsp;&bull;&nbsp;
  <a href="mailto:anirudhbharadwaj13@gmail.com">anirudhbharadwaj13@gmail.com</a>
</p>

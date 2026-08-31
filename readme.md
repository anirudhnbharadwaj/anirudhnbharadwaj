<h1 align="center">Anirudh Narasimha Bharadwaj</h1>

<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&pause=1200&color=38BDF8&center=true&vCenter=true&width=760&lines=Anatomy+as+a+continuous+function%2C+not+a+grid+of+numbers.;Medical+image+analysis+%C2%B7+implicit+neural+representations;Deformable+registration+%C2%B7+uncertainty+%C2%B7+honest+validation" alt="Anatomy as a continuous function, not a grid of numbers" />
  </a>
</p>

<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0B1220?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://arxiv.org/abs/2605.01391"><img src="https://img.shields.io/badge/arXiv-2605.01391-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white" alt="arXiv 2605.01391" /></a>
  <a href="https://www.linkedin.com/in/anirudhnbharadwaj-288116214/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:anirudhbharadwaj13@gmail.com"><img src="https://img.shields.io/badge/Email-C14438?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/M.S.%20Computer%20Vision-UCF-FFC904?style=flat-square&logo=googlescholar&logoColor=black" alt="M.S. Computer Vision, UCF" />
  <img src="https://img.shields.io/badge/Graduating-December%202026-334155?style=flat-square" alt="Graduating December 2026" />
  <img src="https://img.shields.io/badge/Open%20to-PhD%20positions%20from%20Jan%202027-0369A1?style=flat-square" alt="Open to PhD positions from January 2027" />
</p>

---

I am finishing an **M.S. in Computer Vision at the University of Central Florida**, where I work on how
to represent the deformation between two human bodies.

Almost every deep learning method for registration predicts a displacement vector at every voxel of a
fixed lattice. That choice is so standard it is rarely defended, and it costs three things quietly: the
field only exists where the grid has nodes, its derivatives are piecewise constant, and the
discretisation itself can produce warps that fold. My first-author paper replaces the lattice with a
field you can evaluate at any coordinate, and then spends most of its length testing whether that
actually mattered.

Before graduate school I spent two years building **regulated medical device software** under ISO 13485,
which is where I learned how far a method has to travel before anyone can use it on a patient.

> The result I am most willing to be judged on is one that went against me. To separate the
> representation from the training objective, I built a matched lattice control sharing the loss, the
> integrator, the data, the schedule and an equal tuning budget. **It beat my model on 6 of 9 metrics**
> on isotropic data. I reported it, traced the mechanism, cut eight of my own components that improved
> results on removal, and narrowed the claim to what the evidence supports.

---

## Papers

| | Venue | Role |
|---|---|---|
| **QueryPhi**: Continuous Diffeomorphic 3D Registration with Implicit Neural Velocity Fields | NeurIPS 2026 · under review | First author |
| **[VISTA](https://arxiv.org/abs/2605.01391)**: Video Interaction Spatio-Temporal Analysis Benchmark · [project page](https://aaparcedo.github.io/VISTA/) | CVPR 2026 · PVUW Workshop | Co-author |

<sub>The QueryPhi preprint is submitted to arXiv and still processing, so there is no public identifier yet. The anisotropy and topology analysis is part of that same paper, not a separate one. Full manuscript available on request.</sub>

### QueryPhi at a glance

<table>
<tr>
  <td align="center"><b>0.7726</b><br><sub>IXI atlas Dice<br>first of ten methods</sub></td>
  <td align="center"><b>5.51M</b><br><sub>parameters<br>8.5× smaller than transformers</sub></td>
  <td align="center"><b>0.0001%</b><br><sub>folded voxels<br>near fold free, empirical</sub></td>
  <td align="center"><b>1.502 mm</b><br><sub>OASIS zero shot HD95<br>best of nine methods</sub></td>
</tr>
</table>

A modulated SIREN decodes a stationary velocity field over a PWC/RAFT-style correlation pyramid, integrated
by scaling and squaring so the Jacobian is available analytically at any continuous coordinate. Training is
fully unsupervised; the Dice weight is exactly zero and labels only score the result.

**Where it is not first, stated plainly.** On subject-to-subject pairwise registration it comes *second* at
0.7750, behind TransMorph-bspl at 0.7847. On the OASIS transfer, TransMorph scores 0.008 higher on raw Dice,
though it folds 0.86% of voxels against 0.0003%. The claim that survived the control is about topology under
anisotropic sampling: fold-free in **88% (38/43)** of tuned configurations against **9% (3/34)** for the
lattice, with no difference at all on near-isotropic CT.

---

## Selected work here

### Medical imaging

| Repository | What it is | Result |
|---|---|---|
| **[SAM + LoRA](https://github.com/anirudhnbharadwaj/Efficient-Fine-Tuning-of-SAM-with-LoRA)** | Adapting a 643.7M parameter foundation model to nuclei segmentation by training **1.04%** of its weights | Dice 0.8233 · AJI 0.6197 · PQ 0.5724 |
| **[BraTS-2021](https://github.com/anirudhnbharadwaj/BraTS-2021)** | Standard against attention-gated U-Net, one config file so architecture is the only difference | Dice **identical** (0.88 WT) · HD95 12 → **10 mm** |
| **[3D U-Net](https://github.com/anirudhnbharadwaj/3D-U-Net-for-Brain-Tumor-Segmentation)** | Five-fold cross validation on volumetric tumor MRI, reported as distributions not means | WT Dice 0.6181 · per-case ET bimodal 0.08–0.84 |
| **[From Nuclei to Tissue](https://github.com/anirudhnbharadwaj/From-Nuclei-to-Tissue-A-Panoptic-Approach-in-Melanoma-Histopathology)** | Two specialists rather than one shared backbone, for TIL assessment in melanoma | AJI 0.62 · PQ 0.54 · macro F1 0.65 |
| **[Pneumonia / ResNet-34](https://github.com/anirudhnbharadwaj/Pneumonia-Classification-using-ResNet-34)** | Transfer learning against training from scratch on chest radiographs | 82% vs 70% · recall split 0.55 / 0.99 |

<sub>Attention gates buy boundary accuracy, not overlap. Reported on Dice alone the honest conclusion would have been that they do nothing, and that conclusion would have been wrong.</sub>

### Signals and classical vision, from scratch in MATLAB

| Repository | The question |
|---|---|
| **[Wiener Filter](https://github.com/anirudhnbharadwaj/Wiener-Filter)** | How much does restoration depend on an assumption you cannot measure? A deliberate two-degree error in the motion angle answers it. |
| **[Median Filter](https://github.com/anirudhnbharadwaj/Median-Filter)** | A switching filter that detects impulses before replacing them, so clean pixels survive. Recursive gain saturates after 4 to 5 passes. |
| **[Fourier vs Haar](https://github.com/anirudhnbharadwaj/Image-Compression_Fourier-vs-Haar-Wavelets)** | Same images, two bases. Haar holds a **5 to 15 dB** SNR advantage at every ratio from 2 to 50. |
| **[Color Transformations](https://github.com/anirudhnbharadwaj/Color-Transformations)** | Palette transfer by distribution matching in a decorrelated colour space. |

---

## What I work with

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,matlab,cpp,ts,react,nextjs,tailwind,docker,linux,git,latex&theme=dark" alt="Python, PyTorch, MATLAB, C++, TypeScript, React, Next.js, Tailwind, Docker, Linux, Git, LaTeX" />
</p>

**Imaging** · Diffeomorphic registration · stationary velocity fields · scaling and squaring · LDDMM · B-splines · SIREN and FiLM-modulated implicit fields · U-Net, SwinUNETR, DynUNet, Mask R-CNN · SAM and LoRA · LNCC, MIND-SSC, NGF, mutual information · FreeSurfer, ANTs, NiftyReg, SimpleITK, nibabel · NIfTI and DICOM

**Modelling** · Jacobian determinants and log-Jacobian dispersion · variational regularisation with diffusion, bending, kinetic energy and log-barrier terms · cost volume and optical flow · Fourier, wavelets and sampling theory · Hessian spectrum and loss landscape analysis · heteroscedastic uncertainty

**Validation** · Subject-level rather than pair-level bootstrap · paired Wilcoxon with Holm correction · Friedman with Nemenyi critical-difference diagrams · Wilson intervals · trend and interaction tests · ablation and attribution design

**Infrastructure** · PyTorch · MONAI · Optuna · Weights and Biases · SLURM job arrays and GPU accounting · H100 and A100 · multi-GPU and mixed precision

---

## Currently

- Teaching assistant for **CAP 4453 Robot Vision** at UCF
- Finishing the **anisotropy and topology** study on abdominal MR and CT
- **Applying for PhD positions starting 2027**

<p align="center">
  <a href="https://anirudhnbharadwaj.vercel.app"><b>anirudhnbharadwaj.vercel.app</b></a>
  &nbsp;·&nbsp;
  <a href="mailto:anirudhbharadwaj13@gmail.com">anirudhbharadwaj13@gmail.com</a>
  &nbsp;·&nbsp;
  <a href="mailto:an517162@ucf.edu">an517162@ucf.edu</a>
</p>

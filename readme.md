<h1 align="center">Anirudh N Bharadwaj</h1>

<p align="center">
  <em>Anatomy as a continuous function, not a grid of numbers.</em>
</p>

<p align="center">
  <a href="https://anirudh-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-1A3C5E?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/anirudhnbharadwaj-288116214/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:anirudhbharadwaj13@gmail.com"><img src="https://img.shields.io/badge/Email-C14438?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://arxiv.org/abs/2605.01391"><img src="https://img.shields.io/badge/arXiv-2605.01391-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv" /></a>
</p>

---

I am finishing an M.S. in Computer Vision at the University of Central Florida, where I work on how
to represent the deformation between two human bodies.

Almost every deep learning method for image registration predicts a displacement vector at every
voxel of a fixed grid. My first author paper replaces that lattice with a field you can evaluate at
any coordinate. It places **first of nine methods** on the IXI brain benchmark at **8.5 times fewer
parameters** than the transformer baselines, keeps the deformation invertible, and transfers to a
cohort it never trained on with the best surface distance error in the comparison.

Before graduate school I spent two years building regulated medical device software, which is where
I learned how far a method has to travel before anyone can use it on a patient.

**Currently:** teaching assistant for CAP 4453 Robot Vision · finishing an anisotropy study on
abdominal MR and CT · applying for PhD positions starting 2027.

---

### Papers

| | Venue | Role |
|---|---|---|
| **QueryPhi**: Continuous Diffeomorphic 3D Registration with Implicit Neural Velocity Fields | NeurIPS 2026, under review | First author |
| **[VISTA](https://arxiv.org/abs/2605.01391)**: Video Interaction Spatio-Temporal Analysis Benchmark &nbsp;·&nbsp; [project page](https://aaparcedo.github.io/VISTA/) | CVPR 2026, PVUW Workshop | Co-author |
| Anisotropy and topology preservation in continuous versus lattice deformation models | In preparation | First author |

---

### Selected work here

**Medical imaging**

- **[Efficient Fine-Tuning of SAM with LoRA](https://github.com/anirudhnbharadwaj/Efficient-Fine-Tuning-of-SAM-with-LoRA)** — adapting a 643M parameter foundation model to nuclei segmentation by training 1.04 percent of its weights. Dice 0.8233, AJI 0.6197, PQ 0.5724.
- **[3D U-Net for Brain Tumor Segmentation](https://github.com/anirudhnbharadwaj/3D-U-Net-for-Brain-Tumor-Segmentation)** — five fold cross validation on volumetric tumour MRI, 0.6181 whole tumour Dice, with per case distributions rather than a single mean.
- **[BraTS-2021](https://github.com/anirudhnbharadwaj/BraTS-2021)** — a controlled comparison of standard against attention gated U-Net, built as one configurable pipeline so the architecture is the only thing that differs.
- **[From Nuclei to Tissue](https://github.com/anirudhnbharadwaj/From-Nuclei-to-Tissue-A-Panoptic-Approach-in-Melanoma-Histopathology)** — panoptic melanoma histopathology, coupling instance level nuclei with semantic tissue maps.
- **[Pneumonia Classification](https://github.com/anirudhnbharadwaj/Pneumonia-Classification-using-ResNet-34)** — transfer learning against training from scratch on chest radiographs, and what the headline accuracy hides about recall.

**Signals and classical vision, written from scratch in MATLAB**

- **[Wiener Filter](https://github.com/anirudhnbharadwaj/Wiener-Filter)** — deconvolution across blur types and assumed noise levels, including a deliberate two degree mismatch in the blur angle to see how it fails.
- **[Median Filter](https://github.com/anirudhnbharadwaj/Median-Filter)** — a switching median filter that detects impulses before replacing them, so clean pixels survive.
- **[Fourier vs Haar Compression](https://github.com/anirudhnbharadwaj/Image-Compression_Fourier-vs-Haar-Wavelets)** — the same images through two bases, and a direct look at where each one puts its error.
- **[Color Transformations](https://github.com/anirudhnbharadwaj/Color-Transformations)** — palette transfer by distribution matching in a decorrelated colour space.

---

### What I work with

**Imaging** &nbsp;
Diffeomorphic registration · stationary velocity fields · scaling and squaring · LDDMM · B-splines ·
SIREN and FiLM modulated implicit fields · U-Net, SwinUNETR, DynUNet · SAM and LoRA ·
LNCC, MIND-SSC, NGF, mutual information · FreeSurfer, ANTs, NiftyReg, SimpleITK, nibabel · NIfTI and DICOM

**Modelling** &nbsp;
Jacobian determinants and log Jacobian dispersion · variational regularisation with diffusion,
bending, kinetic energy and log barrier terms · cost volume and optical flow methods ·
Fourier, wavelets and sampling theory · Hessian spectrum and loss landscape analysis ·
heteroscedastic uncertainty

**Stack** &nbsp;
Python · PyTorch · MONAI · Optuna · Weights and Biases · NumPy, SciPy, Pandas · OpenCV ·
MATLAB · C and C++ · TypeScript · Bash · LaTeX · Docker · Linux · SLURM job arrays · H100 and A100

**Statistics** &nbsp;
Subject level bootstrap · paired Wilcoxon with Holm correction · Friedman and Nemenyi ·
Wilson intervals · trend and interaction tests · ablation and attribution design

---

<p align="center">
  <a href="https://anirudh-portfolio.vercel.app/">anirudh-portfolio.vercel.app</a>
  &nbsp;·&nbsp;
  <a href="mailto:anirudhbharadwaj13@gmail.com">anirudhbharadwaj13@gmail.com</a>
</p>

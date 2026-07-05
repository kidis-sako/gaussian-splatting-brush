# 3D Gaussian Splatting Reconstruction with Brush

Reconstruction of a real scene as a 3D Gaussian Splatting (3DGS) radiance field, trained
locally on a laptop GPU (NVIDIA RTX 3500 Ada, 12 GB VRAM). The project uses
[Brush](https://github.com/ArthurBrussee/brush), a WebGPU-based 3DGS engine, which removes
the usual toolchain requirements: no CUDA toolkit, no Python, and no compilation.

## Overview

- Runs the full modern radiance-field pipeline end to end: posed images (COLMAP
structure-from-motion) to Gaussian training to an exported `.ply` model to real-time viewing.
- Applies current "fast 3DGS" techniques. Brush v0.3 uses MCMC-style densification with a hard
cap on the number of splats, the same quality-versus-VRAM lever adopted by recent work
(3DGS-MCMC, Speedy-Splat, Faster-GS).
- Targets constrained, vendor-neutral hardware (a laptop GPU using roughly 4 GB of VRAM),
which makes the speed/quality/memory trade-off explicit and reproducible.



## Method

1. Use the prebuilt Brush binary `brush_app.exe` (no installation required).
2. Use a standard benchmark: the Tanks & Temples "truck" scene (251 posed images, COLMAP
  format) placed in `data/tandt/truck/` (`images/` and `sparse/0/`).
3. Train for 30,000 steps with a 3M-splat cap and a held-out evaluation split:

```powershell
.\brush_app.exe "data\tandt\truck" `
  --total-steps 30000 --max-splats 3000000 --max-resolution 1600 `
  --eval-split-every 8 --eval-every 5000 --eval-save-to-disk `
  --export-path "output\truck" --export-name "truck_{iter}.ply" --export-every 10000
```

1. Export the trained model to `.ply` and save evaluation renders at each checkpoint.
2. View the result interactively (see [Usage](#usage)).



## Results


| Item            | Value                                        |
| --------------- | -------------------------------------------- |
| Scene           | Tanks & Temples "truck" (COLMAP, 251 images) |
| Steps           | 30,000                                       |
| Training time   | ~21 min on RTX 3500 Ada Laptop               |
| Final Gaussians | 1,628,318 (cap 3,000,000)                    |
| Peak VRAM       | ~3.6 GB / 12 GB                              |
| SH degree       | 3                                            |
| Final model     | `output/truck/truck_30000.ply` (366 MB)      |


Held-out evaluation view at step 30,000:

![Truck evaluation render, step 30,000](docs/renders/truck_step30000_view1.png)

A second held-out view at step 30,000:

![Truck evaluation render, second view, step 30,000](docs/renders/truck_step30000_view2.png)

### Additional viewpoints (step 30,000)

| Front | Rear |
| --- | --- |
| ![Truck evaluation render, front, step 30,000](docs/renders/truck_step30000_front.png) | ![Truck evaluation render, rear, step 30,000](docs/renders/truck_step30000_rear.png) |

### Training progression (same held-out view)

| Step 5,000 | Step 30,000 |
| --- | --- |
| ![Truck evaluation render, step 5,000](docs/renders/truck_step05000_view1.png) | ![Truck evaluation render, step 30,000](docs/renders/truck_step30000_view1.png) |




## Usage

View the trained splat interactively:

```powershell
.\brush_app.exe "output\truck\truck_30000.ply"
```

Alternatively, drag the `.ply` into the browser viewer at
[arthurbrussee.github.io/brush-demo](https://arthurbrussee.github.io/brush-demo)
(Chrome or Edge).

> `brush_app.exe`, the `data/` datasets, and the `.ply` models are not tracked in this
> repository. They are, respectively, a third-party binary, public benchmark data, and files
> that exceed GitHub's per-file size limit. Regenerate them with the training command above.



## Optimization notes

3DGS becomes faster primarily by using fewer, better-placed Gaussians and by eliminating
wasted work, rather than by micro-optimizing kernels. The following techniques transfer to any
3DGS stack (gsplat, Nerfstudio, `atlas-gsplat`):

- **Cap the number of Gaussians and place them with MCMC (the primary lever).** A hard splat
budget lets MCMC relocate "dead" splats to high-error regions instead of cloning
indefinitely. Brush reaches quality comparable to gsplat/inria with roughly half the splats,
reducing VRAM use and speeding up every stage. In gsplat this corresponds to `MCMCStrategy`
with `cap_max`.
- **Cull tighter and fuse the backward pass.** Fit splats to screen tiles exactly rather than
with a loose bounding box, and fuse gradient computation with the optimizer step to avoid
extra memory traffic (Speedy-Splat, Faster-GS).
- **Use inexpensive scheduling.** Grow spherical-harmonic detail gradually, use a lighter
SSIM, train at lower resolution with antialiasing (Mip-Splatting), and keep the GPU fed with
an asynchronous dataloader. Each reduces training time without changing final quality.

The single highest-impact idea is a fixed splat budget combined with MCMC: fewer primitives is
what makes training and rendering fast while preserving quality.

## Attribution

Brush is created by Arthur Brussee and is used here as the training and rendering engine. The contribution in this repository is the dataset setup, training run, evaluation, and analysis.
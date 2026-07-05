# 3D Gaussian Splatting - Reconstruction with Brush

A hands-on project that reconstructs a real scene as a 3D Gaussian Splatting (3DGS)
radiance field, trained locally on a laptop GPU (NVIDIA RTX 3500 Ada, 12 GB VRAM).
It uses [Brush](https://github.com/ArthurBrussee/brush), a WebGPU-based 3DGS engine, so
training needs no CUDA toolkit, no Python, and no compilation.

## Why this project is relevant

- 3DGS is the current state of the art for real-time, photorealistic radiance-field
reconstruction. This project runs the full modern pipeline end to end: posed images
(COLMAP structure-from-motion) -> Gaussian training -> exported `.ply` -> real-time viewing.
- It shows awareness of current "fast 3DGS" research. Brush v0.3 trains with an MCMC-style
densification and a hard cap on the number of splats, which is the same quality/VRAM lever
used by recent work (3DGS-MCMC, Speedy-Splat, Faster-GS).
- It runs on constrained hardware (a laptop GPU, ~4 GB VRAM used) with no GPU-vendor lock-in
  - the practical speed/quality/memory trade-off worth discussing.

## Steps (what I did)

1. Used the prebuilt Brush binary `brush_app.exe` (no install).
2. Got a standard benchmark: the Tanks&Temples "truck" scene (251 posed images, COLMAP
  format) in `data/tandt/truck/` (`images/` + `sparse/0/`).
3. Trained 30,000 steps with a 3M-splat cap and a held-out eval split:
  ```powershell
   .\brush_app.exe "data\tandt\truck" `
     --total-steps 30000 --max-splats 3000000 --max-resolution 1600 `
     --eval-split-every 8 --eval-every 5000 --eval-save-to-disk `
     --export-path "output\truck" --export-name "truck_{iter}.ply" --export-every 10000
  ```
4. Exported the trained model to `.ply` and saved eval renders at every stage.
5. Viewed the result (command below).

## Results (my run)


| Item            | Value                                      |
| --------------- | ------------------------------------------ |
| Scene           | Tanks&Temples "truck" (COLMAP, 251 images) |
| Steps           | 30,000                                     |
| Training time   | ~21 min on RTX 3500 Ada Laptop             |
| Final Gaussians | 1,628,318 (cap 3,000,000)                  |
| Peak VRAM       | ~3.6 GB / 12 GB                            |
| SH degree       | 3                                          |
| Final model     | `output/truck/truck_30000.ply` (366 MB)    |


Held-out eval view rendered at step 30,000:

![Truck eval render, step 30,000](docs/renders/truck_step30000_view1.png)

A second held-out view at step 30,000:

![Truck eval render, second view, step 30,000](docs/renders/truck_step30000_view2.png)

### Training progression (same held-out view)

| Step 5,000 | Step 30,000 |
| --- | --- |
| ![Truck eval render, step 5,000](docs/renders/truck_step05000_view1.png) | ![Truck eval render, step 30,000](docs/renders/truck_step30000_view1.png) |

## View / reproduce

View the trained splat interactively:

```powershell
.\brush_app.exe "output\truck\truck_30000.ply"
```

Or drag the `.ply` into the browser viewer at [https://arthurbrussee.github.io/brush-demo](https://arthurbrussee.github.io/brush-demo) (Chrome/Edge).

> Note: `brush_app.exe`, the `data/` datasets, and the `.ply` models are not tracked in this repo (third-party binary, public benchmark data, and files over GitHub's size limit). Reproduce them with the training command above.

## Reusable ideas for my own pipeline (speed at equal quality)

Big picture: 3DGS gets faster mainly by using **fewer, better-placed Gaussians** and cutting
wasted work - not by micro-optimizing kernels. These carry over to any 3DGS stack
(gsplat / Nerfstudio / `atlas-gsplat`).

- **Cap the number of Gaussians and place them with MCMC (the main lever).** Set a hard splat
  budget and let MCMC move "dead" splats to high-error areas instead of endlessly cloning.
  Brush reaches the same quality as gsplat/inria with about half the splats, which means less
  VRAM and faster everything. In gsplat this is `MCMCStrategy` with a `cap_max`.
- **Cull tighter and fuse the backward pass.** Fit splats to screen tiles exactly instead of
  with a loose box, and fuse the gradient computation with the optimizer step to avoid extra
  memory traffic. Same math, less work (Speedy-Splat, Faster-GS).
- **Cheap scheduling wins.** Grow spherical-harmonic detail gradually, use a lighter SSIM,
  train at lower resolution with antialiasing (Mip-Splatting), and keep the GPU fed with an
  async dataloader. Each shaves time without changing final quality.

Bottom line: the one idea worth taking is a **fixed splat budget + MCMC**. Fewer primitives is
what actually makes training and rendering fast while holding quality.

## Credit

Brush is created by Arthur Brussee. This project uses it as the training/rendering engine;  
my work is the dataset setup, training run, evaluation, and analysis. The engine's own  
documentation is preserved below.
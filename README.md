# PSAT (YH-TIP) — Yuhang Transmission Intelligence Platform

A Windows desktop platform for power-transmission-line inspection,
built with Python, Qt (MVVM) and CUDA/PyTorch, packaged with Nuitka
and shipped to real users (currently v0.9.0-beta.1).

## What it does
- 3D point-cloud digital assets of transmission towers and components
- Tower & component extraction from large point clouds
- Spatial mapping of grid equipment (GIS integration)
- Obstacle-avoiding drone inspection route planning
- Inspection-image defect detection and reporting

## How it's built
- MVVM architecture, strict module rules, unified point-cloud I/O layer
- GPU-accelerated processing (CUDA), long-task worker processes
- Daily development assisted by MiniMax Code as the main coding agent;
  in a head-to-head benchmark on the same real task it finished in
  4 minutes / 172k tokens vs 6 minutes / 672k tokens for the runner-up

## Screenshots

ScreenShot_2026-12-23_111537_834.png
ScreenShot_2026-12-23_111603_457.png

Note: PSAT is a commercial/industrial product, so the source code is
not public. This page is a project overview only.


![PSAT UI 1](ScreenShot_2026-12-23_111537_834.png)

![PSAT UI 2](ScreenShot_2026-12-23_111603_457.png)

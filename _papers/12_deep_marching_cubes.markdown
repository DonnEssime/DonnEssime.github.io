---
title:  "Deep Marching Cubes: Learning Explicit Surface Representations (2018)"
teaser: "/img/teaser/deep_marching_cubes.png"
authors: "Yiyi Liao, Simon Donne, Andreas Geiger"
comments: false
---

Most learned 3D reconstruction methods predict an intermediate volume (e.g. occupancy or a signed distance field) and extract the surface afterwards with marching cubes, so they cannot be trained end-to-end on the surface itself. We show that marching cubes is not differentiable with respect to topology changes, and propose a modified, differentiable representation that lets a network predict explicit surfaces of arbitrary topology directly, even when supervised only with sparse point clouds.

[Paper](https://www.cvlibs.net/publications/Liao2018CVPR.pdf)

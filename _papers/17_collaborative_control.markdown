---
title:  "Collaborative Control for Geometry-Conditioned PBR Image Generation (2024, ongoing research)"
teaser: "/img/teaser/collaborative_control.png"
authors: "Shimon Vainer, Mark Boss, Mathias Parger, Konstantin Kutsy, Dante De Nigris, Ciara Rowles, Nicolas Perony, Simon Donne"
comments: false
---

We model PBR material images (albedo, roughness, metallic, bump) directly, instead of extracting them from generated RGB images. A new PBR model is tightly linked to a frozen RGB diffusion model, so it keeps the RGB model's generalisation despite the small PBR datasets, and stays compatible with e.g. IPAdapters. This is ongoing research.

[Paper](https://arxiv.org/abs/2402.05919)

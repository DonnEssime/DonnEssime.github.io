---
title:  "Collaborative Control for Geometry-Conditioned PBR Image Generation (2024, ongoing research)"
teaser: "/img/teaser/collaborative_control.png"
authors: "Shimon Vainer, Mark Boss, Mathias Parger, Konstantin Kutsy, Dante De Nigris, Ciara Rowles, Nicolas Perony, Simon Donne"
comments: false
---

We generate PBR channel images (albedo, roughness, metallic, bump maps and others) directly, by tightly linking their generational model with a frozen RGB model that is outputting lit appearance.
This has, in several instances, shown significant performance in extreme data scarcity: the joint dynamics of controlling the RGB through the PBR tower while extracting the RGB prior for the PBR outputs is both flexible and powerful.
This technique has held up over all generational model families we have tried, and thanks to the frozen RGB model remains compatible out of the box with pre-trained adapters like IP-Adapters, LoRAs, or others.

[Paper](https://arxiv.org/abs/2402.05919)

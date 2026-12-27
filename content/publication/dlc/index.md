---
title: "Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models"
authors:
- "Jiahe Chen"
- admin
- Qiyuan Chen
- Qian Shao
- Jiahe Ying
- Hongxia Xu
- Jintai Chen
- Jianwei Zheng
- Jian Wu
author_notes:
- "(https://jiahechen2002.github.io/)"
- ""
- ""
- ""
- ""
- ""
- ""
- "Corresponding author"
- "Corresponding author"
date: "2025-06-26"

# Schedule page publish date (NOT publication's date).
publishDate: "2025-06-26"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["article"]

# Publication name and optional abbreviated publication name.
publication: "*arXiv preprint*"
publication_short: "*arXiv*"

abstract: "Dynamic Logits Calibration (DLC) reduces hallucinations by checking how well candidate tokens match the image and the preceding text. It compares these scores with a running baseline and adjusts the model’s predictions during decoding without additional training."

# Summary. An optional shortened abstract.
summary: A training-free framework for reducing hallucination in vision-language models through dynamic logits calibration.

tags:
- Vision-Language Models
- Hallucination Mitigation
- Large Language Models
- Computer Vision

featured: true

hugoblox:
  ids:
    arxiv: 2506.21509

links:
- name: "arXiv"
  url: "https://arxiv.org/abs/2506.21509"
- name: "Code"
  url: "https://github.com/JiaheChen2002/DLC"

# Featured image
image:
  caption: 'Dynamic Logits Calibration Framework'
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
projects: []

# Slides (optional).
slides: ""
---

**Note**: This collaborative work was completed during my undergraduate studies at ZJUT, focusing on addressing hallucination issues in vision-language models.

## Overview

A vision-language model can drift away from the image even when a visually accurate token is among its top candidates. Dynamic Logits Calibration (DLC) addresses this problem during decoding without additional training.

At each step, DLC evaluates how well each candidate matches the image and fits the preceding text. It compares these scores with a running baseline to adjust the ranking of candidate tokens. Experiments across multiple vision-language models show fewer hallucinations while preserving response quality.

[arXiv v4, revised March 16, 2026](https://arxiv.org/abs/2506.21509v4)

## Citation

```bibtex
@article{chen2025curing,
  title={Curing Semantic Drift: A Dynamic Approach to Grounding Generation in Large Vision-Language Models},
  author={Chen, Jiahe and He, Jiaying and Chen, Qiyuan and Shao, Qian and Ying, Jiahe and Xu, Hongxia and Chen, Jintai and Zheng, Jianwei and Wu, Jian},
  journal={arXiv preprint arXiv:2506.21509},
  year={2025}
}
```

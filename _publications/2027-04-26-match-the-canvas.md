---
title: "Match the Canvas, Not Just the Answer: Predictability-Aware SFT for Diffusion Language Models"
collection: publications
category: conferences
area: sequence
permalink: /publication/2027-match-the-canvas
date: 2027-04-26
venue: "ICLR 2027"
authors: "Miao Li, Hanyang Jiang, Hengyu Fu, Baihe Huang, Yating Liu, Yuhang Cai, Changkun Guan, Zhongzhu Chen, Jiecheng Lu, Michael A. Boateng, Pascal Van Hentenryck"
paperurl: "https://openreview.net/forum?id=ukqlWeHmSb"
paperpdf: "https://arxiv.org/pdf/2610.18001"
arxiv: "https://arxiv.org/abs/2610.18001"
selected: true
excerpt: "When a diffusion language model learns to predict a token, which other tokens should it see? We use the model’s own decoding order to choose what to reveal during fine-tuning."
tags: [Diffusion Language Models, Supervised Fine-Tuning]
---

A diffusion language model can fill in the tokens of an answer in many orders. Randomly masking tokens during training can give the model clues it would lack at generation time, or hide clues it would already have.

We introduce Predictability-Aware Canvas Selection and Supervision (PACS). For each example, PACS chooses how much space to give the answer and trains the model to predict each token just before it would reveal that token during decoding. This improves accuracy on reasoning and code generation tasks.

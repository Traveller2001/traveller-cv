---
title: ShortX
summary: 'A unified pruning toolkit for AI models. Currently includes ShortGPT and ShortV for efficient layer pruning.'
tags:
- LLM/VLM
- Model Pruning
date: "2025-11-01"

# Optional external URL for project (e.g. website, source code, or demo)
external_link: ''

links:
  - icon: file-pdf
    icon_pack: fas
    name: ShortGPT-Paper
    url: 'https://aclanthology.org/2025.findings-acl.1035.pdf'
  - icon: file-pdf
    icon_pack: fas
    name: ShortV-Paper
    url: 'https://arxiv.org/pdf/2504.00502'
  - icon: github
    icon_pack: fab
    name: Code
    url: 'https://github.com/icip-cas/ShortX'

image:
  caption: ''
  focal_point: Smart
---

## Project Overview
**ShortX** is a unified, modular pruning toolkit designed for efficient compression of Large Language Models (LLMs) and Multimodal Large Language Models (MLLMs).

## Included Methods
- **ShortGPT (*ACL Findings 2025*)**: Quantifies layer redundancy in Transformers via Block Influence (BI) and prunes ineffective layers with minimal accuracy loss.
- **ShortV (*ICCV 2025*)**: Training-free visual token freezing across ineffective MLLM layers via Layer Contribution (LC), cutting visual FLOPs by up to 50%.

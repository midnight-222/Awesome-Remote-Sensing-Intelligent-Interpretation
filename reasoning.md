# Remote Sensing Reasoning Models

[Overview](./README.md) · [Supervised fine-tuning](#supervised-fine-tuning) · [SFT and reinforcement learning](#sft-and-reinforcement-learning) · [Pure reinforcement learning](#pure-reinforcement-learning) · [Additional evaluation models](#additional-evaluation-models)

Section 3.2 distinguishes models by how they learn to reason. Supervised fine-tuning (SFT) uses annotated examples. The combined approach adds reinforcement learning (RL) after SFT. Pure RL methods learn from rewards without an initial supervised reasoning stage.

The first three groups follow Figure 3. The final group lists two segmentation and change detection methods from Tables 17 and 19.

## Supervised fine-tuning

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| TerraScope | TerraScope: Pixel-Grounded Visual Reasoning for Earth Observation | 2026 | CVPR 2026 | [Paper](https://arxiv.org/abs/2603.19039) |
| SegEarth-R1 | SegEarth-R1: Geospatial Pixel Reasoning via Large Language Model | 2025 | arXiv | [Paper](https://arxiv.org/abs/2504.09644) |
| SAMChat-Distill | Samchat: Introducing chain-of-thought reasoning and grpo to a multimodal small language model for small-scale remote sensing | 2025 | JSTARS 2025 | [Paper](http://dx.doi.org/10.1109/JSTARS.2025.3637115) |

## SFT and reinforcement learning

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| GeoSolver | Geosolver: Scaling test-time reasoning in remote sensing with fine-grained process supervision | 2026 | ECCV 2026 | [Paper](http://dx.doi.org/10.1007/978-3-032-37035-8_4) |
| GeoReason | GeoReason: Aligning Thinking And Answering In Remote Sensing Vision-Language Models Via Logical Consistency Reinforcement Learnin | 2026 | arXiv | [Paper](https://arxiv.org/abs/2601.04118) |
| GeoEyes | Geoeyes: On-demand visual focusing for evidence-grounded understanding of ultra-high-resolution remote sensing imagery | 2026 | arXiv | [Paper](http://arxiv.org/abs/2602.14201) |
| Geo-R | Vision-language reasoning for geolocalization: A reinforcement learning approach | 2026 | AAAI 2026 | [Paper](http://dx.doi.org/10.1609/aaai.v40i40.40681) |
| GeoVLM-R1 | GeoVLM-R1: Reinforcement Fine-Tuning for Improved Remote Sensing Reasoning | 2025 | arXiv | [Paper](https://arxiv.org/abs/2509.25026) |
| RS-EoT | Asking like Socrates: Socrates helps VLMs understand remote sensing images | 2025 | CVPR 2026 | [Paper](https://www.arxiv.org/abs/2511.22396) |
| RSThinker | Towards Faithful Reasoning in Remote Sensing: A Perceptually-Grounded GeoSpatial Chain-of-Thought for Vision-Language Models | 2025 | ICLR 2026 | [Paper](https://arxiv.org/abs/2509.22221) |
| TinyRS-R1 | TinyRS-R1: Compact Multimodal Language Model for Remote Sensing | 2025 | GRSL 2025 | [Paper](https://arxiv.org/abs/2505.12099) |

## Pure reinforcement learning

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| RemoteZero | Remotezero: Geospatial reasoning with zero labels | 2026 | arXiv | [Paper](http://arxiv.org/abs/2605.04451) |
| MLRS | More with less: a large scale remote sensing vlm with a simple recipe | 2026 | arXiv | [Paper](http://arxiv.org/abs/2607.15942) |
| RemoteReasoner | RemoteReasoner: Towards Unifying Geospatial Reasoning Workflow | 2025 | AAAI 2026 | [Paper](https://arxiv.org/abs/2507.19280) |
| GeoZero | GeoZero: Incentivizing Reasoning from Scratch on Geospatial Scenes | 2025 | arXiv | [Paper](https://arxiv.org/abs/2511.22645) |
| FineRS | FineRS: Fine-grained Reasoning and Segmentation of Small Objects with Reinforcement Learning | 2025 | NeurIPS 2025 | [Paper](https://arxiv.org/abs/2510.21311) |
| Geo-R1 | Geo-R1: Improving Few-Shot Geospatial Referring Expression Understanding with Reinforcement Fine-Tuning | 2025 | ISPRS 2026 | [Paper](https://arxiv.org/abs/2509.21976) |

## Additional evaluation models

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| SegEarth-R2 | Segearth-r2: Towards comprehensive language-guided segmentation for remote sensing images | 2026 | CVPR 2026 | — |
| SegChange-R1 | Segchange-r1: Llm-augmented remote sensing change detection | 2025 | arXiv | [Paper](http://arxiv.org/abs/2506.17944) |

[Back to overview](./README.md)

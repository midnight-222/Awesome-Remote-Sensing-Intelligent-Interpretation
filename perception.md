# Remote Sensing Perception Foundation Models

[Overview](./README.md) · [Image-level](#image-level) · [Region-level](#region-level) · [Pixel-level](#pixel-level) · [Interactive](#interactive) · [Additional evaluation models](#additional-evaluation-models)

Figure 3 groups perception models by the level at which they connect language to an image. Image-level models align whole scenes with text. Region-level models locate objects, pixel-level models predict masks, and interactive models accept prompts or follow-up questions.

The first four groups follow Section 3.1. The final group collects additional methods from the evaluation tables. See the [task index](./README.md#model-capabilities) for the capabilities reported in Table 2.

## Image-level

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| DGTRS-CLIP | DGTRSD & DGTRS-CLIP: A Dual-Granularity Remote Sensing Image-Text Dataset and Vision Language Foundation Model for Alignment | 2025 | JSTARS 2025 | [Paper](https://arxiv.org/pdf/2503.19311) |
| TimeSenCLIP | TimeSenCLIP: A Vision-Language Model for Remote Sensing Using Single-Pixel Time Series | 2025 | ISPRS 2026 | [Paper](https://arxiv.org/abs/2508.11919) |
| RemoteCLIP | RemoteCLIP: A Vision Language Foundation Model for Remote Sensing | 2024 | TGRS 2024 | [Paper](https://ieeexplore.ieee.org/abstract/document/10504785) |
| GeoRSCLIP | RS5M and GeoRSCLIP: A Large Scale Vision-Language Dataset and A Vision-Language Foundation Model for Remote Sensing | 2023 | TGRS 2024 | [Paper](https://arxiv.org/abs/2306.11300) |
| SatCLIP | SatCLIP: Global, General-Purpose Location Embeddings with Satellite Imagery | 2023 | AAAI 2025 | [Paper](https://arxiv.org/pdf/2311.17179) |

## Region-level

Figure 3 names GLIP. Section 3.1 cites [Barbier et al. (2024)](http://dx.doi.org/10.1109/IGARSS53475.2024.10642561) on adapting foundation models for detection, but does not identify a separate GLIP paper.

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| LAE-DINO | Locate anything on earth: Advancing open-vocabulary object detection for remote sensing community | 2025 | AAAI 2025 | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/32672) |
| EagleVision | Eaglevision: Object-level attribute multimodal llm for remote sensing | 2025 | arXiv | [Paper](http://arxiv.org/abs/2503.23330) |
| CastDet | Toward open vocabulary aerial object detection with clip-activated student-teacher learning | 2024 | ECCV 2024 | [Paper](http://dx.doi.org/10.1007/978-3-031-73016-0_25) |
| GLIP | — | — | — | — |

## Pixel-level

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| InstructSAM | InstructSAM: A Training-Free Framework for Instruction-Oriented Remote Sensing Object Recognition | 2025 | NeurIPS 2025 | [Paper](https://arxiv.org/abs/2505.15818) |
| RemoteSAM | RemoteSAM: Towards Segment Anything for Earth Observation | 2025 | ACM MM 2025 | [Paper](https://dl.acm.org/doi/abs/10.1145/3746027.3754950) |
| RSRefSeg | Rsrefseg: Referring remote sensing image segmentation with foundation models | 2025 | IGARSS 2025 | [Paper](http://dx.doi.org/10.1109/IGARSS55030.2025.11243338) |
| RSRefSeg 2 | Rsrefseg 2: Decoupling referring remote sensing image segmentation with foundation models | 2025 | TGRS 2025 | [Paper](http://dx.doi.org/10.1109/TGRS.2025.3647535) |

## Interactive

EarthVQA appears here for its SOBA framework and under [question answering](./datasets.md#question-answering) for the dataset.

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| GeoPix | GeoPix: Multi-Modal Large Language Model for Pixel-level Image Understanding in Remote Sensing | 2025 | GRSM 2025 | [Paper](https://arxiv.org/abs/2501.06828) |
| Falcon | Falcon: A Remote Sensing Vision-Language Foundation Model | 2025 | arXiv | [Paper](https://arxiv.org/abs/2503.11070) |
| SkyEyeGPT | SkyEyeGPT: Unifying Remote Sensing Vision-Language Tasks via Instruction Tuning with Large Language Model | 2024 | ISPRS 2025 | [Paper](https://arxiv.org/abs/2401.09712) |
| SkySenseGPT | SkySenseGPT: A Fine-Grained Instruction Tuning Dataset and Model for Remote Sensing Vision-Language Understanding | 2024 | arXiv | [Paper](https://arxiv.org/abs/2406.10100) |
| EarthMarker | EarthMarker: Visual Prompt Learning for Region-level and Point-level Remote Sensing Imagery Comprehension | 2024 | TGRS 2024 | [Paper](https://arxiv.org/abs/2407.13596) |
| EarthGPT | Earthgpt: A universal multi-modal large language model for multi-sensor image comprehension in remotesensing domain | 2024 | TGRS 2024 | [Paper](https://arxiv.org/pdf/2401.16822) |
| RingMoGPT | RingMoGPT: A Unified Remote Sensing Foundation Model for Vision, Language, and grounded tasks | 2024 | TGRS 2024 | [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10777289&tag=1) |
| TEOChat | TEOChat: A Large Vision-Language Assistant for Temporal Earth Observation Data | 2024 | ICLR 2025 | [Paper](https://arxiv.org/pdf/2410.06234) |
| EarthVQA | Earthvqa: Towards queryable earth via relational reasoning-based remote sensing visual question answering | 2024 | AAAI 2024 | [Paper](http://dx.doi.org/10.1609/aaai.v38i6.28357) |
| RSUniVLM | RSUniVLM: A Unified Vision Language Model for Remote Sensing via Granularity-oriented Mixture of Experts. | 2024 | Pattern Recognit. 2026 | [Paper](https://arxiv.org/abs/2412.05679) |
| GeoGround | GeoGround: A Unified Large Vision-Language Model. for Remote Sensing Visual Grounding | 2024 | arXiv | [Paper](https://arxiv.org/abs/2411.11904) |
| REO-VLM | Reo-vlm: Transforming vlm to meet regression challenges in earth observation | 2024 | arXiv | [Paper](http://arxiv.org/abs/2412.16583) |
| RSGPT | RSGPT: A Remote Sensing Vision Language Model and Benchmark | 2023 | ISPRS 2025 | [Paper](https://arxiv.org/abs/2307.15266) |
| GeoChat | GeoChat: Grounded Large Vision-Language Model for Remote Sensing | 2023 | CVPR 2024 | [Paper](https://arxiv.org/abs/2311.15826) |

## Additional evaluation models

These methods appear in Tables 5, 7, 9, 13, 17 and 19. Figure 2 also places RemoteShield in 2026 but gives no separate bibliographic entry.

| Model | Paper Title | Year | Publication | Paper |
|---|---|---|---|---|
| ScoreRS | Quality-driven curation of remote sensing vision-language data via learned scoring models | 2026 | NeurIPS 2026 | [Paper](http://dx.doi.org/10.52202/085713-5699) |
| RSCOVLM | Co-training vision-language models for remote sensing multi-task learning | 2026 | Remote Sens. 2026 | [Paper](http://dx.doi.org/10.3390/rs18020222) |
| UniGeoSeg | Unigeoseg: Towards unified open-world segmentation for geospatial scenes | 2026 | CVPR 2026 | — |
| Text4Seg++ | Text4seg++: Advancing image segmentation via generative language modeling | 2026 | TPAMI 2026 | [Paper](http://dx.doi.org/10.1109/TPAMI.2026.3683307) |
| UniChange | Unichange: Unifying change detection with multimodal large language model | 2026 | CVPR 2026 | — |
| ChangeVLM | Changevlm: A language-guided semantic alignment framework for binary remote sensing change detection | 2026 | Remote Sens. 2026 | [Paper](http://dx.doi.org/10.3390/rs18101671) |
| LHRS-Bot-Nova | Lhrs-bot-nova: Improved multimodal large language model for remote sensing vision-language interpretation | 2025 | ISPRS 2025 | [Paper](http://dx.doi.org/10.1016/j.isprsjprs.2025.06.003) |
| VHM | Vhm: Versatile and honest vision language model for remote sensing image analysis | 2025 | AAAI 2025 | [Paper](http://dx.doi.org/10.1609/aaai.v39i6.32683) |
| GeoMag | Geomag: A vision-language model for pixel-level fine-grained remote sensing image parsing | 2025 | ACM MM 2025 | [Paper](http://dx.doi.org/10.1145/3746027.3754559) |
| EarthDial | Earthdial: Turning multi-sensory earth observations to interactive dialogues | 2025 | CVPR 2025 | [Paper](http://dx.doi.org/10.1109/CVPR52734.2025.01334) |
| GeoPixel | Geopixel: Pixel grounding large multimodal model in remote sensing | 2025 | ICML 2025 | — |
| LHRS-Bot | Lhrs-bot: Empowering remote sensing with vgi-enhanced large multimodal language model | 2024 | ECCV 2024 | [Paper](http://dx.doi.org/10.1007/978-3-031-72904-1_26) |
| RS-CapRet | Large language models for captioning and retrieving remote sensing images | 2024 | arXiv | [Paper](http://arxiv.org/abs/2402.06475) |
| BITA | Bootstrapping interactive image–text alignment for remote sensing image captioning | 2024 | TGRS 2024 | [Paper](http://dx.doi.org/10.1109/TGRS.2024.3359316) |
| ChangeCLIP | Changeclip: Remote sensing change detection with multimodal vision-language representation learning | 2024 | ISPRS 2024 | [Paper](http://dx.doi.org/10.1016/j.isprsjprs.2024.01.004) |
| SemiCD-VL | Semicd-vl: Visual-language model guidance makes better semi-supervised change detector | 2024 | TGRS 2024 | [Paper](http://dx.doi.org/10.1109/TGRS.2024.3512548) |

[Back to overview](./README.md)

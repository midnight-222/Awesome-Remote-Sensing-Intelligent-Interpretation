# Remote Sensing Datasets

[Overview](./README.md) · [Scene classification](#scene-classification) · [Image captioning](#image-captioning) · [Object counting](#object-counting) · [Question answering](#question-answering) · [Retrieval and pretraining](#retrieval-and-pretraining) · [Object detection](#object-detection) · [Visual grounding](#visual-grounding) · [Semantic and instance segmentation](#semantic-and-instance-segmentation) · [Referring segmentation](#referring-segmentation) · [Change detection](#change-detection) · [Change captioning](#change-captioning) · [Geospatial reasoning](#geospatial-reasoning) · [Agent interaction](#agent-interaction)

Browse the datasets by task or jump to the [evaluation guide](./README.md#evaluation-guide) for metrics and table numbers. The **Download** column retains the original access links. **Table 1** links point to additional resources cited in the survey, including project pages and code repositories. A dash marks an unavailable link.

## Scene classification

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| METER-ML | 2022 | METER-ML: A Multi-Sensor Earth Observation Benchmark for Automated Methane Source Mapping | [Paper](https://arxiv.org/abs/2207.11166) | [Download](https://stanfordmlgroup.github.io/projects/meter-ml/) |
| AID | 2017 | AID: A Benchmark Data Set for Performance Evaluation of Aerial Scene Classification | [Paper](https://ieeexplore.ieee.org/abstract/document/7907303) | [Download](https://captain-whu.github.io/AID/) |
| NWPU-RESISC45 | 2017 | Remote Sensing Image Scene Classification: Benchmark and State of the Art | [Paper](https://ieeexplore.ieee.org/abstract/document/7891544) | [Download](https://gcheng-nwpu.github.io/#Datasets) · [Table 1](https://gcheng-nwpu.github.io/) |
| SIRI-WHU | 2016 | Bag-of-Visual-Words Scene Classifier With Local and Global Features for High Spatial Resolution Remote Sensing Imagery | [Paper](https://ieeexplore.ieee.org/abstract/document/7466064) | [Download](https://opendatalab.com/OpenDataLab/SIRI-WHU_Google_image) |
| WHU-RS19 | 2010 | Satellite image classification via two-layer sparse coding with biased image representation | [Paper](https://ieeexplore.ieee.org/document/5545358) | [Download](https://captain-whu.github.io/BED4RS/#) |

## Image captioning

Table 6 abbreviates UCM-Captions as UCM. Table 1 uses the GeoText-1652-test split.

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| GeoText-1652 | 2024 | Towards Natural Language-Guided Drones: GeoText-1652 Benchmark with Spatial Relation Matching | [Paper](https://link.springer.com/chapter/10.1007/978-3-031-73247-8_13) | [Download](https://huggingface.co/datasets/truemanv5666/GeoText1652_Dataset) · [Table 1](https://github.com/MultimodalGeo/GeoText-1652) |
| NWPU-Captions | 2022 | NWPU-Captions Dataset and MLCA-Net for Remote Sensing Image Captioning | [Paper](https://ieeexplore.ieee.org/abstract/document/9866055) | [Download](https://github.com/HaiyanHuang98/NWPU-Captions/tree/main) · [Table 1](https://github.com/HaiyanHuang98/NWPU-Captions) |
| RSICD | 2017 | Exploring Models and Data for Remote Sensing Image Caption Generation | [Paper](https://ieeexplore.ieee.org/abstract/document/8240966) | [Download](https://github.com/201528014227051/RSICD_optimal) |
| UCM-Captions | 2016 | Deep semantic understanding of high resolution remote sensing image | [Paper](https://ieeexplore.ieee.org/abstract/document/7546397) | [Download](https://pan.baidu.com/s/1mjPToHq#list/path=%2F) · [Table 1](https://github.com/201528014227051/RSICD_optimal) |
| Sydney | 2016 | Deep semantic understanding of high resolution remote sensing image | [Paper](http://dx.doi.org/10.1109/CITS.2016.7546397) | — |

## Object counting

Table 8 lists RSOC. Table 9 reports zero-shot results on RSOD and NWPU-VHR. The survey does not give a separate RSOD reference.

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| DroneCrowd | 2021 | Detection, Tracking, and Counting Meets Drones in Crowds: A Benchmark | [Paper](https://ieeexplore.ieee.org/document/9578305) | [Download](https://drive.google.com/file/d/1HY3V4QObrVjzXUxL_J86oxn2bi7FMUgd/view) |
| RSOC | 2020 | Counting From Sky: A Large-Scale Data Set for Remote Sensing Object Counting and a Benchmark Method | [Paper](https://ieeexplore.ieee.org/abstract/document/9200587) | [Download](https://github.com/gaoguangshuai/Counting-from-Sky-A-Large-scale-Dataset-for-Remote-Sensing-Object-Counting-and-A-Benchmark-Method) |
| CARPK | 2017 | Drone-Based Object Counting by Spatially Regularized Regional Proposal Network | [Paper](https://ieeexplore.ieee.org/document/8237708) | [Download](https://lafi.github.io/LPN/) |
| NWPU-VHR | 2014 | Multi-class geospatial object detection and geographic image classification based on collection of part detectors | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0924271614002524) | [Download](https://github.com/Gaoshuaikun/NWPU-VHR-10) |

## Question answering

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| RSVLM-QA | 2025 | Rsvlmqa: A benchmark dataset for remote sensing vision language model-based question answering | [Paper](http://dx.doi.org/10.1145/3746027.3758235) | — |
| EarthVQA | 2024 | EarthVQA: Towards Queryable Earth via Relational Reasoning-Based Remote Sensing Visual Question Answering | [Paper](https://arxiv.org/abs/2312.12222) | [Download](https://huggingface.co/datasets/Kingdrone-Junjue/EarthVLSet/tree/main) · [Table 1](https://github.com/Junjue-Wang/EarthVQA) |
| RSVQA | 2020 | RSVQA: Visual Question Answering for Remote Sensing Data | [Paper](https://ieeexplore.ieee.org/abstract/document/9088993) | [Download](https://rsvqa.sylvainlobry.com/#dataset) · [Table 1](https://github.com/syvlo/RSVQA) |

## Retrieval and pretraining

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| SkyScript | 2024 | SkyScript: A Large and Semantically Diverse Vision-Language Dataset for Remote Sensing | [Paper](https://ojs.aaai.org/index.php/AAAI/article/view/28393) | [Download](https://github.com/wangzhecheng/SkyScript) |
| RS5M | 2024 | RS5M and GeoRSCLIP: A Large-Scale Vision-Language Dataset and a Large Vision-Language Model for Remote Sensing | [Paper](https://ieeexplore.ieee.org/abstract/document/10679571) | [Download](https://github.com/om-ai-lab/RS5M) · [Table 1](https://huggingface.co/datasets/omlab/RS5M) |
| RSITMD | 2022 | Exploring a Fine-Grained Multiscale Method for Cross-Modal Remote Sensing Image Retrieval | [Paper](https://arxiv.org/abs/2204.09868) | [Download](https://github.com/xiaoyuan1996/AMFMN) · [Table 1](https://github.com/xiaoyuan1996/AMFMN/tree/master/RSITMD) |

## Object detection

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| DIOR-R | 2022 | Anchor-Free Oriented Proposal Generator for Object Detection | [Paper](https://ieeexplore.ieee.org/abstract/document/9795321) | [Download](https://drive.google.com/drive/folders/1UdlgHk49iu6WpcJ5467iT-UqNPpx__CC) |
| FAIR1M | 2022 | FAIR1M: A benchmark dataset for fine-grained object recognition in high-resolution remote sensing imagery | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0924271621003269) | [Download](https://huggingface.co/datasets/blanchon/FAIR1M) |
| DIOR | 2020 | Object detection in optical remote sensing images: A survey and a new benchmark | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0924271619302825) | [Download](https://opendatalab.org.cn/OpenDataLab/DIOR) · [Table 1](http://www.escience.cn/people/JunweiHan/DIOR.html) |
| DOTA | 2018 | DOTA: A Large-scale Dataset for Object Detection in Aerial Images | [Paper](https://arxiv.org/abs/1711.10398) | [Download](https://captain-whu.github.io/DOTA/) |
| xView | 2018 | xView: Objects in Context in Overhead Imagery | [Paper](https://arxiv.org/abs/1802.07856) | [Download](https://challenge.xviewdataset.org/data-download) · [Table 1](https://xviewdataset.org/) |

## Visual grounding

Tables 1 and 12 both date DIOR-RSVG to 2023.

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| DIOR-RSVG | 2023 | RSVG: Exploring Data and Models for Visual Grounding on Remote Sensing Data | [Paper](https://ieeexplore.ieee.org/abstract/document/10056343) | [Download](https://drive.google.com/drive/folders/1hTqtYsC6B-m4ED2ewx5oKuYZV13EoJp_) · [Table 1](https://github.com/ZhanYang-nwpu/RSVG-pytorch) |
| RSVG | 2022 | Visual Grounding in Remote Sensing Images | [Paper](https://dl.acm.org/doi/abs/10.1145/3503161.3548316) | [Download](https://drive.google.com/file/d/1kgnmVC6FVKdxCwaoG77sOfkaIHS_XiFt/view) |

## Semantic and instance segmentation

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| SAMRS | 2023 | Samrs: Scaling-up remote sensing segmentation dataset with segment anything model | [Paper](http://dx.doi.org/10.52202/075280-0385) | — |
| LoveDA | 2021 | LoveDA: A Remote Sensing Land-Cover Dataset for Domain Adaptive Semantic Segmentation | [Paper](https://arxiv.org/abs/2110.08733) | [Download](https://zenodo.org/records/5706578) · [Table 1](https://doi.org/10.5281/zenodo.5706578) |
| FloodNet | 2021 | FloodNet: A High Resolution Aerial Imagery Dataset for Post Flood Scene Understanding | [Paper](https://ieeexplore.ieee.org/abstract/document/9460988) | [Download](https://drive.google.com/drive/folders/1leN9eWVQcvWDVYwNb2GCo5ML_wBEycWD) · [Table 1](https://github.com/BinaLab/FloodNet-Supervised_v1.0) |
| GID | 2020 | Land-cover classification with high-resolution remote sensing images using transferable deep models | [Paper](https://www.sciencedirect.com/science/article/abs/pii/S0034425719303414) | [Download](https://captain-whu.github.io/GID/) |
| iSAID | 2019 | iSAID: A Large-scale Dataset for Instance Segmentation in Aerial Images | [Paper](https://arxiv.org/abs/1905.12886) | [Download](https://captain-whu.github.io/iSAID/) |
| Potsdam | 2012 | The isprs benchmark on urban object classification and 3d building reconstruction | [Paper](http://dx.doi.org/10.5194/isprsannals-I-3-293-2012) | — |
| Vaihingen | 2012 | The isprs benchmark on urban object classification and 3d building reconstruction | [Paper](http://dx.doi.org/10.5194/isprsannals-I-3-293-2012) | — |

## Referring segmentation

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| NWPU-Refer | 2025 | A Large-Scale Referring Remote Sensing Image Segmentation Dataset and Benchmark | [Paper](https://arxiv.org/abs/2506.03583) | [Download](https://github.com/CVer-Yang/NWPU-Refer) |
| RemoteSAM-270K | 2025 | RemoteSAM: Towards Segment Anything for Earth Observation | [Paper](https://dl.acm.org/doi/abs/10.1145/3746027.3754950) | [Download](https://huggingface.co/datasets/1e12Leon/RemoteSAM270k/tree/main) · [Table 1](https://github.com/1e12Leon/RemoteSAM) |
| RRSIS-D | 2024 | Rotated Multi-Scale Interaction Network for Referring Remote Sensing Image Segmentation | [Paper](https://arxiv.org/abs/2312.12470) | [Download](https://drive.google.com/drive/folders/1Xqi3Am2Vgm4a5tHqiV9tfaqKNovcuK3A) |
| RefSegRS | 2023 | RRSIS: Referring Remote Sensing Image Segmentation | [Paper](https://ieeexplore.ieee.org/abstract/document/10458079) | [Download](https://huggingface.co/datasets/JessicaYuan/RefSegRS) |

## Change detection

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| S2Looking | 2021 | S2Looking: A Satellite Side-Looking Dataset for Building Change Detection | [Paper](https://www.mdpi.com/2072-4292/13/24/5094) | [Download](https://drive.google.com/drive/folders/1zzb6hif2hwWx4z8UIMLpMAInkhbmmrFY) |
| SECOND | 2021 | Asymmetric Siamese Networks for Semantic Change Detection in Aerial Images | [Paper](https://ieeexplore.ieee.org/document/9555824) | [Download](https://captain-whu.github.io/SCD/) |
| LEVIR-CD | 2020 | A Spatial-Temporal Attention-Based Method and a New Dataset for Remote Sensing Image Change Detection | [Paper](https://www.mdpi.com/2072-4292/12/10/1662) | [Download](https://justchenhao.github.io/LEVIR/) |
| WHU-CD | 2018 | Fully convolutional networks for multisource building extraction from an open aerial and satellite imagery data set | [Paper](http://dx.doi.org/10.1109/TGRS.2018.2858817) | — |

## Change captioning

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| LEVIR-CC | 2022 | Remote Sensing Image Change Captioning With Dual-Branch Transformers: A New Method and a Large Scale Dataset | [Paper](https://ieeexplore.ieee.org/abstract/document/9934924) | [Download](https://github.com/Chen-Yang-Liu/LEVIR-CC-Dataset) · [Table 1](https://github.com/Chen-Yang-Liu/RSICC) |

## Geospatial reasoning

Figure 2 also names EarthReason in 2025. The survey gives no separate paper or download link for it.

Table 1 reports 610,000 reasoning samples for GeoZero-Instruct, 384,591 for Geo-CoT380k, 4,300 for RS-EoT-4K and 500,000 for MP16-Rand-500K.

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| RS-EoT-4K | 2026 | Asking like Socrates: Socrates helps VLMs understand remote sensing images | [Paper](https://arxiv.org/abs/2511.22396) | [Download](https://huggingface.co/datasets/ShaoRun/RS-EoT-4K) |
| MP16-Rand-500K | 2026 | Vision-Language Reasoning for Geolocalization: A Reinforcement Learning Approach | [Paper](https://arxiv.org/abs/2601.00388) | [Download](https://huggingface.co/datasets/Jia-py/MP16-Pro) · [Table 1](https://github.com/aialt/geo-r) |
| GeoZero-Instruct | 2025 | GeoZero: Incentivizing Reasoning from Scratch on Geospatial Scenes | [Paper](https://arxiv.org/abs/2511.22645) | [Download](https://huggingface.co/datasets/hjvsl/GeoZero_Train_Datasets/tree/main) · [Table 1](https://github.com/MiliLab/GeoZero) |
| Geo-CoT380k | 2025 | Towards Faithful Reasoning in Remote Sensing: A Perceptually-Grounded GeoSpatial Chain-of-Thought for Vision-Language Models | [Paper](https://arxiv.org/abs/2509.22221) | [Download](https://huggingface.co/datasets/minglanga/GeoCoT380k) |

## Agent interaction

Section 3.3.1 describes how RemoteAgent uses VagueEO to interpret vague requests. The year and paper below refer to RemoteAgent.

| Dataset | Year | Paper Title | Paper Link | Download |
|---|---|---|---|---|
| VagueEO | 2026 | Remoteagent: Bridging vague human intents and earth observation with rl-based agentic mllms | [Paper](http://dx.doi.org/10.1109/TGRS.2026.3724339) | — |

[Back to overview](./README.md)

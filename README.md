# Awesome Remote Sensing Intelligent Interpretation

A curated collection of remote sensing foundation models, perception models, reasoning models, agents, and datasets.

Companion to *Vision-Language Models for Remote Sensing Intelligent Interpretation: Progress, Challenges, and Advances*. The survey timeline covers work through November 2026.

## Contents

| Resource | Entries | Browse by |
|---|---:|---|
| [Remote Sensing Foundation Models](./rsfm.md) | 22 | Visual pretraining and evaluation baselines |
| [Remote Sensing Perception Models](./perception.md) | 43 | [Image](./perception.md#image-level) · [Region](./perception.md#region-level) · [Pixel](./perception.md#pixel-level) · [Interactive](./perception.md#interactive) |
| [Remote Sensing Reasoning Models](./reasoning.md) | 19 | [SFT](./reasoning.md#supervised-fine-tuning) · [SFT + RL](./reasoning.md#sft-and-reinforcement-learning) · [Pure RL](./reasoning.md#pure-reinforcement-learning) |
| [Remote Sensing Agents](./agents.md) | 12 | [Single-agent](./agents.md#single-agent-systems) · [Multi-agent](./agents.md#multi-agent-systems) |
| [Remote Sensing Datasets](./datasets.md) | 48 | [Evaluation tasks](#evaluation-guide) · [Geospatial reasoning](./datasets.md#geospatial-reasoning) · [Agent interaction](./datasets.md#agent-interaction) |

Figure 3 groups 56 entries into perception, reasoning and agents. The catalog also includes visual baselines and additional methods from the evaluation tables. Entries are sorted by year within each group. The year of a linked preprint can differ from its publication year. A dash marks information unavailable in the sources.

## Evaluation guide

Choose a task to find dataset papers and downloads. Each row lists the datasets introduced for that task. The results tables sometimes evaluate only a subset or use a different split.

| Task | Datasets | Reported metrics | Survey tables |
|---|---|---|---|
| [Scene classification](./datasets.md#scene-classification) | AID, NWPU-RESISC45, WHU-RS19, SIRI-WHU, METER-ML | Overall accuracy | 3–5 |
| [Image captioning](./datasets.md#image-captioning) | UCM-Captions, Sydney, RSICD | BLEU-1–4, METEOR, ROUGE-L, CIDEr | 6–7 |
| [Object counting](./datasets.md#object-counting) | RSOC, NWPU-VHR, CARPK, DroneCrowd | Accuracy, MAE | 8–9 |
| [Object detection](./datasets.md#object-detection) | xView, DIOR (horizontal), DIOR-R, FAIR1M (rotated) | mAP | 10–11 |
| [Visual grounding](./datasets.md#visual-grounding) | RSVG, DIOR-RSVG | Accuracy@0.5 | 12–13 |
| [Semantic segmentation](./datasets.md#semantic-and-instance-segmentation) | Potsdam, Vaihingen, iSAID, GID, LoveDA | mIoU, mF1 | 14–15 |
| [Referring segmentation](./datasets.md#referring-segmentation) | RefSegRS, RRSIS-D, NWPU-Refer | cIoU, mIoU | 16–17 |
| [Change detection](./datasets.md#change-detection) | WHU-CD, LEVIR-CD, S2Looking (binary), SECOND (semantic) | F1, IoU | 18–19 |

Compare scores under the same training and evaluation settings. For example, on RSICD, SkyEyeGPT scores higher than BITA on BLEU-4 but lower on CIDEr (Table 7).

## Model capabilities

The index below lists the checkmarks in Table 2 by task. It covers 30 models. A missing entry means the table did not mark that capability.

| Task | Models |
|---|---|
| Image captioning (IC) | RSGPT, GeoChat, EarthGPT, SkyEyeGPT, SkySenseGPT, EarthMarker, RingMoGPT, GeoPix, Falcon, RemoteSAM, RemoteReasoner, RSThinker, GeoZero |
| Visual question answering (VQA) | RSGPT, GeoChat, EarthGPT, SkyEyeGPT, SkySenseGPT, EarthMarker, TEOChat, RingMoGPT, RSUniVLM, GeoPix, Falcon, TinyRS-R1, RemoteReasoner, RSThinker, GeoVLM-R1, FineRS, RS-EoT, GeoZero, GeoReason |
| Visual grounding (VG) | GeoChat, EarthMarker, GeoGround, RSUniVLM, GeoPix, Falcon, DGTRS-CLIP, RemoteSAM, TinyRS-R1, SegEarth-R1, RemoteReasoner, RSThinker, GeoVLM-R1, RS-EoT, GeoZero, GeoReason |
| Image retrieval (IR) | RemoteCLIP, GeoRSCLIP, SatCLIP, DGTRS-CLIP, TimeSenCLIP, GeoVLM-R1 |
| Change detection (CD) | RingMoGPT, RSUniVLM, Falcon, GeoVLM-R1 |
| Scene classification (SC) | RemoteCLIP, GeoRSCLIP, GeoChat, SatCLIP, EarthGPT, EarthMarker, RingMoGPT, RSUniVLM, Falcon, DGTRS-CLIP, RemoteSAM, TinyRS-R1, TimeSenCLIP, RemoteReasoner, RSThinker, GeoVLM-R1, GeoZero, GeoReason |
| Semantic segmentation (SS) | Falcon, RemoteSAM, SegEarth-R1, RemoteReasoner, FineRS |
| Object detection (OD) | EarthGPT, LAE-DINO, RingMoGPT, GeoPix, Falcon, RemoteSAM, InstructSAM, RemoteReasoner, RSThinker, GeoVLM-R1, GeoReason |
| Object counting (OC) | RemoteCLIP, GeoChat, Falcon, RemoteSAM, InstructSAM, RSThinker, GeoReason |
| Referring expression comprehension (REC) | GeoChat, EarthGPT, SkyEyeGPT, SkySenseGPT, EarthMarker, TEOChat, GeoGround, Falcon, SegEarth-R1, Geo-R1 |
| Referring expression segmentation (RES) | GeoGround, RSUniVLM, GeoPix, RemoteSAM, SegEarth-R1, RemoteReasoner, Geo-R1 |
| Temporal referring expression (TRE) | EarthGPT, TEOChat, RSUniVLM |
| Referring expression generation (REG) | SkyEyeGPT, SkySenseGPT, RingMoGPT |

[RSFM](./rsfm.md) · [Perception](./perception.md) · [Reasoning](./reasoning.md) · [Agents](./agents.md) · [Datasets](./datasets.md)

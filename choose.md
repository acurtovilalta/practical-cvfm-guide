# Choose a Foundation Model

Use this page if you want to **select an existing foundation model** for your problem.

The goal is simple:

> **Given my data type and application domain, which FM family and which starting models should I try first?**

This page does **not** aim to list every foundation model available in the literature. Instead, it summarizes only the FMs that were included in our survey paper after applying our **inclusion criteria**. Many additional models exist, but the tables below are intentionally restricted to the subset that met the survey selection protocol.

---

## 1. What data do you have?

### A. Single-modality 2D images
Which domain are your images from?
- [Remote sensing](#single-modality-vision-fm-in-remote-sensing)
- [Medicine](#single-modality-vision-fm-in-medicine)
- [Natural images](#single-modality-vision-fm-in-natural-images)

### B. Multi-modality imaging
Which domain are your images from?
- [Remote sensing](#multi-modality-vision-fm-in-remote-sensing)
- [Medicine](#multi-modality-vision-fm-in-medicine)

### C. Image + text
Which domain are your images from?
- [Remote sensing](#vision-language-fm-in-remote-sensing)
- [Medicine](#vision-language-fm-in-medicine)
- [Natural images](#vision-language-fm-in-natural-images)

### D. 3D data
Which domain are your images from?
- [Medicine](#3d-vision-fm-in-medicine)


---
## Single-modality Vision FM in Remote Sensing

When selecting a single-modality remote-sensing FM, the most important criteria are the **pretraining data**, the **pretraining paradigm**, and the **downstream tasks used for evaluation**. In practice, preference should be given to models whose pretraining distribution is as close as possible to the target downstream setting, including imaging modality, sensor properties, spatial resolution, and temporal structure. The pretraining objective is also informative, since masked modeling, contrastive learning, and related self-supervised strategies tend to induce different transfer behavior. Finally, the reported downstream evaluations provide the most direct evidence of where a model is likely to be effective, and should therefore guide whether it is better suited to classification, detection, segmentation, or temporally structured remote-sensing tasks.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ViT-B | 2023 | optical RGB | MIM | MillionAID | 1M | Image Encoder-Decoder | detection, scene classification | [GitHub](https://github.com/ViTAE-Transformer/Remote-Sensing-RVSA) |
| SpectralGPT | 2024 | Multi-spectral Image | MIM | Sentinel-2 | ~1.5M | Image Encoder-Decoder | classification, segmentation | [GitHub](https://github.com/danfenghong/IEEE_TPAMI_SpectralGPT) |
| SatViT | 2022 | Multi-spectral Image | MIM | Sentinel-1/2 | 1.3M | Image Encoder-Decoder | classification | [GitHub](https://github.com/antofuller/SatViT) |
| RingMo | 2023 | optical RGB | Modified MIM: PIMask | Six public datasets stated in paper | 2M | Image Encoder-Decoder | classification, detection | [GitHub](https://github.com/comeony/RingMo) |
| RadioGalaxy Zoo | 2024 | radio images | BYOL | RGZ DR1, MiraBest | 108K | Parallel Encoders / teacher-student | classification | [GitHub](https://github.com/inigoval/byol) |
| SITSMoCo | 2024 | Multi-spectral time series | MoCo | Sentinel-2 | 1M | Parallel Encoders | crop classification | [GitHub](https://github.com/YXu556/SITS-MoCo) |
| SITS-Former | 2022 | 2D patches of multi-temporal series | MIM + temporal encoding | Sentinel-2 | 1.66M | Encoder-Decoder | classification | [GitHub](https://github.com/linlei1214/SITS-Former) |
| PatternNet | 2024 | optical RGB | SimSiam | MLMRSNet, Resisc45, PatternNet | 170K | Image Encoder | classification | NA |
| SARATR-X | 2025 | SAR | MIM | SARDet-180K | 180k | Encoder-Decoder | classification, detection | [GitHub](https://github.com/waterdisappear/SARATR-X) |
| CV-SAR | 2026 | SAR | physics-guided self-supervision | Not stated | 400k | Encoder-Decoder | segmentation, classification | NA |

---
## Single-modality Vision FM in Medicine
When selecting a single-modality medical vision FM, the same three criteria remain central: **pretraining data**, **pretraining paradigm**, and **evaluated downstream tasks**. In this setting, dataset alignment is particularly important because transfer performance is often highly sensitive to imaging modality, acquisition protocol, anatomical site, and disease prevalence. The pretraining objective should also be considered carefully, since contrastive, masked, reconstruction-based, and hybrid strategies may favor different forms of transfer. Finally, the downstream benchmarks reported for each model provide the most direct indication of whether a given FM is better suited to classification, segmentation, detection, grading, biomarker prediction, or other clinically relevant tasks.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CheSS | 2023 | X-Rays | MoCo | N/A | 4.8M | Parallel Encoders | classification |  [GitHub](https://github.com/mi2rl/CheSS) |
| UNI | 2024 | Histopathology patches | DINOv2 | GTEx | >100M | Parallel Encoders / teacher-student | detection, grading | [GitHub](https://github.com/mahmoodlab/UNI) |
| Virchow | 2024 | H&E whole-slide images | DINOv2 | N/A | 2000M tiles | Image Encoder / teacher-student | detection, biomarker prediction | [GitHub](https://github.com/paige-ai/Virchow) |
| DinoBloom | 2024 | WBC microscopy images | DINOv2 | BMC, AMLHehr, AMLMate | 380K | Image Encoder / teacher-student | classification | [GitHub](https://github.com/marrlab/DinoBloom) |
| USFM | 2024 | Ultrasound | MIM | 3M-US | 2.19M | Image Encoder-Decoder | segmentation, classification | [GitHub](https://github.com/openmedlab/USFM) |
| AARL | 2025 | X-Rays | pixel restoration + anatomy-aware learning | ChestX-ray14 | 67K | Encoder-Decoder | classification, segmentation | NA |
| RadLaS | 2025 | X-Rays | MIM + contrastive loss | MIMIC-CXR | 294K | Encoder-Decoder | classification, localization | NA |
| DAX | 2026 | X-Rays | DINO | N/A | 632K | Image Encoder / teacher-student | classification, segmentation | [GitHub](https://github.com/JoshuaScheuplein/DAX) |
| PathBot | 2025 | pathology | MIM + contrastive loss | TCGA | 30M | Image Encoder / teacher-student | detection, classification | NA |
| CheXFound | 2025 | X-Rays | MIM + DINOv2 | CXR-987K | ~1M | Image Encoder / teacher-student | detection, classification | [GitHub](https://github.com/RPIDIAL/CheXFound) |

---
## Single-modality Vision FM in Natural Images
When selecting a single-modality vision FM for natural images, the same core considerations apply: **pretraining data**, **pretraining paradigm**, and **evaluated downstream tasks**. In this setting, the scale and diversity of the pretraining corpus are often key determinants of transfer quality, particularly when the downstream task differs from standard image classification. The pretraining objective should also be considered explicitly, since masked modeling, in-context pretraining, and self-distillation strategies can favor different forms of generalization. Finally, the downstream tasks reported in the original studies provide practical evidence of the regimes in which each model is most reliable, and should therefore guide model choice for classification, segmentation, detection, pose estimation, or broader dense prediction tasks.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BEiT | 2022 | Natural Images | MIM | ImageNet-1K | 1.28M | Image Encoder-Decoder | classification, segmentation | [GitHub](https://github.com/microsoft/unilm/tree/master/beit) |
| DiT | 2022 | Document images | MIM | IIT-CDIP | 42M | Image Encoder-Decoder | classification, layout analysis | [GitHub](https://github.com/microsoft/unilm/tree/master/dit) |
| Sapiens | 2025 | Natural Images | MAE | Humans-3000 Dataset | 300M | Encoder-Decoder | segmentation, pose estimation | [GitHub](https://github.com/facebookresearch/sapiens) |
| Painter | 2023 | Natural Images | MIM | SIDD, LOL, Rain datasets | ~15K | Image Encoder | segmentation, detection | [GitHub](https://github.com/baaivision/Painter) |
| SegGPT | 2023 | Natural Images | In-context coloring (MIM) | Eight public datasets stated | Not stated | Image Encoder-Decoder | segmentation | [GitHub](https://github.com/baaivision/Painter) |
| POA | 2025 | Natural Images | DINOv2 | ImageNet-1K | 1M | Image Encoder / teacher-student | classification, detection | [GitHub](https://github.com/alipay/POA) |


---

## Multi-modality Vision FM in Remote Sensing
When selecting a multi-modality remote-sensing FM, model choice should be guided primarily by the **combination of modalities used during pretraining**, the **pretraining objective**, and the **downstream tasks on which the model has been validated**. This is particularly important in Earth observation because transfer depends strongly on whether the target problem requires optical, SAR, multi-spectral, temporal, or cross-sensor information, and because different models vary substantially in how they fuse or preserve modality-specific structure. The pretraining paradigm should therefore be interpreted together with the architecture, especially when comparing unified encoders, fusion encoders, and modality-specific branches. Finally, the reported downstream evaluations provide the most practical indication of whether a model is better suited to classification, segmentation, or broader cross-modal remote-sensing transfer.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MMEarth | 2025 | Multi-spectral Imagery | MIM + multi-task | MMEarth | 1.2M | Encoder-Decoder | classification, segmentation | [GitHub](https://github.com/vishalned/MMEarth-train) |
| MSFE | 2023 | optical RGB, infrared | MIM + MoCo | QuickBird, Gaofen, WorldView Millions (NS) | NS | Parallel Encoders + Decoder | classification, segmentation | NA |
| SkySense | 2024 | Multi-spectral time series | multi-granularity | HSROIs, Sentinel-2 | 21.5M | Parallel Encoders | segmentation, detection | [GitHub](https://github.com/Jack-bo1220/SkySense) |
| MURF | 2024 | Optical RGB, SAR | MIM | SSL4EO-S12 | 1M | Encoder-Decoder | classification, segmentation | NA |
| RingMoE | 2025 | optical, multi-spectral | MIM | Not stated | 400M | Parallel Encoders + Decoder | classification, detection | [GitHub](https://github.com/HanboBizl/RingMoE) |
| SkySense++ | 2025 | Multi-spectral time series | multi-granularity contrastive learning | HSROIs, Sentinel-2 | 21.5M | Fusion Encoders | classification, segmentation | [GitHub](https://github.com/kang-wu/SkySensePlusPlus) |

---
## Multi-modality Vision FM in Medicine
When selecting a multi-modality medical vision FM, the key considerations are the **modalities represented during pretraining**, the **pretraining objective**, and the **scope of the downstream evaluations**. This is particularly important in medicine because transfer performance is often highly dependent on whether the target task involves cross-modal alignment, joint reasoning over heterogeneous inputs, or modality-specific structural understanding. The pretraining paradigm should therefore be interpreted together with the architectural design, especially when comparing vision-language models, multimodal encoders, adapted LLMs, and hybrid 2D-3D systems. Finally, the downstream tasks reported for each model provide the clearest indication of whether it is better suited to classification, retrieval, VQA, segmentation, report-related reasoning, or broader multimodal clinical prediction.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M(3)AE | 2022 | CT, X-Ray, Ultrasound, MRI | MIM + image-text alignment | ROCO, MedICaT | ~298K | Parallel Encoders + Decoder | VQA, classification | [GitHub](https://github.com/zhjohnchan/M3AE) |
| BiomedCLIP | 2024 | radiology images, pathology images, paired text | Image-Text Alignment | PMC-15M | 15M image-text pairs | Parallel Encoders | retrieval, image classification | [GitHub](https://github.com/microsoft/BiomedCLIP_data_pipeline) |
| LLaVA-Med | 2023 | CT, X-Ray, Ultrasound, MRI | Image-Text Alignment + instruction tuning | PMC-15M | 600K | Adapted LLM | VQA | [GitHub](https://github.com/microsoft/LLaVA-Med) |
| LVM-Med | 2023 | X-Ray, slices of CT, MRI | Graph Matching | 55 public datasets stated in paper | 1.3M | Image Encoder | segmentation, classification | [GitHub](https://github.com/duyhominhnguyen/LVM-Med) |
| Adam | 2024 | X-Rays, fundus images | Hierarchical contrastive learning | ChestX-ray14, EyePACS | 112K X-rays | Image Encoder | classification, segmentation | [GitHub](https://github.com/MR-HosseinzadehTaher/Eden) |
| RETFound | 2023 | CFP, OCT images | MIM | EyePACS | 1.64M | Image Encoder-Decoder | classification, prognosis | [GitHub](https://github.com/rmaphoh/RETFound) |
| BiomedGPT | 2024 | MRI, X-ray, Ultrasound | masked modeling + text generation | 14 public datasets stated in paper | ~590K images | Parallel Encoders + Decoder | classification, VQA | [GitHub](https://github.com/taokz/BiomedGPT) |
| UrFound | 2024 | Retinal images | CFM MIM | OCTCELL, EYEPACS, RFMiD | 185M | Encoder-Decoder | classification | [GitHub](https://github.com/yukkai/UrFound) |
| Uni4Eye | 2022 | 3D visual optical multimodal images | MIM | mmOph-v1 | 95.9K | Encoder-Decoder | classification | NA |
| RadFM | 2025 | X-rays, CT, MRI, PET | autoregressive LLM | MedMD | 16M | Adapted LLM | classification, VQA | [GitHub](https://github.com/chaoyi-wu/RadFM) |
| VIS-MAE | 2025 | CT, X-Ray, Ultrasound, MRI | MIM | Extended RadImageNet | 2.5M | Encoder-Decoder | classification, segmentation | [GitHub](https://github.com/lzl199704/VIS-MAE) |
| FastGlioma | 2024 | Stimulated Raman histology | Hierarchical contrastive learning | OpenSRH | 4M microscopy images | Two stage Encoder | classification, scoring | [GitHub](https://github.com/MLNeurosurg/fastglioma) |
| Medformer | 2025 | 3D vision foundation model | hierarchical, x-ray image-based SSL | MedMNIST | 235K | Parallel Encoders | classification, regression | NA |
| RadCLIP | 2025 | X-rays, CT, MRI + text | Image-Text Alignment | CMB, MOS-MED, Duke-Abdominal | 1.1M 2D images | Parallel Encoders | classification, retrieval | [GitHub](https://github.com/luzhixiu/RadCLIP) |
| PathoDuet | 2024 | H&E, IHC | MoCo | TCGA, HyReCo, BCI | 11K WSI 21K IHC | Image Encoder + multi-branch SSL | classification | [GitHub](https://github.com/openmedlab/PathoDuet) |
| Uni4Eye++ | 2024 | Multi-modal ophthalmic images | MIM | mmOph-v2 | 95.9K | Encoder-Decoder | classification | [GitHub](https://github.com/Davidczy/Uni4Eye_pp) |


---

## Vision-Language FM in Remote Sensing
When selecting a vision-language FM for remote sensing, the key criteria are the **image-text pretraining data**, the **alignment objective**, and the **downstream tasks used for evaluation**. This is especially important because language supervision in Earth observation can vary substantially in quality, granularity, and semantic grounding, ranging from captions and metadata to task-specific textual descriptions. The pretraining paradigm should therefore be considered together with the data source, particularly when comparing standard contrastive alignment against hybrids that incorporate masked modeling or additional language objectives. Finally, the reported downstream evaluations provide the clearest evidence of whether a model is primarily effective for retrieval, classification, linear probing, or broader cross-modal remote-sensing transfer.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RemoteCLIP | 2024 | Multi-spectral images + text | Image-Text Alignment | RET-3, DET-10, SEG-4, UAV | ~829K image-text pairs | Parallel Encoders | linear probing, classification, retrieval | [GitHub](https://github.com/ChenDelong1999/RemoteCLIP) |
| SARCLIP | 2026 | SAR + text | CLIP | SARCAP | 400K | Parallel Encoders | retrieval, classification | [GitHub](https://github.com/CAESAR-Radi/SARCLIP) |
| MKSP | 2026 | Multi-spectral images + text | MIM + MLM + contrastive learning | UCM-captions, Sydney-captions | 35K | Parallel Encoders | classification, segmentation | NA |

---
## Vision-Language FM in Medicine
When selecting a vision-language FM for medicine, the main criteria should be the **image-text pretraining data**, the **alignment or generative objective**, and the **downstream tasks used for evaluation**. This is especially important because medical language varies substantially across modalities and applications, ranging from radiology reports and pathology descriptions to ophthalmic clinical text and dermatology concepts. The pretraining paradigm should therefore be interpreted together with the data source and model architecture, particularly when comparing contrastive image-text alignment, masked multimodal pretraining, fusion-based encoders, and adapted LLMs. Finally, the downstream evaluations provide the strongest practical evidence of whether a model is better suited to retrieval, classification, VQA, report generation, phrase grounding, captioning, or broader clinically grounded multimodal reasoning.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M(3)AE | 2022 | CT, X-Ray, Ultrasound, MRI, text | MLM + MIM + image-text alignment | ROCO, MedICaT | ~298K | Parallel Encoders + Decoder | VQA, classification, retrieval | [GitHub](https://github.com/zhjohnchan/M3AE) |
| BiomedCLIP | 2024 | radiology images, pathology images, microscopy images, charts, text | Image-Text Aligning | PMC-15M | 15M image-text pairs | Parallel Encoders | retrieval, image classification, VQA | [Hugging Face](https://huggingface.co/microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224) |
| LLaVA-Med | 2023 | CT, X-Ray, Ultrasound, MRI, text | Image-Text Aligning + instruction tuning | PMC-15M | 660K | Adapted LLM | VQA | [GitHub](https://github.com/microsoft/LLaVA-Med) |
| MedCLIP | 2022 | X-rays, radiology reports | Image-text semantic matching | MIMIC-CXR, CheXpert | ~570K | Parallel Encoders | classification | [GitHub](https://github.com/RyanWangZf/MedCLIP) |
| Mi-Zero | 2023 | Histopathology tiles, text | Image-Text Aligning + autoregressive LLM | PubMed | 33K | Parallel Encoders | classification | [GitHub](https://github.com/mahmoodlab/MI-Zero) |
| PathAsst | 2024 | pathology images, text | Image-Text Aligning + generative instructions | PathCap, PathInstruct | 387K | Adapted LLM | retrieval, classification, instruction following, assistant tasks | [GitHub](https://github.com/superjamessyx/Generative-Foundation-AI-Assistant-for-Pathology) |
| CONCH | 2024 | Histopathology tiles, text | CoCa + iBOT | PMC-Path, EDU | 457K | Fusion Encoders | classification, retrieval | [GitHub](https://github.com/mahmoodlab/CONCH) |
| BioViL-T | 2023 | X-rays, reports | MLM + Image-Text Aligning | MIMIC-CXR | 118.8K | Parallel Encoders | classification, phrase grounding, report generation | [Hugging Face](https://huggingface.co/microsoft/BiomedVLP-BioViL-T) |
| Gloria | 2021 | X-rays, radiology reports | Image-Text Aligning | CheXpert | 191K | Parallel Encoders | retrieval, classification, segmentation | [GitHub](https://github.com/marshuang80/gloria) |
| Prov-GigaPath | 2024 | WSI, pathology reports | DINOv2, MAE, image-text alignment | N/A | 1.3B tiles from 171K WSI | Fusion Encoders + Decoder / Teacher-student | classification | [GitHub](https://github.com/prov-gigapath/prov-gigapath) |
| BiomedGPT | 2024 | MRI, X-ray, Ultrasound, CT, EKG, microscopy, endoscopy, pathology images + text | masked modeling + supervised tasks | 14 public datasets stated in the paper | ~590K images, ~183M text sentences, ~46K object-label pairs, ~271K image-text pairs | Parallel Encoders + Decoder | classification, VQA, captioning, text summarization | [GitHub](https://github.com/taokz/BiomedGPT) |
| UrFound | 2024 | Retinal images (CFP, OCT) + text | MIM | OCTCELL, EYEPACS, RFMiD | 185M | Encoder-Decoder | classification | [GitHub](https://github.com/yukkai/UrFound) |
| MONET | 2024 | Dermatology images, text | Image-Text Aligning | PMC OA | 105K | Parallel Encoders | classification, concept annotation | [GitHub](https://github.com/suinleelab/MONET) |
| EchoCLIP | 2024 | 2D video frames, caption text | Image-Text Aligning | N/A | 1M | Parallel Encoders | retrieval, classification, regression | [GitHub](https://github.com/echonet/echo_CLIP) |
| Mammo-CLIP | 2024 | mammography + report | CLIP + augmented view contrastive loss | VinDr-Mammo | 25K | Parallel Encoders | classification, localization | [GitHub](https://github.com/batmanlab/Mammo-CLIP) |
| RET-CLIP | 2024 | Fundus images + text | CLIP | N/A | 193K | Parallel Encoders | classification | [GitHub](https://github.com/sStonemason/RET-CLIP) |
| KeepFIT | 2024 | Fundus images + text | CLIP | flair, SynFundus-1M, FFA-IR, MM-Retinal | 2.2M | Parallel Encoders | classification, image captioning | [GitHub](https://github.com/lxirich/MM-Retinal) |
| PLIP | 2023 | Pathology images, text | Image-Text Aligning | OpenPath | 208K | Parallel Encoders | classification, retrieval | [GitHub](https://github.com/PathologyFoundation/plip) |
| PTUnifier | 2023 | X-rays, reports | MLM + Image-Text alignment | ROCO, MedICaT, MIMIC-CXR | ~680K | Fusion Encoders | classification, text summarization | [GitHub](https://github.com/zhjohnchan/PTUnifier) |
| MaCo | 2024 | X-rays + reports | MAE + contrastive | MIMIC-CXR | 377K | Parallel Encoders | classification, phrase grounding, segmentation, detection | [GitHub](https://github.com/openmedlab/MaCo?tab=readme-ov-file) |
| Report Refinement | 2024 | X-rays + reports | Image-Text Aligning | MIMIC-CXR | 377K | Parallel Encoders | classification, segmentation, phrase grounding | NA |
| RadFM | 2025 | X-rays, CT, MRI, PET + text | autoregressive LLM | MedMD | 16M | Adapted LLM | classification, VQA, report generation | [GitHub](https://github.com/chaoyi-wu/RadFM) |
| EyeCLIP | 2025 | Ophthalmic images + clinical text | Image-Text Aligning + image reconstruction | N/A | 2M | Parallel Encoders + Decoder | retrieval, classification, VQA | [GitHub](https://github.com/Michi-3000/EyeCLIP) |
| Endo-CLIP | 2026 | endoscopic images + diagnostic reports | CLIP + morphology-aware supervision | N/A | 874K | Parallel Encoders | detection, classification | Future release |
| RadCLIP | 2025 | X-rays, CT, MRI + text | Image-Text Alignment (CLIP) | CMB, MOS-MED, Duke-Abdomen, ISPY1, NYU fastMRI, OpenNeuro, Pi-CAI, Prostate-MRI-US-Biopsy, qDESS Knee MRI, RSNA Pneumonia, RadImageNet, Unifesp, CPTAC-PDA, MedMNIST | 1.1M 2D image-text, 52.8K 3D image-text | Parallel Encoders | classification, retrieval | [GitHub](https://github.com/luzhixiu/RadCLIP) |
| Triad | 2026 | MRI + text | MIM + image-text alignment | Triad-129K | 129K | Parallel Encoders + Decoder | classification, segmentations, registration | Future release |

---
## Vision-Language FM in Natural Images
When selecting a vision-language FM for natural images, the most important criteria are the **image-text pretraining data**, the **pretraining objective**, and the **downstream tasks used for evaluation**. In this setting, transfer performance depends strongly on both the scale and diversity of the paired image-text corpus and on whether the objective emphasizes alignment, multimodal masking, matching, generation, or grounding. These choices should therefore be interpreted jointly with the model architecture, especially when comparing parallel encoders, fusion encoders, and encoder-decoder designs. Finally, the downstream evaluations provide the most practical evidence of whether a model is primarily suited to classification, retrieval, captioning, localization, VQA, reasoning, or broader open-vocabulary interaction.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CLIP | 2021 | Natural images, text | Image-Text Aligning | Collected from internet | 400M | Parallel Encoders | classification, localization, recognition | [GitHub](https://github.com/OpenAI/CLIP) |
| ALIGN | 2021 | Natural images, text | Image-Text Aligning | N/A | 1.8B | Parallel Encoders | retrieval, classification | [Hugging Face](https://huggingface.co/docs/transformers/en/model_doc/align) |
| UDoc | 2021 | Document images | MSM + Image contrastive + Image-Text Aligning | IIT-CDIP | 1M | Fusion Encoders | understanding, classification, object detection, layout detection | NA |
| BriVL | 2022 | Natural images, text | Image-Text Aligning + MoCo | Wukong | 650M | Parallel Encoders | retrieval, classification | [GitHub](https://github.com/BAAI-WuDao/BriVL) |
| SLIP | 2022 | Natural images, text | SimCLR + CLIP | YFCC100M, Conceptual Captions | ~15M | Parallel Encoders | linear probing, classification | [GitHub](https://github.com/facebookresearch/SLIP) |
| EVE | 2024 | Natural images, text | MLM + MIM | MSCOCO, Visual Genome, SBU, CC3M, CC12M | 21M image-text pairs | Fusion Encoders + Decoder | captioning, retrieval | [GitHub](https://github.com/ssyze/EVE) |
| BLIP | 2022 | Natural images, text | MLM + Image-Text Alignment | COCO, Visual Genome, Conceptual Captions, Conceptual 12M, SBU captions, LAION | 14M | Parallel Encoders + Decoder | retrieval, captioning, VQA | [GitHub](https://github.com/salesforce/BLIP) |
| FLAVA | 2022 | Natural images, text | MIM + MLM + MMM + contrastive loss | PMD | 70M image-text pairs | Fusion Encoders | linear probe, VQA, retrieval | [Project Page](https://flava-model.github.io/) |
| X2-VLM | 2024 | Natural images, text | contrastive loss + matching loss + MLM loss + bounding box prediction | List of datasets stated in the paper | 4M | Fusion Encoders | VQA, retrieval, reasoning, grounding, captioning | [GitHub](https://github.com/zengyan-97/X2-VLM) |
| ULIP-2 | 2024 | 3D point clouds, 2D images, description text | Image-text-3D clouds alignment | Objaverse, ShapeNet | 800K point clouds, ~10M images, ~100M text descriptions | Parallel Encoders | classification, captioning | [GitHub](https://github.com/salesforce/ULIP) |

---
## 3D Vision FM in Medicine
When selecting a 3D vision FM for medicine, the most important criteria are the **volumetric pretraining data**, the **pretraining objective**, and the **downstream tasks used for evaluation**. This is especially important because transfer behavior in 3D medical imaging depends strongly on the target modality, anatomical scale, and whether the downstream task is primarily structural, predictive, or multimodal. The pretraining paradigm should therefore be interpreted together with the architecture, particularly when comparing masked modeling, contrastive learning, autoregressive generation, and hybrid objectives in encoder-only, encoder-decoder, or multimodal designs. Finally, the downstream evaluations provide the clearest practical evidence of whether a model is better suited to segmentation, classification, detection, survival prediction, registration, denoising, or other 3D clinical prediction tasks.

| Model Name | Year | Data Modalities | Pretraining Paradigm | Pretraining Datasets | Pretraining Dataset Size | Architecture | Downstream Tasks | Code |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Uni4Eye | 2022 | Multi-modal ophthalmology data | MIM | mmOphth-v1 | 95.9K | Encoder-Decoder | classification | [GitHub](https://github.com/Davidczy/Uni4Eye_pp) |
| BrainFounder | 2024 | MRI | generative autoregressive patch prediction + random masking | UNC, HCP, NIMH, Paingen placebo, Calgary preschool MRI dataset, FCD-II dataset, AOMIC-ID1000, QTAB, QTIM | 23K | Encoder-Decoder | segmentation, denoising, detection, age estimation | NA |
| Genesis Chest CT | 2019 | CT | Non-Linear Transformations + LPS + MVI | LIDC-IDRI | 534 | Encoder-Decoder | segmentation, lung nodule false-positive reduction | [GitHub](https://github.com/MrGiovanni/ModelsGenesis) |
| Cancer Imaging Biomarkers | 2024 | CT | SimCLR | DeepLesion, LUNA16, LUNG1, RADIO, HarvardRT | 11K | Image Encoder | classification, survival prediction | [GitHub](https://github.com/AIM-Harvard/foundation-cancer-image-biomarker) |
| ViTClassifier | 2024 | MRI | Cross-contrast context restoration + contrastive loss | N/A | 57.6K | Encoder-Decoder | detection, classification | [GitHub](https://github.com/MAI-Lab-West-China-Hospital/LaMIM) |
| Swin UNETR | 2022 | CT | inpainting + contrastive + rotation proxy tasks | LUNA16, TCIA Covid-19, LIDC, HNSCC Head/Neck, TCIA Colon | 5K | Encoder-Decoder | segmentation | [GitHub](https://github.com/LeonidAlekseev/Swin-UNETR) |
| Medformer | 2025 | histopathology, X-rays, microscopy, fundus, CT | invariance-based SSL | MedMNIST | 235K | Parallel Encoders | classification, regression | NA |
| MiM | 2025 | CT | MIM + contrastive loss | BTCV, TCIA | 10K | Encoder-Decoder | segmentation, classification | [GitHub](https://github.com/JiaxinZhuang/MiM) |
| RadCLIP | 2025 | X-rays, CT, MRI + text | Image-Text Alignment (CLIP) | CMB, MOS-MED, Duke-Abdomen, ISPY1, NYU fastMRI, OpenNeuro, Pi-CAI, Prostate-MRI-US-Biopsy, qDESS Knee MRI, RSNA Pneumonia, RadImageNet, Unifesp, CPTAC-PDA, MedMNIST | 1.1M 2D image-text, 52.8K 3D image-text | Parallel Encoders | classification, retrieval | [GitHub](https://github.com/luzhixiu/RadCLIP) |
| Uni4Eye++ | 2024 | Multi-modal ophthalmology data | MIM | mmOphth-v2 | 95.9K | Encoder-Decoder | classification | [GitHub](https://github.com/Davidczy/Uni4Eye_pp) |
| Triad | 2026 | MRI + text | MIM + image-text alignment | Triad-129K | 129K | Parallel Encoders + Decoder | classification, segmentations, registration | Future release |

---

## What to do next

- Go to [evaluation.md](evaluation.md) before comparing results
- Go to [design.md](design.md) if instead you want to build a foundation model from scratch

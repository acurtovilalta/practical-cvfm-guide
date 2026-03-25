# Practical Model Shortlists

This page is intentionally short.  
It is a **starting-point guide**, not an exhaustive catalog.

---

## How to read this page

Each model is listed with:
- **best for**
- **why use it**
- **watch out for**

Use this page to narrow your options to **2–4 models**, then test them in your own setup.

---

# Natural images

## CLIP
**Best for**
- zero-shot classification
- retrieval
- strong general visual representations

**Why use it**
- simple, strong, widely adopted baseline
- good default when you have image-text data or need flexible transfer

**Watch out for**
- not the best choice for dense prediction by default
- strong zero-shot performance does not guarantee best downstream segmentation

---

## BEiT
**Best for**
- representation learning
- transfer to dense prediction settings
- masked-image-modeling style pretraining baselines

**Why use it**
- useful reference point when structural transfer matters

**Watch out for**
- may be less directly practical than contrastive models for retrieval-style tasks

---

## BLIP
**Best for**
- vision-language tasks
- image-text understanding
- more interactive multimodal transfer than pure contrastive alignment

**Why use it**
- strong practical bridge between alignment and generation

**Watch out for**
- more complex than a simple CLIP-style baseline

---

## SegGPT / Painter
**Best for**
- segmentation
- dense or generative-style transfer

**Why use it**
- good starting points when pixel/region-level structure matters

**Watch out for**
- not the default choice for lightweight classification pipelines

---

# Medicine

## BiomedCLIP
**Best for**
- biomedical image-text alignment
- retrieval
- classification transfer
- general medical VLM baseline

**Why use it**
- practical default when you want one strong biomedical multimodal baseline

**Watch out for**
- strong alignment does not automatically imply best report generation or dense medical transfer

---

## RETFound
**Best for**
- ophthalmology
- retinal image transfer
- predictive medical imaging tasks

**Why use it**
- strong domain-specific starting point for eye-related downstream tasks

**Watch out for**
- domain strength may not transfer equally well outside ophthalmology

---

## UNI / CONCH / Virchow
**Best for**
- pathology
- slide or patch representation learning
- retrieval and classification transfer in digital pathology

**Why use it**
- strong pathology-oriented encoders with practical relevance

**Watch out for**
- choose based on your pathology task; none should be treated as a universal winner without task-specific validation

---

## PTUnifier
**Best for**
- multimodal medical understanding
- settings that need more than simple image-text alignment

**Why use it**
- useful hybrid medical VLM baseline

**Watch out for**
- more complex pipeline and evaluation than a simple contrastive model

---

## LLaVA-Med / PathAsst
**Best for**
- reasoning-style multimodal interaction
- VQA
- report-style outputs

**Why use it**
- useful when generation matters, not only retrieval or classification

**Watch out for**
- generated outputs can look convincing even when reliability is limited
- evaluation should go beyond text quality alone

---

# Remote sensing

## RemoteCLIP
**Best for**
- remote sensing image-text alignment
- retrieval
- general remote sensing VLM baseline

**Why use it**
- one of the most practical default starting points for remote sensing multimodal work

**Watch out for**
- not all remote sensing tasks benefit equally from image-text alignment alone

---

## SatViT
**Best for**
- remote sensing representation learning
- classification-oriented transfer

**Why use it**
- practical encoder baseline in remote sensing

**Watch out for**
- may be less suitable than dense or domain-specialized models for structure-heavy tasks

---

## RingMo
**Best for**
- remote sensing pretraining
- broad transfer across remote sensing tasks

**Why use it**
- useful domain-specific starting point

**Watch out for**
- compare carefully depending on sensor type and downstream task family

---

## SpectralGPT
**Best for**
- settings where spectral structure matters
- multispectral-oriented remote sensing transfer

**Why use it**
- useful when spectral cues are central to the task

**Watch out for**
- not always the simplest starting point if your task is purely RGB-based

---

## SkySense / SkySense++
**Best for**
- practical remote sensing experimentation
- broad downstream transfer exploration

**Why use it**
- good remote sensing starting points depending on your task setup

**Watch out for**
- validate across datasets; remote sensing benchmarks are often heterogeneous

---

# Simple starter packs

## If you need the fastest shortlist possible

### Natural images
- CLIP
- BEiT
- BLIP

### Medicine
- BiomedCLIP
- RETFound
- UNI or CONCH
- LLaVA-Med or PTUnifier

### Remote sensing
- RemoteCLIP
- RingMo
- SatViT
- SpectralGPT

---

# Practical notes

## Start with 2–4 models, not 10
A good benchmark is:
- one strong contrastive baseline
- one generative or hybrid baseline
- one domain-specific model
- one lighter or simpler baseline if compute is limited

## Do not compare models blindly
Before claiming one model is better, check:
- same downstream task
- same tuning protocol
- same data split
- same evaluation metric
- same amount of supervision

For that, use [evaluation.md](evaluation.md).
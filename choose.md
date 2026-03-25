# Choose a Foundation Model

Use this page if you want to **select an existing foundation model** for your problem.

The goal is simple:

> **Given my data and downstream task, which FM family and which starting models should I try first?**

---

## 1. What data do you have?

### A. Single-modality 2D images
Examples: natural images, pathology patches, fundus images, satellite images

Go to: [2. Single-modality 2D images](#2-single-modality-2d-images)

### B. Image + text
Examples: image-caption pairs, radiology image-report pairs, remote sensing image-text pairs

Go to: [3. Image + text](#3-image--text)

### C. 3D data
Examples: CT, MRI, volumetric imaging, spatiotemporal cubes

Go to: [4. 3D data](#4-3d-data)

---

## 2. Single-modality 2D images

### If your task is classification or recognition
**Best starting models**
- **CLIP-based visual encoders**
- **BEiT**
- **domain-specific encoders** when available

**Use these when**
- you want strong transfer for recognition tasks
- you want a practical and relatively simple starting point

---

### If your task is segmentation or dense prediction
**Best starting models**
- **BEiT**
- **SegGPT**
- **Painter**
- **domain-specific dense-transfer models** when available

**Use these when**
- structure and spatial detail matter
- the downstream task is pixel- or region-level

---

## 3. Image + text

### If the modality gap is moderate
Examples: natural image + caption, image + short text description

**Best starting models**
- **CLIP**
- **ALIGN**
- **BLIP**

**Use these when**
- your main task is classification, retrieval, or general multimodal alignment
- you want a scalable and practical baseline

---

### If the modality gap is high or the text is specialized
Examples: radiology image + report, pathology slide + text, remote sensing image + technical text

**Best starting models**
- **BiomedCLIP**
- **PTUnifier**
- **LLaVA-Med**
- **PathAsst**
- **RemoteCLIP**

**Use these when**
- the text is specialized, technical, or clinically grounded
- you need stronger cross-modal interaction
- your task includes reasoning, VQA, or report-style outputs

---

## 4. 3D data

### If your task is classification or prediction
**Best starting points**
- **3D encoder-based models**
- **domain-specific 3D FMs** when available

**Use these when**
- the task is predictive
- you want a lighter starting point

---

### If your task is segmentation or structure-heavy transfer
**Best starting points**
- **3D encoder-decoder models**
- **3D generative or hybrid FMs** when available

**Use these when**
- volumetric structure matters strongly
- the downstream task is structure-aware

---

## 5. Domain shortcuts

### Natural images
Start with:
- **CLIP**
- **BEiT**
- **BLIP**

Best when:
- you want broad transfer
- you need zero-shot or retrieval
- you do not have strong domain-specific pretraining alternatives

---

### Medicine
Start with:
- **BiomedCLIP** for image-text alignment
- **RETFound** for ophthalmology
- **UNI / CONCH / Virchow** for pathology
- **LLaVA-Med / PathAsst / PTUnifier** for reasoning-style multimodal tasks

Best when:
- labels are scarce
- the terminology is specialized
- the target setting is clinical or biomedical

---

### Remote sensing
Start with:
- **RemoteCLIP**
- **SatViT**
- **RingMo**
- **SpectralGPT**
- **SkySense / SkySense++**

Best when:
- spectral, sensor, viewpoint, or resolution differences matter
- you work with multispectral, SAR, or geospatial imagery

---

## 6. If you are unsure, use this default

- **classification / retrieval** → start with **contrastive encoder-based models**
- **segmentation / dense prediction** → start with **dense-transfer or encoder-decoder models**
- **reasoning / report generation / VQA** → start with **fusion or LLM-based multimodal models**
- **medicine / remote sensing** → prefer **domain-specific models** over generic natural-image models

---

## 7. What to do next

- Go to [models.md](models.md) for short practical model summaries
- Go to [evaluation.md](evaluation.md) before comparing results
- Go to [design.md](design.md) if instead you want to **build a foundation model from scratch**
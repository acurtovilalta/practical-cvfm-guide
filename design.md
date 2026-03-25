# Design a Foundation Model

Use this page if you want to **design and implement a foundation model from scratch**.

The goal is simple:

> **Given my data and downstream task, what kind of FM should I build?**

This page does **not** recommend specific existing models.  
It recommends **design choices**.

---

## 1. Start from your data

### A. Single-modality 2D images
Examples: natural images, pathology patches, fundus images, satellite images

Go to:
- [2. Design for single-modality 2D images](#2-design-for-single-modality-2d-images)

### B. Image + text
Examples: image-caption pairs, radiology image-report pairs, remote sensing image-text pairs

Go to:
- [3. Design for image--text data](#3-design-for-image--text-data)

### C. 3D data
Examples: CT, MRI, volumetric imaging, spatiotemporal cubes

Go to:
- [4. Design for 3d data](#4-design-for-3d-data)

---

## 2. Design for single-modality 2D images

### If your task is classification or recognition
**Recommended design**
- **image encoder** or **teacher-student encoder**
- **contrastive**, **self-distillation**, or other **discriminative pretraining**

**Why**
- usually the strongest default for recognition-style transfer
- simpler and lighter than encoder-decoder setups
- effective when the goal is robust representation learning

---

### If your task is segmentation or dense prediction
**Recommended design**
- **encoder-decoder**
- **masked image modeling** or **hybrid pretraining**

**Why**
- better suited to structural understanding
- more appropriate when dense spatial transfer matters

---

## 3. Design for image + text data

### If the modality gap is moderate
Examples: natural image + caption, image + short text description

**Recommended design**
- **parallel encoders** or a **unified encoder**
- **contrastive** or **generative pretraining**

**Why**
- simpler and more scalable
- strong default for classification and retrieval

---

### If the modality gap is high or modality-specific cues matter
Examples: radiology image + report, pathology slide + text, remote sensing image + technical text

**Recommended design**
- **parallel encoders** or **fusion-based architectures**
- **hybrid** or **generative pretraining**
- **LLM adaptation** when reasoning or long-form generation is important

**Why**
- better cross-modal interaction
- more suitable when the text is highly specialized
- more appropriate for reasoning, report generation, and VQA

---

## 4. Design for 3D data

### If your task is classification or predictive transfer
**Recommended design**
- **3D image encoder**
- **contrastive** or **discriminative pretraining**

**Why**
- lighter and often sufficient for predictive tasks
- practical when dense structure modeling is not the main requirement

---

### If your task is segmentation or structure-heavy transfer
**Recommended design**
- **3D encoder-decoder**
- **generative** or **hybrid pretraining**

**Why**
- better captures volumetric structure
- better suited to structure-aware downstream tasks

---

## 5. Domain-specific design rules

### Natural images
Prefer:
- general-purpose pretraining
- scalable encoder-based designs
- contrastive or masked pretraining depending on the target task

Use when:
- you want broad transfer
- no stronger domain-specific alternative exists

---

### Medicine
Prefer:
- **domain-relevant pretraining data**
- multimodal designs when reports or text are important
- stronger alignment between architecture and clinical task type

Use when:
- labels are scarce
- the terminology is specialized
- deployment is domain-sensitive

Important:
- do not assume that natural-image design choices transfer directly
- stronger domain match can matter more than scale alone

---

### Remote sensing
Prefer:
- **remote-sensing-specific pretraining data**
- architectures that respect spectral, spatial, or sensor-specific structure
- multimodal designs when language grounding is needed

Use when:
- spectra, viewpoint, sensor shift, or temporal variation matter

Important:
- remote sensing often requires more domain-aware design than natural-image settings

---

## 6. Simple design rules

If you are unsure, use these defaults:

- **classification / retrieval** → build **encoder-based models**
- **segmentation / dense prediction** → build **encoder-decoder or hybrid models**
- **reasoning / report generation / VQA** → build **fusion or LLM-adapted multimodal models**
- **medicine / remote sensing** → prioritize **domain-specific pretraining and domain-aware design**

---

## 7. Before implementation

Before building a model, define clearly:

- your **input modality**
- your **main downstream objective**
- whether the task is **predictive**, **dense**, **retrieval-based**, or **generative**
- whether the domain requires **specialized pretraining**
- how you will **evaluate and report** results

Then go to [evaluation.md](evaluation.md).

---

## 8. What to do next

- Go to [evaluation.md](evaluation.md) for reporting and comparison guidelines
- Go to [choose.md](choose.md) if you want to **use an existing FM instead of building one**
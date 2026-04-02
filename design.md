# Design a Foundation Model

![Design guideline overview](figures/design_guidelines_hor.png)

The goal is simple:

> **Given my data and downstream task, which architecture and learning paradigm fits best my FM?**

## How to use this page

You should first identify **what data you will pretrain on**, and then decide **what downstream behavior you want the model to support**.

The figure at the top is a quick decision map: start from your **pretraining data type**, then pick the main **downstream objective** (and, for multi-modal data, how heterogeneous the modalities are) to arrive at a sensible default **architecture** and **learning paradigm**. The sections below expand each branch with more detail.

#### (1) Answer the following question:
Which type of data do you have for training?
- [1A. Single imaging modality](#1a-single-imaging-modality)
- [1B. Multiple imaging modalities](#1b-multiple-imaging-modalities)
- [1C. Image + text](#1c-image--text)
- [1D. 3D volumetric data](#1d-3d-volumetric-data)

#### (2) Read general practical rules:
- [General Practical Rules](#general-practical-rules)

#### (3) Make sure you evaluate your new FM correctly:
- [Evaluation of Foundation Models](evaluation.md)

---

## 1A. Single imaging modality

**Training data type:** one imaging modality only  
Choose architecture and learning paradigm by target downstream behaviour.

### A. If your target task is classification or recognition
**Architecture**
- Use an **image encoder** as the default design.
- A **teacher-student encoder** is also a strong choice when you want robust transferable representations.
- Use a **ViT-like backbone** by default; use lighter hierarchical transformers or CNNs when efficiency matters.

**Optimization**
- Prefer **contrastive learning** or **self-distillation**.
- These objectives are the best fit when you want **discriminative transfer** and scalable feature learning.

**Design logic**
- Keep the model simple and visual-only.
- This should remain the **baseline** for purely visual tasks.

### B. If your target task is segmentation or dense prediction
**Architecture**
- Prefer an **encoder-decoder** design.

**Optimization**
- Prefer **generative masked modeling**.
- Use a **hybrid objective** when one model must support both dense and recognition-style tasks.

**Design logic**
- Dense prediction benefits more from **structural understanding** than from purely discriminative embeddings.

[Back to top](#design-a-foundation-model)

---

## 1B. Multiple imaging modalities

**Training data type:** multiple imaging modalities  
Design your FM depending on target downstream task and modality heterogeneity.

### A. If the modalities are moderately different and your target task is broad transfer, classification, or recognition
**Architecture**
- Start with a **unified encoder**.

**Optimization**
- Use **contrastive** or **generative** pretraining.
- Add lightweight alignment objectives if you want a shared embedding space.

**Design logic**
- Unified encoders are **simpler**, **more scalable**, and easier to optimize.

### B. If the modalities are strongly different and your target task depends on preserving modality-specific cues
**Architecture**
- Use **parallel encoders**, **fusion encoders**, or **modality-specific branches**.
- Delay fusion when modality-specific structure is important.

**Optimization**
- Prefer **generative** or **hybrid** learning.
- Keep **modality-specific reconstruction/alignment signals** instead of forcing early parameter sharing.

**Design logic**
- When modality gaps are large, the main issue is not just combining modalities, but **preserving useful modality-specific structure**.

### Practical interpretation
- Use **unified designs** when scalability and simplicity matter most.
- Use **branched or fusion-based designs** when the downstream task depends on information that would be lost by over-sharing parameters.

[Back to top](#design-a-foundation-model)

---

## 1C. Image + text

**Training data type:** images paired with text  
Choose architecture and learning paradigm by target downstream behaviour.

### A. If your target task is classification or retrieval
**Architecture**
- Use **parallel image and text encoders**.
- Project both modalities into a **shared embedding space**.

**Optimization**
- Use **image-text contrastive learning** as the default objective.

**Design logic**
- This is the standard recipe for representation learning, alignment, and retrieval.

### B. If your target task is reasoning, report generation, or VQA
**Architecture**
- Use a **fusion encoder**, **encoder-decoder**, or **visual encoder + adapted LLM** design.

**Optimization**
- Prefer **hybrid** or **generative** learning.
- Add objectives such as **MLM, MIM, matching, or localization** when richer cross-modal behavior is needed.

**Design logic**
- These tasks require stronger cross-modal interaction than a simple shared embedding space.

### Practical interpretation
- Add language only when language changes the task itself:
  - retrieval
  - report generation
  - reasoning
  - grounded question answering
- If the target task is still purely visual, a VLM is often unnecessary overhead.

[Back to top](#design-a-foundation-model)

---

## 1D. 3D volumetric data

**Training data type:** 3D volumetric inputs  
Choose architecture and learning paradigm by target downstream behaviour.

### A. If your target task is classification or predictive modeling
**Architecture**
- Use a **3D image encoder**.

**Optimization**
- Prefer **contrastive learning** when the goal is predictive transfer and efficient discriminative features.

**Design logic**
- Pure 3D encoders are a good fit for predictive tasks when full reconstruction is unnecessary.

### B. If your target task is segmentation or another structure-heavy task
**Architecture**
- Prefer a **3D encoder-decoder**.
- Typical implementations include **3D U-Net**, **3D Swin-based**, or **3D ViT-like** models.

**Optimization**
- Prefer **generative** or **hybrid** learning.
- Use reconstruction-centered objectives such as:
  - masked volume modeling
  - autoregressive patch prediction
  - reconstruction with auxiliary proxy tasks

**Design logic**
- 3D tasks depend heavily on volumetric structure, so reconstruction-centered pretraining is usually the strongest design pattern.

### Practical interpretation
- 3D regimes usually have **smaller datasets** and **higher memory cost**.
- In this setting, **structure-aware pretraining** is often more important than simply scaling model size.

[Back to top](#design-a-foundation-model) 

---

## General Practical Rules

### Rule 1 — Match the model to the task interface
Choose the FM design that matches the downstream task, not the most complex one.

### Rule 2 — Choose the objective for the transfer you want
- **Contrastive / self-distillation** -> best for discrimination, alignment, and scalable transfer
- **Generative masked modeling** -> best for structure, reconstruction, segmentation, and volumetric reasoning
- **Hybrid** -> best when one model must support heterogeneous downstream tasks

### Rule 3 — Respect modality heterogeneity
If modalities are highly heterogeneous, preserving modality-specific structure is often better than enforcing early sharing.

### Rule 4 — Add language only when it is functionally necessary
Do not introduce text encoders or LLM components unless the target downstream task truly requires cross-modal retrieval, reasoning, generation, or grounding.

### Rule 5 — Scale is domain-dependent
Larger datasets help, but not equally in every regime. In many medical and 3D settings, **better pretraining structure** matters more than raw scale.

### Rule 6 — Complexity has a systems cost
Hybrid losses, fusion modules, and LLM-based designs expand capability, but they also increase:
- optimization difficulty
- memory use
- latency
- deployment complexity

### Final design heuristic
A good FM is the one that aligns:
1. **training data type**
2. **target downstream behaviour**
3. **architecture**
4. **optimization objective**
5. **deployment constraints**

[Back to top](#design-a-foundation-model)


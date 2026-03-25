# Evaluation and Reporting

This page is a practical guide for evaluating vision foundation models fairly.

The goal is not to build a giant leaderboard.  
The goal is to avoid weak or unfair comparisons.

---

## 1. Minimum downstream coverage

A model should not be presented as broadly useful if it is tested on only one narrow setting.

### For single-modality image FMs
Minimum good practice:
- at least one **classification / recognition** task
- at least one **segmentation / dense prediction** task when structural transfer is a claim

### For vision-language FMs
Minimum good practice:
- at least one **classification or retrieval** task
- at least one more interaction-heavy task if broader multimodal usefulness is claimed  
  (for example: VQA, report generation, reasoning-oriented task)

### For 3D FMs
Minimum good practice:
- at least one **predictive** task
- at least one **structure-heavy** task if volumetric understanding is a claim

---

## 2. Recommended metrics

Use task-appropriate metrics and state them clearly.

### Classification / recognition
Preferred:
- Accuracy
- AUC when class imbalance matters
- F1 when relevant

### Segmentation / dense prediction
Preferred:
- Dice
- IoU / mIoU

### Retrieval
Preferred:
- Recall@K

### Detection
Preferred:
- mAP

### VQA
Preferred:
- VQA accuracy

### Report generation / long-form generation
Preferred:
- generation metric(s)
- plus task-relevant expert or application-level evaluation when possible

---

## 3. Minimal reporting checklist

Use this checklist in every experiment section.

### Data and setup
- [ ] Dataset name is stated clearly
- [ ] Train / validation / test split is stated clearly
- [ ] External or extra pretraining data is disclosed
- [ ] Image resolution / preprocessing is stated
- [ ] Number of samples or shots is stated when relevant

### Adaptation protocol
- [ ] Zero-shot / linear probe / finetuning is stated clearly
- [ ] Frozen vs trainable encoder is stated clearly
- [ ] Prompting, adapters, LoRA, or instruction tuning is stated if used
- [ ] Model size or backbone variant is stated

### Evaluation
- [ ] Main metric is stated clearly
- [ ] Higher-is-better / lower-is-better is unambiguous
- [ ] Mean, standard deviation, or repeated-run variability is reported when possible
- [ ] Baselines are evaluated under comparable conditions

### Practical transparency
- [ ] Code or implementation source is stated
- [ ] Open weights availability is stated
- [ ] Compute setting is stated when relevant
- [ ] Main limitations are acknowledged

---

## 4. Common unfair comparisons

Avoid these.

### Zero-shot vs finetuned
Do not compare a zero-shot result against a fully finetuned result as if they were the same evaluation setting.

### Different datasets or split definitions
Do not compare results from different split protocols without stating it explicitly.

### Different metrics
Accuracy, AUC, Dice, mIoU, Recall@K, and generation metrics are not interchangeable.

### Different supervision levels
A few-shot setup is not directly comparable to a full-supervision setup.

### Different input resolutions or preprocessing
Resolution changes can strongly affect performance.

### Generic vs domain-specific pretraining
A domain-specific model may outperform a general model simply because the pretraining domain is much closer to the downstream task. That is not a trivial comparison and should be discussed explicitly.

---

## 5. Practical interpretation rules

### Rule 1
Strong retrieval does not automatically mean strong dense prediction.

### Rule 2
Strong zero-shot performance does not automatically mean strong finetuned transfer.

### Rule 3
Generated text quality does not automatically mean factual reliability.

### Rule 4
In medicine and remote sensing, domain match often matters as much as raw model scale.

---

## 6. Minimal evaluation template

You can reuse this structure in papers or repositories.

### Task
State:
- task family
- dataset
- supervision level

### Model setup
State:
- model name
- backbone / variant
- pretraining family
- adaptation strategy

### Evaluation
State:
- metric
- split
- number of runs if applicable

### Interpretation
State:
- what the result supports
- what it does **not** support

---

## 7. Bottom line

A useful comparison should answer:

- Was the setup comparable?
- Was the metric appropriate?
- Was the adaptation protocol stated clearly?
- Does the result really support the claim being made?

If not, the comparison is weak, even if the number looks good.
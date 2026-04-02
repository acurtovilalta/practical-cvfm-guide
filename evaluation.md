# Evaluation and Reporting

![Evaluation protocol overview](figures/evaluation_protocol.png)

This page is a practical guide for evaluating vision foundation models fairly. The goal is not to build a giant leaderboard. The goal is to avoid weak or unfair comparisons. The figure above summarizes the recommended evaluation protocol: (1) ensure **minimum downstream coverage** appropriate to your model type, (2) use **task-appropriate metrics** for each benchmark family, and (3) follow a compact **reporting checklist** so results are comparable and reproducible.

---

## 1. Conditions for valid comparison

Comparisons are only technically meaningful when the evaluation protocol is aligned across models.

### Adaptation setting must match
Zero-shot, linear probing, parameter-efficient tuning, and full fine-tuning represent different operating regimes. Results from these regimes should not be compared as if they measure the same capability.

### Data protocol must match
Dataset identity, split definition, and any re-splitting procedure must be consistent across compared methods. If evaluation is performed on different cohorts, subsets, or split rules, the comparison should be treated as non-equivalent.

### Supervision level must match
Few-shot, semi-supervised, and fully supervised settings encode different amounts of downstream information. Reported gains are not interpretable unless the supervision budget is comparable.

### Metric definition must match
Accuracy, AUROC, AUPRC, Dice, mIoU, Recall@K, and text-generation metrics quantify different failure modes and are not interchangeable. Even within the same metric family, thresholding, averaging strategy, and class-handling choices should be stated explicitly.

### Input pipeline must match
Input resolution, preprocessing, augmentation, and crop policy can materially affect performance. A comparison is weakened if these factors differ and are not disclosed.

### Pretraining domain must be discussed
A domain-specific model may benefit from stronger alignment between pretraining and downstream data. That advantage is scientifically relevant, but it should not be presented as a purely architectural gain without discussing domain match.

---

## 2. Interpretation principles

Reported improvements should be interpreted relative to the task family being measured, not as evidence of universal model quality.

### Transfer is task-dependent
Strong performance on retrieval or recognition does not imply equally strong performance on dense prediction, localization, or structure-sensitive tasks. Different downstream families probe different representational properties.

### Adaptation performance is regime-dependent
Strong zero-shot behavior does not guarantee strong fine-tuned transfer, and vice versa. These settings reward different combinations of representation quality, alignment, and optimization stability.

### Generative quality is not sufficient evidence of reliability
Fluent text generation or high lexical-overlap scores do not establish factual correctness, calibration, or usefulness. Generation results should therefore be interpreted together with domain-relevant reliability checks when possible.

### Domain alignment can be as important as scale
In fields such as medicine and remote sensing, pretraining data composition often influences downstream performance as strongly as parameter count or backbone size. Interpretation should therefore separate the effect of scale from the effect of domain match.

---

## 3. Minimal standard for claims

A result supports a scientific claim only if four conditions are satisfied:

- the compared systems were evaluated under genuinely comparable protocols
- the selected metric is appropriate for the target task
- the adaptation setting and reporting details are stated unambiguously
- the empirical result matches the scope of the claim being made

If any of these conditions is not met, the comparison may still be descriptive, but it should not be treated as strong evidence.

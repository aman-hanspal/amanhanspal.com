---
title: "Verifying Open-Vocabulary Detections for Video Search"
collection: publications
category: inprep
permalink: /publication/2026-verifying-open-vocabulary-detections
excerpt: 'Compares a LoRA-tuned verifier trained on Apple Silicon with MLX against a training-free contrastive check for catching lookalike false positives. **In preparation.**'
date: 2026-12-01
venue: 'Manuscript in preparation'
citation: '<b>Aman Hanspal</b>, Gargi Phadke. "Verifying Open-Vocabulary Detections for Video Search." In preparation, 2026.'
---

**Authors:** **Aman Hanspal**, Gargi Phadke
**Status:** manuscript in preparation

Open-vocabulary detectors often fire on objects that only look like what you asked for. This work compares two ways to catch those false positives:

* a small verifier fine-tuned with **LoRA on Apple Silicon using MLX**, and
* a **training-free contrastive check** against lookalike classes.

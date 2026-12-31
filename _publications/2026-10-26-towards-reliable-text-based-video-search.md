---
title: "Towards Reliable Text-Based Video Search: Evaluating Open-Vocabulary Detectors and VLM Verification"
collection: publications
category: manuscripts
permalink: /publication/2026-towards-reliable-text-based-video-search
excerpt: 'Benchmarks YOLO-World v2 and frame-sampling strategies on OVT-B for text-based video search, and tests Qwen3-VL as a verifier to cut false positives. **Under review.**'
date: 2026-10-26
venue: 'Journal of Big Data (Springer), under review'
codeurl: 'https://github.com/aman-hanspal/towards-reliable-text-based-video-search'
citation: '<b>Aman Hanspal</b>, Gargi Phadke, Aditi Chhabria. "Towards Reliable Text-Based Video Search: Evaluating Open-Vocabulary Detectors and VLM Verification." Submitted to <i>Journal of Big Data</i>, 2026.'
---

**Authors:** **Aman Hanspal**, Gargi Phadke, Aditi Chhabria
**Status:** submitted to the *Journal of Big Data* (Springer) in October 2026, under editorial review

Text-based video search lets you type what you're looking for ("a red car", "a person with a dog") and get back the moments where it appears. Open-vocabulary detectors make this possible without training a model for each object, but how reliable are they?

This paper benchmarks **YOLO-World v2** and several frame-sampling strategies on **OVT-B** (1,972 videos), measuring retrieval quality, latency and compute. It then tests **Qwen3-VL** as a verifier that double-checks detections to cut false positives.

Everything is reproducible on a 4 GB laptop GPU, with frozen test sets and results. The work grew out of [VisionQuery](/portfolio/visionquery/), my open-source video search system.

**Links:** [Code on GitHub](https://github.com/aman-hanspal/towards-reliable-text-based-video-search) · [Code on Zenodo](https://zenodo.org/records/23598400)

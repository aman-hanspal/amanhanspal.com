---
title: "VisionQuery"
excerpt: "<b>Open source · 2026 · basis of my first paper</b><br/>Natural-language search over video with open-vocabulary detection: type what you're looking for and get timestamps, with no retraining."
collection: portfolio
permalink: /portfolio/visionquery/
---

*Open source · 2026 · basis of my first paper*

**Natural-language search over video with open-vocabulary detection: type what you're looking for and get timestamps, with no retraining.**

VisionQuery searches live webcam feeds and uploaded videos with plain-language prompts, without manual tagging or training a new model for each object. It started as a course project in Dr. Arjun Jain's AI Masterclass and led directly to [my research](/publication/2026-towards-reliable-text-based-video-search) on how reliable these models are for video search.

## What it does

* Frame sampling plus a YOLO-World v2 inference pipeline for classes chosen at query time.
* Upload, query and timestamp APIs, with a Next.js front end.
* Hardened with 44 backend tests and 10 frontend tests, and verified on real RTX 3050 inference.

## Stack

Python, FastAPI, YOLO-World, Next.js, React

## Links

[GitHub](https://github.com/aman-hanspal/VisionQuery)

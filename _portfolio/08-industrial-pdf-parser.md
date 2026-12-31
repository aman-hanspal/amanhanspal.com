---
title: "Industrial PDF Parser"
excerpt: "<b>Document AI via Aeos Labs · 2025</b><br/>Turns scanned, digital and mixed product catalogues into structured product JSON for search, RAG and analytics."
collection: portfolio
permalink: /portfolio/industrial-pdf-parser/
---

*Document AI via Aeos Labs · 2025*

**Turns scanned, digital and mixed product catalogues into structured product JSON for search, RAG and analytics.**

Industrial catalogues mix text, tables, images and scans. This pipeline reads them and outputs structured products: names, descriptions, specifications, features, applications, images and page mappings.

## What it does

* Detects page type and text density, then extracts and renders with PyMuPDF.
* Vision OCR and semantic extraction with Qwen3-VL, chosen after benchmarking Gemini 2.5 Flash, Reducto and GLM-4.6V on OCR quality, image accuracy, stability and cost.
* Python validation and JSON assembly, stored in Supabase.
* Async Celery workers on Redis, with retries and API rate limiting.

## Stack

Python, PyMuPDF, Qwen3-VL, Celery, Redis, Supabase

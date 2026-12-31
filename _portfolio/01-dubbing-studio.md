---
title: "Dubbing Studio"
excerpt: "<b>Personal product · beta · Dec 2026</b><br/>Re-dubs any chosen speaker into 12 Indian languages, in their own cloned voice, with lip-synced mouth movements."
collection: portfolio
permalink: /portfolio/dubbing-studio/
---

*Personal product · beta · Dec 2026*

**Re-dubs any chosen speaker into 12 Indian languages, in their own cloned voice, with lip-synced mouth movements.**

Dubbing Studio takes a video (an upload or a YouTube, Instagram, TikTok or Facebook link) and dubs one chosen person in it. That person speaks a new language in their own voice, and their lips move to match. It works across English and 12 Indian languages: Hindi, Punjabi, Tamil, Telugu, Marathi, Bengali, Gujarati, Kannada, Malayalam, Urdu, Odia and Assamese.

## What it does

* Trim intros, ads and outros before anything paid runs.
* Editable transcript with speaker labels.
* Face detection that groups faces into people and matches each person to a speaker.
* Voice cloning per speaker, or a native Indian voice.
* A translated script for the whole video, in native script with a romanized line.
* Per-line timing fit, flagged as fits, sped up, shortened or too long.
* Dub the full video or only selected lines, with the credit cost shown first.

## How it’s built

* Lip-sync with Sync (lipsync-2, lipsync-2-pro, sync-3).
* Transcripts, voice cloning and speech with ElevenLabs.
* Translation with Gemini through OpenRouter.
* FastAPI backend and workers on Modal; Next.js frontend on Vercel; Postgres on Neon plus S3.

## Stack

Sync, ElevenLabs, Gemini, FastAPI, Modal, Next.js, Postgres, S3

## Links

[Website](https://dubbing-studio-website.vercel.app/) · [Demo: Punjabi full dub](https://dubbing-studio-website.vercel.app/demos/punjabi-full-dub.mp4) · [Demo: Marathi vs original](https://dubbing-studio-website.vercel.app/demos/marathi-vs-original.mp4) · [Demo: English podcast in Hindi and Punjabi](https://dubbing-studio-website.vercel.app/demos/podcast-english.mp4)

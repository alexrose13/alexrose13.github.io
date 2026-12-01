---
title: "Open System One Models"
collection: publications
category: projects
permalink: /publication/open-system-one-models
status: "Open-weight language models for organizational text"
---

Exploration, exploitation, and organizational ambidexterity are foundational concepts in organization design research, but they are difficult to measure. Studies have relied on human coding or keyword dictionaries, which scale poorly and capture these constructs coarsely. This project post-trains small open-weight language models (Gemma, Qwen) as System One Decision Models that apply a fixed codebook to organizational text. LoRA adapters and classification heads constrain each model to the codebook's labels, limiting hallucination and making outputs repeatable. The models score exploration and exploitation separately (binary, four-level ordinal, or 0 to 100), each with calibrated probabilities. The aim is coding that is more reliable than human coders and, because training runs on a single consumer GPU, within reach of any research team.

---
name: Town SEO audit pipeline
description: 5-stage automated pipeline using Overpass API + Claude agents to find restaurant websites worth reworking in any given town
type: project
---

Pipeline built first for Manly NSW (128 venues). 5 stages:
1. Discover venues via Overpass API (OpenStreetMap)
2. Score each venue's website (fan-out agents)
3. Verify weak scores (33% false-negative rate in first pass)
4. Rework-fit scoring (material_score, has_photography, execution_score, fit_score)
5. Output .xlsx + markdown hit-lists

**Why:** Manual discovery via Google Maps failed (DOM virtualisation, lazy-load issues). Overpass is free, complete, automatable.

**How to apply:** Reference implementation was at /Users/moranp/code/josh/manly-seo/ but is not accessible from this machine. Need to rebuild the skill from the handoff doc specifications. Key gotcha: use /usr/bin/python3 for openpyxl (system pip broken).

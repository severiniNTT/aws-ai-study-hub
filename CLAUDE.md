# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **single-file static website** — an AWS AI Practitioner (AIF-C01) study hub styled after Railway.app's dark aesthetic. There is no build step, no framework, no dependencies beyond a Google Fonts CDN link.

- `index.html` — the entire site (HTML + CSS + JS, ~1800 lines, self-contained)
- `Riassunto-AWS-AI-Practitioner.docx` — source study notes (Italian)
- `riassunto-esami.docx` — additional exam notes (Italian)

## Deployment

Deployed on Vercel as a static site via the Vercel CLI:

```bash
cd "Proposal Generation App"
vercel        # first deploy / preview
vercel --prod # production deploy
```

No `vercel.json` config is needed — Vercel auto-detects a static site from `index.html`.

## Architecture

Everything lives in `index.html` in this order:

1. `<head>` — meta, Google Fonts (Inter), all CSS in one `<style>` block
2. `<nav>` — sticky header
3. `.toc` — floating dot navigation sidebar (right side)
4. Sections in order: `#hero` → `#fundamentals` → `#genai` → `#services` → `#sagemaker` → `#responsible` → `#security` → `#workflow`
5. `<footer>` — 4-column layout with internal anchor links and external AWS links
6. `<script>` — vanilla JS only: accordion toggle (`toggleAcc`), floating TOC active state, progress bar animation via IntersectionObserver

## Section IDs (anchor map)

| ID | Content |
|---|---|
| `#hero` | Landing hero |
| `#fundamentals` | Domain 1 — AI/ML Fundamentals (20%) |
| `#genai` | Domain 2 — Generative AI & Prompt Engineering (24%) |
| `#services` | Domain 3 — AWS AI Services: Bedrock at top |
| `#amazon-q` | Amazon Q sub-section (within `#services`) |
| `#managed-ai-apis` | Managed AI APIs table (within `#services`) |
| `#comprehend` | Comprehend table row |
| `#rekognition` | Rekognition table row |
| `#textract` | Textract table row |
| `#sagemaker` | Domain 3 cont. — SageMaker deep dive |
| `#responsible` | Domain 4 — Responsible AI (14%) |
| `#security` | Domain 5 — Security & Governance (14%) |
| `#workflow` | Exam strategy section |
| `#studyplan` | 4-week study plan (within `#workflow`) |
| `#cheatsheet` | Service decision cheat sheet table (within `#workflow`) |

## Design tokens (CSS variables)

```
--bg: #0B0D14        dark background
--purple: #7C3AED    primary accent
--cyan: #06B6D4      secondary accent
--green: #10B981     tertiary accent
--amber: #F59E0B     warning/highlight
--text: #F1F5F9      primary text
--text-muted: #94A3B8
```

## Footer link rules

All internal footer links must point to an existing `id` in `index.html`. When adding new content that needs to be linked from the footer, always add an `id` attribute to the target element first.

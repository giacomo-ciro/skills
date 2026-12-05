---
name: read-paper
description: Fetch a research paper (preferring LaTeX source when available), read it thoroughly, extract key figures, and write a structured summary in `<paper-slug>/summary.md`. Use when asked to read, summarize, or break down a paper from a title, arXiv link, PDF, or project page.
---

# Read Paper

Fetch the requested paper, read it in full, and write a concise, technically faithful breakdown in `<paper-slug>/summary.md` alongside its key figures.

## Fetch

1. **Resolve the source.** From a title, arXiv ID/URL, project page, GitHub repo, or PDF link, identify the canonical paper (find the arXiv ID whenever one exists).
2. **Prefer `.tex` source.** Download the arXiv source tarball (`https://arxiv.org/e-print/<id>`) into a temporary directory under `/tmp` and unpack it (handles `.tar.gz`, single gzipped `.tex`, or raw PDF when source is unavailable).
3. **Fallback.** If `.tex` source is unavailable, download the PDF (or HTML/ar5iv) to `/tmp` and extract text and figures from it. Never rely on a project page, abstract, or blog post alone when the full paper is accessible.

## Read

- Read the full paper before writing: follow every `\input`/`\include` from the main `.tex` file, including equations, algorithms, tables, and relevant appendices.
- Verify exact notation, training objectives, architecture/algorithm steps, baselines, benchmarks, quantitative metrics, ablations, and stated limitations.
- Pick only the key figures (typically 2–4: method overview, main quantitative comparison, critical ablation or qualitative result).

## Extract Figures

- Save selected figures to `<paper-slug>/figures/` (never dump the raw `.tex` source or full archive into `<paper-slug>/`).
- Convert `.pdf` / `.eps` figures to crisp `.png` (e.g., `pdftoppm -png -r 200` or `sips` / PyMuPDF) so they render inline in Markdown. For TikZ or PDF-only figures, render and crop from the paper PDF.
- Inspect every saved PNG to verify it is readable and matches the intended figure.

## Write `<paper-slug>/summary.md`

Create `<paper-slug>/summary.md` in the current working directory unless the user specifies another destination. Use a short, recognizable kebab-case slug (method acronym or short title, e.g., `real-time-expo-ft/summary.md`, `expo/summary.md`).

```markdown
# <Paper Title>

<Authors> · <Venue / Year> · [Paper](<url>) · [Project / Code](<url>)

## Abstract

<Full abstract, verbatim from the paper, with LaTeX macros cleaned into readable prose/math.>

## TLDR

<One line: what the paper does and why — an extended label, not a mini-abstract.>

## Problem

<What is broken, missing, or limited in prior work, and why existing approaches fall short.>

## Contribution

- <Concrete technical or empirical contribution>
- <...>

## Method

<Self-contained technical explanation: formulation, core algorithm or architecture, training objective, inference procedure, and key design choices. Use LaTeX math where it clarifies.>

## Results

<Benchmarks/tasks, baselines, headline numbers with units/metrics, key ablations, and notable limitations or failure modes.>

## Key Figures

### <Figure N: Short Title>
![<Short alt text>](figures/<filename>.png)
<One or two sentences on what the figure shows and the main takeaway.>
```

Omit links in the metadata line that do not exist.

## TLDR Style

One sentence, minimal, straight to the point. State the core mechanism and why it matters—what comes to mind when recalling the paper, like an extended label or categorization. No hype ("novel", "proposes a framework", "achieves SOTA").

Calibration examples:

- `Extends EXPO-FT with decoupled action generation (async generation + real-time edits) for high-frequency dexterous tasks.`
- `Post-train an expressive policy with a learned Gaussian edit on top, then pick the action maximizing a learned critic from a pool of sampled and edited candidates.`
- `Learn a critic to score actions, and use it to optimize only the denoising trajectories via PPO without full environment rollout.`
- `Treat environment steps and denoising steps together as a two-level MDP, and fine-tune the whole chain via PPO.`

## Writing Style

- Dense, direct, and scannable: plain prose, flat lists, and LaTeX math where useful. No filler, padding, or vague paraphrasing.
- Ground every claim, equation, and number in the paper. Distinguish stated results from your own observations.
- Keep the abstract verbatim; summarize everything else cleanly without copying raw boilerplate captions or prose.

## Verify

Check that all figure links resolve, every PNG renders cleanly, equations and numbers match the source, and `<paper-slug>/` contains only `summary.md` and `figures/`.

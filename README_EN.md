# Douyin Automated Image Generation & Publishing

> An AI-assisted workflow that turns basketball topics into production-ready images, configures the Douyin publishing page, and feeds real performance data back into the next content cycle.

[中文版](README.md) · [Case Study](docs/case-study.md) · [Data Notes](docs/data-summary.md) · [Playbook](docs/playbook.md)

![AI Image](https://img.shields.io/badge/AI-Image_Generation-6C5CE7)
![Douyin](https://img.shields.io/badge/Douyin-Publishing_Automation-111111)
![Posts](https://img.shields.io/badge/Published-60_Posts-E67E22)
![Views](https://img.shields.io/badge/Views-1.17M-D35400)

This is not a demo-only automation project.

I used the workflow to operate a real basketball content account for **59 days**, publishing **60 posts** and reaching approximately **1.17 million views**. The system covers topic selection, copy generation, production image generation, deterministic asset validation, Douyin publishing-page configuration, human approval, and post-publication review.

## Results

| Metric | Result |
|---|---:|
| Operating period | May 29–July 26, 2026, 59 calendar days |
| Published items in the creator dashboard | 60 |
| Formats | 56 image posts, 4 videos |
| Views | approximately 1,173,088 |
| Likes | 13,872 |
| Shares | 6,563 |
| Saves | 4,809 |
| Profile visits | 15,977 |
| New followers | 1,731 |

The first post received only **1,198 views**. Seven days later, the first breakout post reached approximately **363,300 views**. Other representative posts reached roughly **166,800, 104,800, 71,000, and 46,700 views**.

The dataset covers the complete operating period rather than a selected week. It excludes other platforms, simulated data, scheduled-only content, and duplicate snapshots.

## What the Automation Does

```mermaid
flowchart LR
    A[Real questions and performance data] --> B[Topic generation and deduplication]
    B --> C[Copy and image prompts]
    C --> D[High-resolution image generation]
    D --> E[Dimensions and MD5 validation]
    E --> F[Douyin page configuration]
    F --> G[Human publication approval]
    G --> H[Performance review]
    H --> A
```

### Content package generation

- Produces topic candidates from real player questions and historical performance.
- Checks for duplicates before production.
- Generates the content structure, Douyin title, body copy, image prompts, and a draft first comment.

### Production image generation

- Uses image models to generate final raster images instead of treating browser screenshots as finished assets.
- Keeps previews, drafts, and production images separate.
- Validates the path, dimensions, file size, and MD5 fingerprint before an image can enter a publishing task.

### Douyin publishing automation

- Reuses an already authenticated Chrome session without exporting cookies, passwords, or account secrets.
- Uploads the approved image and configures publishing fields.
- Verifies the image, content declaration, recommended music, city-level location, and publishing-assistant state.
- Records evidence that distinguishes prepared, scheduled, and actually published states.

### Human-in-the-loop safety

Publishing automation does not mean uncontrolled unattended posting. The workflow can configure the page up to the final action, but public publication, scheduling confirmation, and comment submission require explicit approval for the current task.

### Real performance review

- Reviews creator-dashboard data after 24 hours, 72 hours, and each week.
- Tracks shares, saves, profile visits, and new followers rather than optimizing for likes alone.
- Feeds winning topics, failed samples, and audience questions back into the next content cycle.

## Why It Matters

The project replaces repetitive copy-pasting, field configuration, and asset checks with a traceable workflow. Human attention stays focused on professional accuracy, topic judgment, and the final decision to publish.

The strongest content pattern across the 60-post sample was:

> **A specific person or game situation + one frequent problem + three executable actions**

AI improved production consistency, but it did not replace user understanding. A mid-project batch of 18 posts generated only about 157,300 views in total, showing that automated production and effective topic selection are separate problems.

## Public Edition and Privacy

This repository is a sanitized public edition focused on the automation architecture, verified outcomes, data methodology, and reusable lessons.

Account identifiers, personal information, platform links, internal document IDs, local paths, browser sessions, screenshots, publishing logs, searchable post titles, and production configuration have been intentionally removed.

This repository is public for learning and case-study purposes. No open-source license is currently granted.

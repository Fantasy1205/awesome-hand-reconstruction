# Awesome Hand Reconstruction

A curated repository for 3D hand reconstruction papers, datasets, and tools.

This repo is designed to stay focused on hand reconstruction rather than the full 3D hand ecosystem. The structure follows method-level categories, and `Hand Modeling` is kept as one large bucket without extra subdivision.

## Scope

- Single-image hand pose and mesh reconstruction
- Multi-view and video-based hand reconstruction
- Neural implicit, relightable, and avatar-style hand models
- Hand-object reconstruction and interaction-aware methods
- Common datasets, hand models, and practical toolchains

## Repository Layout

- [papers/01-datasets.md](papers/01-datasets.md)
- [papers/02-hand-modeling.md](papers/02-hand-modeling.md)
- [papers/03-hand-object-interaction.md](papers/03-hand-object-interaction.md)
- [papers/04-video-and-multiview.md](papers/04-video-and-multiview.md)
- [papers/05-avatar-and-neural-rendering.md](papers/05-avatar-and-neural-rendering.md)
- [papers/06-tools-and-models.md](papers/06-tools-and-models.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)

## Suggested Taxonomy

### Main Method Groups

- Hand Modeling
- Hand-Object Interaction
- Video and Multi-view Reconstruction
- Avatar and Neural Rendering
- Datasets and Benchmarks
- Tools and Hand Models

## Maintenance Workflow

1. Add a paper to the most relevant method file.
2. Keep one entry per paper with title, venue, links, and a short note.
3. If a paper spans multiple method groups, keep the main entry once and add a short cross-reference elsewhere.
4. Add datasets and tools only when they are directly useful for hand reconstruction work.

## Starter Reading Path

1. Start from datasets in [papers/01-datasets.md](papers/01-datasets.md).
2. Read the flat hand reconstruction list in [papers/02-hand-modeling.md](papers/02-hand-modeling.md).
3. Move to [papers/03-hand-object-interaction.md](papers/03-hand-object-interaction.md) and [papers/04-video-and-multiview.md](papers/04-video-and-multiview.md).
4. Finish with [papers/05-avatar-and-neural-rendering.md](papers/05-avatar-and-neural-rendering.md) and [papers/06-tools-and-models.md](papers/06-tools-and-models.md).

## Acknowledgement

This repository is inspired by [SeanChenxy/Hand3DResearch](https://github.com/SeanChenxy/Hand3DResearch) and your existing [yibobai-phd/Hand3DResearch](https://github.com/yibobai-phd/Hand3DResearch), but reorganized into a narrower hand-reconstruction-focused structure.

# Hand-object Interaction

## Key Papers

- Learning Joint Reconstruction of Hands and Manipulated Objects. CVPR19.
  [Paper](https://openaccess.thecvf.com/content_CVPR_2019/papers/Hasson_Learning_Joint_Reconstruction_of_Hands_and_Manipulated_Objects_CVPR_2019_paper.pdf) | [Project](https://hassony2.github.io/obman.html)
  Note: A foundational benchmark paper for joint hand-object reconstruction.

- Towards Unconstrained Joint Hand-object Reconstruction from RGB Videos. arXiv21.
  [Paper](https://arxiv.org/pdf/2105.03263.pdf)
  Note: Useful when reconstruction must work from unconstrained video.

- CHORE: Contact, Human and Object Reconstruction from a Single RGB Image. arXiv22.
  [Paper](https://arxiv.org/pdf/2208.02495.pdf)
  Note: Brings contact reasoning into single-image human-object reconstruction.

## Datasets Worth Pairing

- HO3D
  Link: https://github.com/shreyashampali/ho3d
  Note: Standard hand-object benchmark with broad adoption.

- DexYCB
  Link: https://dex-ycb.github.io/
  Note: Strong benchmark for manipulation-heavy evaluation.

- ARCTIC
  Link: https://arctic.is.tue.mpg.de/
  Note: Includes articulated objects and rich interaction labels.

- OakInk
  Link: https://oakink.net/
  Note: Useful for grasp semantics and object-level understanding.

## Suggested Use

- Use this file when your reconstruction problem includes object geometry, contact, or manipulation semantics.
- Pair these papers with ARCTIC or OakInk when designing a modern benchmark suite.

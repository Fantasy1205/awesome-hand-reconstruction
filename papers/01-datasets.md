# Datasets

## Core Benchmarks

| Dataset | Focus | Modality | Highlights | Link |
| --- | --- | --- | --- | --- |
| FreiHAND | Single-hand pose and mesh | RGB | A classic benchmark for monocular hand mesh reconstruction | https://lmb.informatik.uni-freiburg.de/projects/freihand/ |
| InterHand2.6M | Two-hand pose and shape | RGB | Large-scale benchmark for interacting hands | https://mks0601.github.io/InterHand2.6M |
| HanCo | Hand pose and shape in the wild | RGB video | Large real capture set for hand shape supervision | https://lmb.informatik.uni-freiburg.de/projects/contra-hand/ |
| HO3D | Hand-object pose and mesh | RGB-D | Standard benchmark for joint hand-object settings | https://github.com/shreyashampali/ho3d |
| DexYCB | Hand-object interaction | RGB-D | Widely used for object manipulation benchmarks | https://dex-ycb.github.io/ |
| ARCTIC | Articulated hand-object interaction | Multi-view RGB | Includes contact and physical interaction signals | https://arctic.is.tue.mpg.de/ |
| OakInk | Real object grasp understanding | RGB-D | Strong for affordance and grasp-centric evaluation | https://oakink.net/ |
| AssemblyHands | Egocentric assembly actions | RGB video | Useful for action-heavy hand tracking and reconstruction | https://assemblyhands.github.io/ |
| BlurHand | Motion blur hand benchmark | RGB | Targets reconstruction under severe blur and motion | https://github.com/JaehaKim97/BlurHand_RELEASE |

## Practical Reading Order

1. FreiHAND
2. InterHand2.6M
3. HO3D
4. DexYCB
5. ARCTIC
6. OakInk

## Notes

- If your target is monocular hand mesh reconstruction, start from FreiHAND and HanCo.
- If your target is interaction-aware reconstruction, prioritize HO3D, DexYCB, ARCTIC, and OakInk.
- If your target is video robustness, include BlurHand and AssemblyHands.

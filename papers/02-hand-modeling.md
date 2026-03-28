# Hand Modeling

This file keeps `Hand Modeling` as one flat method bucket. There is no extra split by graph, transformer, kinematics, or texture. That makes it easier to scan and maintain.

## Key Papers

- HandDGP: Camera-Space Hand Mesh Prediction with Differentiable Global Positioning. ECCV24.
  [Paper](https://arxiv.org/pdf/2407.15844) | [Project](https://nianticlabs.github.io/handdgp/)
  Note: Recent camera-space mesh prediction with stronger geometric reasoning.

- SiMA-Hand: Boosting 3D Hand-Mesh Reconstruction by Single-to-Multi-View Adaptation. arXiv24.
  [Paper](https://arxiv.org/pdf/2402.01389.pdf)
  Note: Useful for transferring from monocular settings toward multi-view supervision.

- Reconstructing Hands in 3D with Transformers. arXiv23.
  [Paper](https://arxiv.org/pdf/2312.05251.pdf) | [Project](https://geopavlakos.github.io/hamer/) | [Code](https://github.com/geopavlakos/hamer)
  Note: HaMeR is a strong modern baseline and a good starting point.

- Handy: Towards a High Fidelity 3D Hand Shape and Appearance Model. CVPR23.
  [Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Potamias_Handy_Towards_a_High_Fidelity_3D_Hand_Shape_and_Appearance_CVPR_2023_paper.pdf) | [Code](https://github.com/rolpotamias/handy)
  Note: Strong when appearance and geometry quality matter together.

- A Probabilistic Attention Model with Occlusion-aware Texture Regression for 3D Hand Reconstruction from a Single RGB Image. CVPR23.
  [Paper](https://openaccess.thecvf.com/content/CVPR2023/papers/Jiang_A_Probabilistic_Attention_Model_With_Occlusion-Aware_Texture_Regression_for_3D_CVPR_2023_paper.pdf) | [Code](https://github.com/ZhehengJiangLancaster/AMVUR)
  Note: Extends reconstruction toward texture-aware outputs.

- HandOccNet: Occlusion-Robust 3D Hand Mesh Estimation Network. CVPR22.
  [Paper](https://arxiv.org/pdf/2203.14564.pdf) | [Code](https://github.com/namepllet/HandOccNet)
  Note: A practical baseline for monocular reconstruction under occlusion.

- MobRecon: Mobile-Friendly Hand Mesh Reconstruction from Monocular Image. CVPR22.
  [Paper](https://arxiv.org/pdf/2112.02753.pdf) | [Code](https://github.com/SeanChenxy/HandMesh)
  Note: Lightweight hand mesh reconstruction suitable for deployment.

- DeepHandMesh: Weakly-supervised Deep Encoder-Decoder Framework for High-fidelity Hand Mesh Modeling from a Single RGB Image. ECCV20.
  [Paper](http://www.ecva.net/papers/eccv_2020/papers_ECCV/papers/123470426.pdf) | [Project](https://mks0601.github.io/DeepHandMesh/)
  Note: Strong early weakly supervised method for high-fidelity hand meshes.

- End-to-end Hand Mesh Recovery from a Monocular RGB Image. ICCV19.
  [Paper](https://arxiv.org/pdf/1902.09305.pdf) | [Code](https://github.com/MandyMo/HAMR)
  Note: A classic direct RGB-to-mesh baseline.

- FreiHAND: A Dataset for Markerless Capture of Hand Pose and Shape from Single RGB Images. ICCV19.
  [Paper](https://arxiv.org/pdf/1909.04349.pdf) | [Project](https://lmb.informatik.uni-freiburg.de/projects/freihand/) | [Code](https://github.com/lmb-freiburg/freihand)
  Note: Benchmark-defining paper for monocular hand mesh estimation.

- 3D Hand Shape and Pose from Images in the Wild. CVPR19.
  [Paper](https://openaccess.thecvf.com/content_CVPR_2019/papers/Boukhayma_3D_Hand_Shape_and_Pose_From_Images_in_the_Wild_CVPR_2019_paper.pdf) | [Code](https://github.com/boukhayma/3dhand)
  Note: Classic baseline for single-image hand shape and pose recovery.

- GANerated Hands for Real-Time 3D Hand Tracking from Monocular RGB. CVPR18.
  [Paper](http://handtracker.mpi-inf.mpg.de/projects/GANeratedHands/content/GANeratedHands_CVPR2018.pdf) | [Project](http://handtracker.mpi-inf.mpg.de/projects/GANeratedHands/)
  Note: Early influential monocular RGB pipeline for 3D hand tracking.

## Suggested Reading Order

1. FreiHAND
2. HAMR
3. DeepHandMesh
4. HandOccNet
5. MobRecon
6. HaMeR
7. HandDGP

# Video And Multi-view Reconstruction

## Key Papers

- HMP: Hand Motion Priors for Pose and Shape Estimation from Video. WACV24.
  [Paper](https://arxiv.org/pdf/2312.16737.pdf) | [Project](https://hmp.is.tue.mpg.de/) | [Code](https://github.com/enesduran/HMP)
  Note: A recent paper for video priors and motion-consistent estimation.

- POEM: Reconstructing Hand in a Point Embedded Multi-view Stereo. CVPR23.
  [Paper](https://arxiv.org/pdf/2304.04038.pdf) | [Code](https://github.com/lixiny/POEM)
  Note: A strong multi-view hand reconstruction paper to start from.

- Recovering 3D Hand Mesh Sequence from a Single Blurry Image: A New Dataset and Temporal Unfolding. CVPR23.
  [Paper](https://arxiv.org/pdf/2303.15417.pdf) | [Code](https://github.com/JaehaKim97/BlurHand_RELEASE)
  Note: Targets reconstruction under motion blur and temporal ambiguity.

- HaMuCo: Hand Pose Estimation via Multiview Collaborative Self-Supervised Learning. ICCV23.
  [Paper](https://openaccess.thecvf.com/content/ICCV2023/papers/Zheng_HaMuCo_Hand_Pose_Estimation_via_Multiview_Collaborative_Self-Supervised_Learning_ICCV_2023_paper.pdf) | [Project](https://zxz267.github.io/HaMuCo/) | [Code](https://github.com/zxz267/HaMuCo)
  Note: Useful for multiview consistency and reduced annotation dependence.

- Monocular Real-time Hand Shape and Motion Capture using Multi-modal Data. CVPR20.
  [Paper](https://arxiv.org/pdf/2003.09572.pdf) | [Project](https://calciferzh.github.io/publications/zhou2020monocular) | [Code](https://github.com/CalciferZh/minimal-hand)
  Note: Connects shape recovery with motion capture in a practical pipeline.

- Towards Accurate Alignment in Real-time 3D Hand-Mesh Reconstruction. ICCV21.
  [Paper](https://arxiv.org/pdf/2109.01723.pdf) | [Code](https://github.com/wbstx/handAR)
  Note: Good reference for real-time alignment quality.

- Epipolar Transformers. CVPR20.
  [Paper](https://arxiv.org/pdf/2005.04551.pdf) | [Code](https://github.com/yihui-he/epipolar-transformers)
  Note: A useful reference for cross-view feature reasoning.

## Suggested Use

- Read HMP and POEM if your goal is robust reconstruction from multiple frames.
- Keep BlurHand in mind when your target videos contain fast motion or shutter blur.

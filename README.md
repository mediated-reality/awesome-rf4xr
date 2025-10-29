# Awesome Radiance Fields for XR (A-RF4XR) [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

<div style="text-align: center;">
  <img src="images/themes.jpg" alt="themes" width="500" style="border-radius: 10px; border: 2px solid #000; " />
</div>
<br>
This repository is closely associated with our survey paper:  <b>Radiance Fields in XR: A Survey on How Radiance Fields are Envisioned and Addressed for XR Research</b>, with the preprint avaliable: 
here: https://www.arxiv.org/abs/2508.04326.

If you find this repository valuable, please consider [citing](#citation) it in your work and giving it a star ⭐.

## Legend

* 🔬: **XR-study** -  Papers that include an in-depth evaluation with users via XR setups and scenarios (e.g., performance evaluation using an XR headset) or contributions that include technical benchmark using XR-specific metrics whose results are directly transferrable to XR applications (e.g., performance tests of a foveated rendering algorithm using pre-collected user eye-gaze data).
* ⭐: **XR-showcase** - Papers that mostly showcase XR applications in the form of preliminary prototypes or demonstrations. Some of these do not have specific user-involved benchmarking or evaluations in the firm context of XR, but we value these researches, whose findings could easily transfer to actual immersive XR settings. 
* 🔓: **Open Source** - The source code is publicly available.
* ➕: **New Papers** - New relevant papers that were not in the original survey but are awesome RF4XR papers :)

## Table of Contents

We categorize the papers into nine main themes that are crucial for advancing RF in actual XR applications.

1. [🎮 Interactive Experiences](#1-interactive-experiences)  
2. [👀 User-centric Rendering](#2-user-centric-rendering)  
3. [📈 Benchmarking](#3-benchmarking)  
4. [🎤 Multi-modal](#4-multi-modal)  
5. [🎨 Content Editing](#5-content-editing)  
6. [✍️ Content Generation](#6-content-generation)  
7. [🌍 Spatial Registration](#7-spatial-registration)  
8. [🏃 Dynamic Capture](#8-dynamic-capture)  
9. [⚡ Optimization Techniques](#9-optimization-techniques)  

---

<details><summary style="font-size: larger; font-weight: bold;"> 🎮 1. Interactive Experiences </summary>

- 🔬 **Multi-Layer Gaussian Splatting for Immersive Anatomy Visualization** (TVCG 2025) [Paper](https://arxiv.org/abs/2410.16978) 
- 🔬 **VirtualNexus: Enhancing 360-Degree Video AR/VR Collaboration with Environment Cutouts and Virtual Replicas** (UIST 2024) [Paper](https://dl.acm.org/doi/pdf/10.1145/3654777.3676377) / [Video](https://www.youtube.com/watch?v=lgrUzuSp1_4)  
- 🔬 **SharedNeRF: Leveraging Photorealistic and View-dependent Rendering for Real-time and Remote Collaboration** (CHI 2024) [Paper](https://dl.acm.org/doi/10.1145/3613904.3642945)  
- 🔬 **Radiance Fields for Robotic Teleoperation** (IROS 2024) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10801345)  
- 🔬 **Reality Fusion: Robust Real-time Immersive Mobile Robot Teleoperation with Volumetric Visual Data Fusion** (IROS 2024) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10802431)  
- ⭐ **Real-Time, Free-Viewpoint Holographic Patient Rendering for Telerehabilitation via a Single Camera** (TVCG 2025) 🔓 [Paper](https://ieeexplore.ieee.org/document/10897880)  
- ⭐ **3DCrewCap: Applying 3D Volumetric video capture for XR helicopter rescue crew training and simulation** (SIGGRAPH 2024) [Paper](https://dl.acm.org/doi/10.1145/3641234.3671037)  
- ⭐ **Tele-Aloha: A Telepresence System with Low-budget and High-authenticity Using Sparse RGB Cameras** (SIGGRAPH 2024) [Paper](https://dl.acm.org/doi/10.1145/3641519.3657491)  
- ⭐ **VR-GS: A Physical Dynamics-Aware Interactive Gaussian Splatting System in Virtual Reality** (SIGGRAPH 2024) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3641519.3657448)  
- ⭐ **The Pop-Up Metaverse: A Multi-User, Multi-Tasking Spatial Computing Environment for Collaborative Spatial Problem-Solving** (CHI EA 2024) [Paper](https://dl.acm.org/doi/10.1145/3613905.3648677)  
- ⭐ **Experiencing Thing2Reality: Transforming 2D Content into Conditioned Multiviews and 3D Gaussian Objects for XR Communication** (UIST-Adj 2024) [Paper](https://dl.acm.org/doi/10.1145/3672539.3686740)  
- ⭐ **ARthroNeRF: Field of View Enhancement of Arthroscopic Surgeries** (ISMAR 2024) [Paper](https://ieeexplore.ieee.org/abstract/document/10765441)  
- ⭐ **Interactive Data Fusion of Neural Radiance Fields for Industrial Facility Inspection in Virtual Reality** (VRW 2024) 🔓 [Paper](https://ieeexplore.ieee.org/document/10536238) / [Code](https://github.com/uhhhci/immersive-ngp)  
- ⭐ **VOODOO XP: Expressive One-Shot Head Reenactment for VR Telepresence** (TOG 2024) [Paper](https://dl.acm.org/doi/10.1145/3687974) / [Project](https://mbzuai-metaverse.github.io/voodooxp/)  
- ⭐ **RealityGit: Cross Reality Version Control of R&D Optical Workbench** (ISMAR-Adj 2023)  [Paper](https://www.edit.fis.uni-hamburg.de/ws/files/45479864/2023_ISMAR_Student_Design_Competition_Final.pdf)
- ⭐ **Interacting with Neural Radiance Fields in Immersive Virtual Reality** (CHI EA 2023) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3544549.3583920)  
- ⭐ **LiveHand: Real-time and Photorealistic Neural Hand Rendering** (ICCV 2023) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10377744)  
- ⭐ **Real-Time Radiance Fields for Single-Image Portrait View Synthesis** (TOG 2023) [Paper](https://dl.acm.org/doi/10.1145/3592460) / [Project](https://research.nvidia.com/labs/nxp/lp3d/)  
- ⭐ **Drivable Volumetric Avatars using Texel-Aligned Features** (SIGGRAPH 2022) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3528233.3530740)  
- ⭐ **Artemis: articulated neural pets with appearance and motion synthesis** (TOG 2022) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3528223.3530086) / [Project](https://haiminluo.github.io/publication/artemis/)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 👀 2. User-centric Rendering </summary>

- 🔬 **Fov-GS: Foveated 3D Gaussian Splatting for Dynamic Scenes** (TVCG 2025) [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10932755)  
- 🔬 **Scene-aware Foveated Neural Radiance Fields** (TVCG 2024) [Paper](https://ieeexplore.ieee.org/document/10599866)  
- 🔬 **VPRF: Visual Perceptual Radiance Fields for Foveated Image Synthesis** (TVCG 2024) [Paper](https://ieeexplore.ieee.org/document/10678880)  
- 🔬 **VRS-NeRF: Accelerating Neural Radiance Field Rendering with Variable Rate Shading** (ISMAR 2023) [Paper](https://ieeexplore.ieee.org/document/10316466)  
- 🔬 **FoV-NeRF: Foveated Neural Radiance Fields for Virtual Reality** (TVCG 2022) 🔓 [Paper](http://dalab.se.sjtu.edu.cn/www/home/?page_id=6618) / [Code](https://github.com/dengnianchen/fovnerf)  
- ⭐ **ImmersiveNeRF: Hybrid Radiance Fields for Unbounded Immersive Light Field Reconstruction** (TVCG 2024) [Paper](https://ieeexplore.ieee.org/document/10648850)  
- ⭐ **Omnidirectional Neural Radiance Field for Immersive Experience** (VRW 2022) [Paper](https://ieeexplore.ieee.org/document/9757677)  
- ⭐ **Real-Time Omnidirectional Roaming in Large Scale Indoor Scenes** (SIGGRAPH A. 2022) [Paper](https://dl.acm.org/doi/10.1145/3550340.3564222)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 📈 3. Benchmarking </summary>

- 🔬 **Creating Virtual Environments with 3D Gaussian Splatting: A Comparative Study** (VRW 2025) [Paper](https://arxiv.org/abs/2501.09302)  
- 🔬 **Fast and Robust 3D Gaussian Splatting for Virtual Reality** (SIGGRAPH A. 2024) [Paper](https://dl.acm.org/doi/10.1145/3681756.3697947)  
- 🔬 **Is 3DGS Useful?: Comparing the Effectiveness of Recent Reconstruction Methods in VR** (ISMAR 2024) [Paper](https://ieeexplore.ieee.org/document/10765468) / [Video](https://www.youtube.com/watch?v=uN916Ot-lCI)  
- 🔬 **NeARportation: A Remote Real-time Neural Rendering Framework** (VRST 2022) [Paper](https://augvislab.github.io/projects/nearportation-2022)  
- ⭐ **Artistic Exploration of a Pixilated Choreography in Virtual Reality** (VRW 2025) [Paper](https://ieeexplore.ieee.org/document/10972886)  
- ⭐ **Exploring Radiance Field Content Generation for Virtual Reality** (VRW 2024)  
- ⭐ **VR-NeRF: High-Fidelity Virtualized Walkable Spaces** (SIGGRAPH A. 2023) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3610548.3618139)  
- ⭐ **Bringing Instant Neural Graphics Primitives to Immersive Virtual Reality** (VRW 2023) 🔓 [Paper](https://ieeexplore.ieee.org/document/10108686) / [Code](https://github.com/uhhhci/immersive-ngp)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 🎤 4. Multi-modal </summary>

- 🔬 **Haptic Rendering of Neural Radiance Fields** (UIST 2023) [Paper](https://dl.acm.org/doi/10.1145/3586183.3606811)  
- ⭐ **Extending Gaussian Splatting to Audio: Optimizing Audio Points for Novel-view Acoustic Synthesis** (VRW 2025) [Paper](https://ieeexplore.ieee.org/document/10972657)  
- ⭐ **Intractable Live Free-Viewpoint Video with Haptic Feedback** (SIGGRAPH 2024) [Paper](https://dl.acm.org/doi/10.1145/3641521.3664412)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 🎨 5. Content Editing </summary>

- 🔬 **OmniPlane: A Recolorable Representation for Dynamic Scenes in Omnidirectional Videos** (TVCG 2025) 🔓 [Paper](https://ieeexplore.ieee.org/document/10847904)  
- 🔬 **Semantics-Controlled Gaussian Splatting for Outdoor Scene Reconstruction and Rendering** (VR 2025) [Paper](https://arxiv.org/abs/2409.15959) 
- 🔬 **PaletteGaussian: 3D Photorealistic Color Editing with Gaussian Splatting** (ISMAR 2024) [Paper](https://ieeexplore.ieee.org/document/10765418)  
- ⭐ **DimSplat: A Real-Time Diminished Reality System** (VRW 2025) [Paper](https://ieeexplore.ieee.org/document/10972426)  
- ⭐ **GaussianShopVR: Facilitating Immersive 3D Authoring** (UIST 2025) [Paper](https://dl.acm.org/doi/10.1145/3746059.3747803) / [Code](https://github.com/CISLab-HKUST/GaussianShopVR) / [Project](https://cislab.hkust-gz.edu.cn/projects/gaussianshopvr/)
- ⭐ **LIVE-GS: LLM Powers Interactive VR by Enhancing Gaussian Splatting** (VRW 2025) [Paper](https://arxiv.org/abs/2412.09176)  
- ⭐ **A Real-time Method for Inserting Virtual Objects into Neural Radiance Fields** (TVCG 2024) [Paper](https://ieeexplore.ieee.org/document/10584300)  
- ⭐ **VOODOO 3D: Volumetric Portrait Disentanglement for One-Shot 3D Head Reenactment** (CVPR 2024) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10657513) / [Project](https://p0lyfish.github.io/voodoo3d/)  
- ⭐ **Dynamic Mesh-Aware Radiance Fields** (ICCV 2023) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10378175)  
- ⭐ **Neural Fields Meet Explicit Geometric Representations for Inverse Rendering of Urban Scenes** (CVPR 2023) [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10204330)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> ✍️ 6. Content Generation </summary>

- 🔬 **GO-NeRF: Generating Objects in Neural Radiance Fields** (TVCG 2025) [Paper](https://arxiv.org/abs/2401.05750)  
- ⭐ **Dreamcrafter: Immersive Editing of 3D Radiance Fields Through Generative Inputs** (UIST-Adj 2023) [Paper](https://dl.acm.org/doi/pdf/10.1145/3672539.3686328)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 🌍 7. Spatial Registration </summary>

- 🔬 **SplatLoc: 3D Gaussian Splatting-based Visual Localization for Augmented Reality** (TVCG 2025) 🔓 [Paper](https://arxiv.org/abs/2409.14067) / [Project](https://zju3dv.github.io/splatloc/)  
- ⭐ **CamP: Camera Preconditioning for Neural Radiance Fields** (TOG 2023) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3618321) [Project](https://camp-nerf.github.io/)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> 🏃 8. Dynamic Capture </summary>

- ⭐ **Realtime-Rendering of Dynamic Scenes with Neural Radiance Fields** (VRW 2025) [Paper](https://ieeexplore.ieee.org/document/10972821)  
- ⭐ **Robust Dual Gaussian Splatting for Immersive Human-centric Volumetric Videos** (TOG 2024) [Paper](https://dl.acm.org/doi/10.1145/3687926) / [Project](https://nowheretrix.github.io/DualGS/)  
- ⭐ **SAILOR: Synergizing Radiance and Occupancy Fields for Live Human Performance Capture** (TOG 2023) [Paper](https://dl.acm.org/doi/10.1145/3618370)  
- ⭐ **Human Performance Modeling and Rendering via Neural Animated Mesh** (TOG 2022) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3550454.3555451) / [Project](https://zhaofuq.github.io/NeuralAM/)  
- ⭐ **Mixture of volumetric primitives for efficient neural rendering** (TOG 2021) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3450626.3459863) / [Project](https://stephenlombardi.github.io/projects/mvp/)  

</details>

---

<details><summary style="font-size: larger; font-weight: bold;"> ⚡ 9. Optimization Techniques </summary>

- 🔬 **SRBF-Gaussian: Streaming-Optimized 3D Gaussian Splatting** (VR 2025) [Paper](https://ieeexplore.ieee.org/document/10937391)  
- 🔬 **FSVFG: Towards Immersive Full-Scene Volumetric Video Streaming** (MM 2024) [Paper](https://dl.acm.org/doi/10.1145/3664647.3680908)  
- 🔬 **HybridNeRF: Efficient Neural Rendering via Adaptive Volumetric Surfaces** (CVPR 2024) [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10656840) / [Project](https://haithemturki.com/hybrid-nerf/)  
- 🔬 **Superpixel-guided Sampling for Compact 3D Gaussian Splatting** (VRST 2024) 🔓 [Paper](https://dl.acm.org/doi/10.1145/3641825.3687719) / [Code](https://github.com/medialab-ku/SuperpixelGuidedSamplingForCompact3DGaussianSplatting)  
- ⭐ **Human-in-the-Loop Gaussian Model Enhancement with Mobile Robotic Re-Capture** (VRW 2025) [Paper](https://ieeexplore.ieee.org/document/10972888)  
- ⭐ **HiFi4G: High-Fidelity Human Performance Rendering via Compact Gaussian Splatting** (CVPR 2024) [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10658408) / [Project](https://nowheretrix.github.io/HiFi4G/)  
- ⭐ **VideoRF: Rendering Dynamic Radiance Fields as 2D Feature Video Streams** (CVPR 2024) [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10655718) / [Project](https://aoliao12138.github.io/VideoRF/)  
- ⭐ **Re-ReND: Real-time Rendering of NeRFs across Devices** (ICCV 2023) 🔓 [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=10378227)  

</details>

## [Citation](#citation)

Please consider citing this list if you find this repository useful:

```bibtex
@article{li2025radiance,
  title={Radiance Fields in XR: A Survey on How Radiance Fields are Envisioned and Addressed for XR Research},
  author={Li, Ke and Masuda, Mana and Schmidt, Susanne and Mori, Shohei},
  journal={arXiv preprint arXiv:2508.04326},
  year={2025},
  url={https://arxiv.org/abs/2508.04326},
  doi={10.48550/arXiv.2508.04326}
}
```

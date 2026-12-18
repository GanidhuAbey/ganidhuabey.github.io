---
title: Resume
---

M.Sc. CS researcher in ML for sensing and simulation, with 2 years of industry C++/GPU experience. ([PDF version](/resume/Modern_Deedy-2.pdf))

# Education

**M.Sc. Computer Science, University of British Columbia** (Sept 2026 - April 2028)

**B.Sc. Computer Science, University of British Columbia** (Sept 2020 - April 2026)

# Experience

**UBC Sensorimotor Systems Lab, Researcher (Sept 2025 - Present)**

- Worked on emg2face (arXiv 2026), a system predicting 3D facial expressions from 64-channel high-density surface EMG sensors, trained on data from 25 participants.

- Built the monocular 3D face-tracking pipeline for ground truth. Extracted 478 landmarks per frame (MediaPipe) from video and fit a parametric head model (GNM) to produce blendshape training targets.

- Built visualization and data-summary tools to evaluate the trained network that maps EMG to expression parameters.

- Developed an ML-based cloth simulation method that runs 40× faster than traditional FEM while preserving cloth motion behavior.

- Processed real-world cloth capture data for training: estimated physical parameters (system identification) and interpolated missing motion data.

- Built and trained networks in PyTorch and Warp; replaced PyTorch operations with optimized CUDA kernels for 10× faster training and inference.

**Huawei Canada, Graphics Engineer (Sept 2022 - Sept 2024)**

Worked on a high-quality real-time hair rendering and simulation system built on the open-source O3DE game engine.

- Optimized hair shaders by reusing read-write memory, removing dynamic branches, and improving memory access, for a 20-30% speedup and 50MB smaller footprint.

- Ported advanced hair rendering to mobile GPUs under tight memory and compute budgets (half-floats, simplified lighting), reaching interactive frame rates at PC-level quality.

- Improved the length-constraint algorithm in TressFX's hair physics simulation, preserving hair volume 30% better under extreme movement.

- Redesigned hair shadow mapping: 16× higher shadow resolution with no performance loss, and modeled strand semi-transparency to remove 90% of the visual error on curly hair.

{% include publications.html %}

# Projects

**[Antuco](https://github.com/GanidhuAbey/Antuco), Vulkan-based C++ renderer** (C++, Vulkan, GLSL)

- Real-time 3D renderer with a full PBR workflow.
- Loaded scene files concurrently using open-source libraries, making scene loading 3× faster.

**[Godot Engine](https://github.com/godotengine/godot), Contributor** (C++, Vulkan, GLSL)

- Identified and resolved several bugs in Godot's Vulkan backend and submitted pull requests to fix them.
- Contributed to the particle and depth-of-field systems with the engine's core developers.

# Skills

**Languages:** C++, C, Python, CUDA, Rust

**ML, Data & Tools:** PyTorch, NVIDIA Warp, NumPy, MediaPipe, Linux, Git, CMake

**Graphics:** Vulkan, DX12, GLSL, HLSL, Unity, Godot

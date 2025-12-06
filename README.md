# MedSAM3D: Interactive Volumetric Segmentation with SAM2

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C?logo=pytorch&logoColor=white)
![Unity](https://img.shields.io/badge/Frontend-Unity-black?logo=unity&logoColor=white)
![SAM2](https://img.shields.io/badge/Model-Meta%20SAM2-blueviolet)

> **Note:** This repository serves as a portfolio showcase. Due to academic integrity policies at Simon Fraser University (CMPT 340), the full source code is private but can be demonstrated upon request.

## Project Overview

**MedSAM3D** is a medical imaging pipeline that leverages Meta's **Segment Anything Model 2 (SAM2)** to perform semi-automated segmentation on 3D biomedical volumes (NIfTI format).

Traditional 3D segmentation is labor-intensive. This tool treats 3D volumes as a sequence of video frames, allowing SAM2 to propagate segmentation masks across slices temporally. We integrated this powerful backend with a **Unity-based GUI**, allowing users to interactively select regions of interest via bounding boxes in a 3D space.

### Key Features

- **Volumetric Slicing:** Automated preprocessing of `.nii` medical scans into analyzable 2D frames.
- **Interactive 3D UI:** A custom Unity application allowing users to define Bounding Boxes on specific slices.
- **AI-Powered Propagation:** Utilizes SAM2 to track and segment organic structures across the Z-axis of the scan.
- **3D Reconstruction:** Stitches 2D segmentation masks back into a cohesive 3D mesh for visualization.

---

## Demo & Visualization

https://github.com/user-attachments/assets/1125ba2f-b349-4b30-ae02-f578194e01c8

> The system allows users to define a bounding box on a single slice, and the AI automatically segments the entire organ across the 3D volume.

---

## Technical Implementation Details

Although the source code is private, the following file structure demonstrates the complexity of the engineering pipeline:

```bash
repository
├── src                          # Contains scripts for preprocessing and segmentation of 3D volumes.
│   ├── preprocess.py            # Script to preprocess 3D volume data.
│   ├── test.py                  # Script to segment and analyze the 3D volume.
│   ├── run.py                   # Main segmentor script for running the pipeline.
├── sam2                         # Contains the cloned SAM2 repository and its associated files.
│   ├── checkpoints/             # Pre-trained SAM2 model checkpoints.
│   ├── configs/                 # SAM2 configuration files.
│   └── ...                      # Other SAM2-related files and utilities.
├── 3d-scans                     # Input files for processing.
│   ├── <example>.nii            # Example input 3D volume.
├── output                       # Contains intermediate outputs and final results.
│   ├── bounding_box.json        # Bounding box data from preprocessing.
│   ├── sliced-images/           # Frames generated during segmentation.
│   ├── masks/                   # Generated mask files for each frame.
│   ├── overlayed/               # Frames with overlayed segmentations.
│   ├── volume_masks.bin         # Binary file containing volumetric mask data.
│   ├── segmented_volume.nii     # Final segmented volume in NIfTI format.
│   ├── final_video.mp4          # Final video showing segmentation results.
├── config.json                  # Configuration file specifying input file names and paths.
├── README.md                    # This file.
├── requirements.txt             # Python dependencies required to run the project.
```

## Tech Stack

Core AI Engine: Meta SAM2 (Segment Anything Model 2)

Deep Learning Framework: PyTorch, TorchVision (CUDA optimized)

Frontend/Interaction: Unity Engine (C#)

Data Processing: NumPy, Nibabel (for NIfTI handling)

Environment: Conda, Linux/Windows Subsystem

## Contributors

Developed as a group project for **CMPT 340: Biomedical Computing** at SFU.

* **Alex Cai** - **Core Algorithm Developer**
    * Implemented key segmentation approaches (Automated Mask, Video Predictor, Hybrid) and preprocessing pipelines.
    * Integrated custom manual segmentation logic into the final hybrid predictor.

* **Minghao Ke** - **Data Engineer & QA**
    * Sourced and validated medical datasets for segmentation tasks.
    * Conducted rigorous model performance testing and provided environmental setup support.

* **Curtis Pu** - **DevOps & Validation Engineer**
    * Configured the SAM2 environment and dependencies.
    * Developed Python test scripts for video manual segmentation and validated masking capabilities.

* **Ethan Gore** - **Graphics Programmer**
    * Engineered the entire 3D rendering component.
    * Implemented custom algorithms for mask data compression and decompression to optimize rendering.

* **Varghese Bobus** - **Project Lead & Unity Engineer**
    * Managed project scope and researched implementation viability.
    * Developed the Unity frontend, including the custom "Autobox" tool and JSON parsers for Python-Unity communication.
    * Built automation scripts (shell/batch) to streamline the workflow between Unity and the backend.

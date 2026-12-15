
# EPOFusion

Official project repository for **EPOFusion: Exposure-aware Progressive Optimization for Infrared and Visible Image Fusion**.

[Paper](https://www.sciencedirect.com/science/article/pii/S0031320326024635) ·[Project Page](https://warren-wzw.github.io/EPOFusion/) · [IVOE Dataset](https://huggingface.co/datasets/Warren-wzw/IVOE)

## Overview

EPOFusion is designed for infrared and visible image fusion in scenes where strong illumination saturates the visible image and erases useful structures. It uses complementary infrared information to recover content that is unreliable or missing in over-exposed visible regions.

## Architecture

![EPOFusion architecture](./assets/figs/ModelArch.png)

## Fusion Results

Visible inputs (top) and EPOFusion results (bottom) across over-exposed scenes.

![Scrolling comparison of visible inputs and EPOFusion results](./assets/ivoe/fusion_comparison.gif)

Full-resolution comparisons: [People](./assets/ivoe/01_people.png) · [Night vehicles](./assets/ivoe/02_night_vehicles.png) · [FLIR road scenes](./assets/ivoe/03_flir_road.png) · [FLIR vehicles](./assets/ivoe/04_flir_vehicles.png).

## IVOE Benchmark

**IVOE (Infrared–Visible Over-Exposure)** is a real-world benchmark of **818 aligned infrared–visible image pairs** for evaluating fusion under strong daylight, glare, headlights, night, fog, and snow. Its annotations focus on targets that are obscured in the visible image but remain distinguishable in the co-registered infrared image.

IVOE provides:

- **818** aligned real-world infrared–visible pairs.
- **4,512** detection boxes (YOLO format) across person, bicycle, and car categories.
- Pixel-level segmentation masks for all **4,512** annotated instances, one per detection box, shared by the visible and infrared images.

Category distribution:

| Class | Boxes | Images containing the class | Median box area | Small objects (< 32²) |
| --- | ---: | ---: | ---: | ---: |
| Person | 2,002 | 437 | 714 px² | 64% |
| Bicycle | 189 | 163 | 1,026 px² | 50% |
| Car | 2,321 | 791 | 1,399 px² | 41% |

![IVOE benchmark](./assets/figs/ivoe_logo.jpg)

Download the dataset from [Hugging Face](https://huggingface.co/datasets/Warren-wzw/IVOE).

## Resources

| Resource | Download |
| --- | --- |
| IVOE dataset | [Hugging Face](https://huggingface.co/datasets/Warren-wzw/IVOE) |
| EPOFusion checkpoints and results | [Google Drive](https://drive.google.com/drive/folders/1xqN_HHsKdtJNf2SjUSUhvTbi3HRCrBfg?usp=sharing) |
| MSRS dataset | [Baidu Netdisk](https://pan.baidu.com/s/18q_3IEHKZ48YBy2PzsOtRQ?pwd=MSRS) |
| FMB dataset | [Google Drive](https://drive.google.com/drive/folders/1T_jVi80tjgyHTQDpn-TjfySyW4CK1LlF) |

## Recommended Environment

- PyTorch 1.13.1
- CUDA Toolkit 11.8
- torchvision 0.14.0
- mmcv 2.2.1
- mmcv-full 1.7.2
- mmsegmentation 0.30.0
- NumPy 1.26.4
- OpenCV-Python 4.10.0.84

## Usage

### Evaluation

```bash
python test_model.py
```

### Single-pair inference

```bash
python test_demo.py \
  --img "./images/00131D_vi.png" \
  --ir "./images/00131D_ir.png" \
  --checkpoint "./exps/best.pth"
```

### Training

Extract `IVOE.zip` to `./datasets/IVOE`, then run:

```bash
python train_model.py
```

## Citation

If you find EPOFusion or IVOE useful in your research, please cite:

```bibtex
@article{WANG2026115500,
  title   = {Exposure-aware progressive optimization method for infrared and visible image fusion},
  author  = {Wang, Zhiwei and He, Defeng and Zhao, Li and Zhang, Xiaoqin and Li, Yuxing and Lam, Edmund Y.},
  journal = {Pattern Recognition},
  pages   = {115500},
  year    = {2026},
  doi     = {10.1016/j.patcog.2026.115500}
}
```

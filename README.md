# Smart Football Players Detection using YOLOv8

This repository contains my AI project for detecting football (soccer) players and related entities using **YOLOv8**. It includes the trained model, dataset configuration, and instructions to reproduce training, evaluation, and inference.

## Project Overview
- **Goal:** Detect *soccer player*, *goalkeeper*, *referee*, and *ball* in images/videos.
- **Model:** YOLOv8 (fine-tuned; best weights saved as `best.pt`).
- **Highlights:** Strong overall detection with high mAP and balanced precision/recall across classes. See the *runs* folder for details.

## 📂 Repository Structure
```
.
├─ best.pt                          # Trained YOLOv8 weights (tracked via Git LFS)
├─ data.yaml                        # Dataset config
├─ runs/                            # (Optional) YOLO training/eval outputs
├─ train/                           # (Optional) training samples (images/labels)
├─ valid/                           # (Optional) validation samples (images/labels)
├─ test/                            # (Optional) test samples (images)
├─ AI Project Report - Football Players Detection.pdf
├─ AI Final Project Presentation - Smart Football Players Detection Using YOLOv8.pdf
├─ setup_and_commands.txt        # How I set up my Anaconda env and ran the model
└─ README.md
```

## ⚙️ Environment Setup
I trained and ran the model in an **Anaconda** environment with Python **3.9** and the **Ultralytics** package.

```bash
# 1) Create and activate environment
conda create -n yolo-env python=3.9 -y
conda activate yolo-env

# 2) Install Ultralytics (YOLOv8)
pip install ultralytics

# 3) (Optional) Install PyTorch matching your CUDA/CPU setup (example below is CUDA 12.1 wheel)
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

## 🏋️ Training, Validation, Inference
**Train**
```bash
yolo task=detect mode=train data="data.yaml" model="yolov8m.pt" epochs=100 imgsz=640
```

**Validate**
```bash
yolo task=detect mode=val model="runs/detect/train/weights/best.pt" data="data.yaml"
```

**Predict (inference)**
```bash
# Use my trained weights
yolo task=detect mode=predict model="best.pt" source="test/images" conf=0.25 save_txt=True
```

**Export to ONNX (optional)**
```bash
yolo mode=export task=detect model="best.pt" format=onnx
```

## Results (Summary)
- Trained for **100 epochs** (~52 hours total; ~30 min/epoch on my setup).
- Strong overall performance with **mAP ≈ 0.87** across classes.
- Class-wise notes:
  - **Ball:** comparatively harder; lower F1 at high recall.
  - **Goalkeeper/Referee/Soccer Player:** higher precision/recall and F1.
- Notable error modes:
  - Close-up views can reduce accuracy.
  - Players near the goal post sometimes misclassified as goalkeepers.

*(For plots, confusion matrices, and detailed curves, see the report/presentation in `runs/`.)*

## Dataset
- Source: Roboflow “Smart Football Object Detection” dataset.
- Example split:
  - **Train:** 11,262 images (+ labels)
  - **Validation:** 1,002 images (+ labels)
  - **Test:** 547 images
- Dataset configuration is specified in `data.yaml`.
- Link to the entire dataset https://drive.google.com/file/d/1IhyVqJvJiCo8EP93CxBNzQCt37f2QbOD/view?usp=drive_link

```bash
# One-time (per machine)
git lfs install

# Track large/binary files
git lfs track "*.pt"
git lfs track "*.pdf"
git add .gitattributes

# Normal git flow
git add .
git commit -m "Add YOLOv8 project files"
git push origin main
```

## 🚀 Quick Start
1. Install deps (Anaconda + `pip install ultralytics` + matching PyTorch).
2. Put your `best.pt` in the repo root (already tracked via LFS).
3. Ensure `data.yaml` paths match your local dataset.
4. Run validation/prediction commands above to verify.

## Documentation
- `docs/AI Final Project Presentation - Smart Football Players Detection Using YOLOv8.pdf`
- `docs/AI Project Report - Football Players Detection.pdf`

## License
This project is for educational purposes. If you reuse parts of it, please credit the original dataset and Ultralytics.

## Acknowledgments
- Ultralytics YOLOv8
- Roboflow Smart Football Object Detection dataset

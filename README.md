# YOLO SpongeBob & Patrick — Data Augmentation Experiment (`exp2_data_aug`)

Separate experiment repository comparing **Online Data Augmentation only** (`exp2_data_aug`) against the **Baseline YOLO26s** run (`mAP@50 = 0.928`, `mAP@50-95 = 0.750`).

## What Changed vs. Baseline
1. **Consistent Starting Checkpoint:** Trains from pretrained `yolo26s.pt` (instead of continuing from `weights.pt`) for a fair A/B comparison.
2. **Cleaned Training Labels:** Converted polygon rows in `data/train/labels/` (`71` files, including the 2 previously ignored mixed files) into pure 5-column YOLO bounding boxes, while keeping `data/valid/` (`18` images) and `data/test/` (`16` images) **identical** to the baseline.
3. **Online Data Augmentation Only:** Added `degrees=15.0`, `translate=0.15`, `scale=0.6`, `shear=2.0`, `perspective=0.0005`, `hsv_h=0.02`, `hsv_v=0.5`, `mixup=0.15`, `copy_paste=0.1`, and `close_mosaic=15` with all other training settings (`epochs=100`, `batch=32`, `imgsz=640`, `project="spongebob_v2"`) unchanged.
4. **Unique W&B Run Name:** Logged as `name="exp2_data_aug"` in W&B project `spongebob_v2` so curves overlay directly with the baseline run.

## Folder Structure
```text
YOLO-SpongeBob-Patrick-Detection-DataAug/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── spongebob_patrick_yolo_data_aug.ipynb
├── data/
│   ├── data.yaml
│   ├── train/          # 111 images, cleaned YOLO box labels
│   ├── valid/          # Frozen 18 validation images (same as baseline)
│   └── test/           # Frozen 16 test images (same as baseline)
├── weights/
│   └── baseline_weights.pt
└── outputs/
    └── baseline_training_history.csv
```

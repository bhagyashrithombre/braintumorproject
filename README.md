# MRI Brain Tumor Segmentation Using Deep Learning

## Project Overview

This project focuses on brain tumor segmentation from MRI images using deep learning techniques. It uses the **BRISC2025 dataset** to identify and segment tumor regions from brain MRI scans.

The main objective is to develop a deep learning model that can identify tumor regions and generate segmentation masks from brain MRI images.

## Project Objectives

- Analyze and understand the BRISC2025 dataset.
- Perform dataset inventory and quality auditing.
- Match MRI images with their corresponding segmentation masks.
- Perform image preprocessing and normalization.
- Analyze tumor category distribution and mask characteristics.
- Identify empty masks and possible annotation anomalies.
- Visualize representative MRI images and segmentation masks.

## Dataset Information

**Dataset:** BRISC2025

| Dataset Details | Information |
|---|---|
| Total MRI images | 4,793 |
| Training images | 3,933 |
| Official test images | 860 |
| Original image dimensions | 512 × 512 |
| Preprocessed dimensions | 256 × 256 |
| MRI image format | JPEG |
| Segmentation mask format | PNG |

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Pillow (PIL)
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Project Workflow

### Week 01 – Dataset Inventory

- Inspected the dataset directory structure.
- Identified MRI images and segmentation masks.
- Created a dataset manifest.
- Recorded image dimensions, filenames and file information.
- Analyzed the available dataset files and categories.

### Week 02 – Dataset Audit and Preprocessing

- Audited missing files and image-mask relationships.
- Checked image and mask dimensions.
- Verified image-mask pairing using the `linked_image` field.
- Resized MRI images and segmentation masks to 256 × 256.
- Implemented global Min-Max normalization using training data only.
- Calculated training minimum and maximum intensity values.
- Saved normalization statistics in JSON format.
- Applied the same saved statistics to training, validation and test images.

**Verified normalization statistics:**

| Parameter | Value |
|---|---:|
| Training minimum | 0.0 |
| Training maximum | 255.0 |
| Image dimensions | 256 × 256 |
| Normalized range | 0 to 1 |
| Data type | float32 |

### Week 03 – Dataset Exploratory Data Analysis (EDA)

The objective of Week 03 is to understand dataset distribution, mask characteristics and possible annotation anomalies before model development.

**Tasks:**

- Analyze tumor category frequencies.
- Calculate segmentation mask sizes and foreground pixel percentages.
- Generate mask-area histograms.
- Analyze MRI image intensity distributions.
- Investigate scanner metadata availability.
- Identify empty masks and unusual mask sizes.
- Visualize representative MRI images and segmentation masks.
- Manually review outlier slices and possible annotation anomalies.
- Document sampling decisions and any exclusions with reasons.

**Expected Deliverables:**

- Tumor category distribution report.
- Mask-area analysis and histograms.
- MRI intensity analysis.
- Empty-mask analysis.
- Representative MRI and mask visualizations.
- Annotation anomaly review report.
- Scanner metadata availability report.
- Sampling and exclusion decision documentation.

## Data Preprocessing

MRI images are resized using bilinear interpolation, while segmentation masks are resized using nearest-neighbor interpolation to preserve pixel labels.

### Global Min-Max Normalization

Normalization statistics are calculated using training images only.

Formula:

```text
Normalized Image = (Image - Training Minimum) /
                   (Training Maximum - Training Minimum)
```

The normalization statistics are saved in:

```text
dataset/processed/normalization_stats.json
```

The same saved training statistics are applied to training, validation and test images.

## Patient ID Limitation

The BRISC2025 dataset used in this project does not provide verified patient identifiers in the available manifest, filenames or inspected JPEG metadata.

Therefore:

- Unique image identifiers are used for image identification.
- Patient IDs are not artificially generated.
- Image-mask pairs are kept together during splitting.
- The official test set is kept separate.
- Patient-level separation cannot be guaranteed.
- This limitation is documented in the project reports.

The current evaluation should be interpreted as image-level evaluation, not patient-disjoint evaluation.

## Current Project Status

- [x] Week 01 – Dataset inventory
- [x] Week 02 – Dataset audit and preprocessing correction
- [x] Image-mask pairing investigation
- [x] Training-only Min-Max normalization
- [x] Saved normalization statistics
- [ ] Week 03 – Complete EDA and manual anomaly review

## Project Directory Structure

```text
MRI_Brain_Tumor_Segmentation/
│
├── dataset/
│   ├── BRISC2025/
│   ├── manifest.csv
│   ├── manifest.json
│   ├── processed/
│   └── splits/
│
├── notebooks/
│   ├── 01_dataset_inventory.ipynb
│   ├── 02_mri_dataset_audit.ipynb
│   ├── 03_image_mask_alignment.ipynb
│   ├── 04_data_splitting.ipynb
│   ├── 05_mri_preprocessing.ipynb
│   └── 07_dataset_eda.ipynb
│
├── models/
├── reports/
├── results/
├── src/
└── README.md
```

## Installation

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the project:

```bash
cd MRI_Brain_Tumor_Segmentation
```

Install dependencies:

```bash
pip install numpy pandas matplotlib pillow scikit-learn tensorflow jupyter
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

## Disclaimer

This project is developed for educational and research purposes. Its outputs are not intended for clinical diagnosis or medical decision-making.

## Author

**Bhagyashri Thombre**

MRI Brain Tumor Segmentation | Python | Deep Learning

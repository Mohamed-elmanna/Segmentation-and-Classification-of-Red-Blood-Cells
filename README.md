# Deep Learning Segmentation and Classification of Red Blood Cells Using a Large Multi-Scanner Dataset

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/segmentation_unet.ipynb)
[![arXiv](https://img.shields.io/badge/arXiv-2403.18468-b31b1b.svg)](https://arxiv.org/abs/2403.18468)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Official code repository for the preprint:

> **Deep Learning Segmentation and Classification of Red Blood Cells Using a Large Multi-Scanner Dataset**
> Mohamed Elmanna, Ahmed Elsafty, Yomna Ahmed, Muhammad Rushdi, Ahmed Morsy
> arXiv:2403.18468, 2024. [[Paper]](https://arxiv.org/abs/2403.18468) [[PDF]](https://arxiv.org/pdf/2403.18468)

## Overview

Digital pathology is being transformed by deep learning, high-performance computing, and large annotated datasets. This work introduces:

- A **large, multi-scanner red blood cell (RBC) image dataset**: 100K-RBC-PathOlogics, containing more than 100,000 RBC images across **8 classes**, collected from 4 different scanners and independently labeled/masked by two hematopathologists.
- A **two-stage deep learning pipeline**:
  1. **Segmentation** — a U-Net model that automatically segments individual RBCs from microscopy images.
  2. **Classification** — an EfficientNetB0 model (transfer learning, 5×2 cross-validation) that classifies each segmented RBC into one of 8 morphological classes.

The proposed model achieves an **IoU of 98.03%** for segmentation and an **average classification accuracy of 96.5%**, outperforming several prominent CNN baselines while maintaining a strong performance/computational-cost trade-off.

<p align="center">
  <img src="figures/pipeline_overview.png" width="800" alt="Two-stage segmentation and classification pipeline">
</p>

## Repository structure

```
.
├── notebooks/
│   ├── segmentation_unet.ipynb                 # U-Net RBC segmentation (8-class masks)
│   └── classification_efficientnetb0_5x2cv.ipynb  # EfficientNetB0 classification, 5x2 CV
├── figures/                                     # Paper figures used in this README
├── data/
│   └── README.md                                # Dataset description + access instructions
├── requirements.txt
├── LICENSE
└── README.md
```

## Results

### Segmentation (U-Net) — test set (20% of 100K-RBC-Mask-PathOlogics)

| Measure | Value |
|---|---|
| Sensitivity (SN) | 99.06% |
| Specificity (SP) | 99.89% |
| Precision (PPV) | 99.30% |
| F1-score | 99.18% |
| Accuracy | 99.77% |
| False positive rate (FPR) | 0.11% |
| IoU | 98.37% |

<p align="center">
  <img src="figures/segmentation_results_table.png" width="450" alt="U-Net segmentation performance table">
</p>

### Classification — model comparison

The proposed EfficientNetB0-based model was benchmarked against ResNet50, Xception, DenseNet121, MobileNetV3 (Small/Large), ConvNeXtTiny, ResNet50V2, and EfficientNetV2B0, comparing test accuracy / F1-score against inference time and model size.

<p align="center">
  <img src="figures/model_comparison_bubble.png" width="800" alt="Model comparison: accuracy and F1-score vs. inference time">
</p>

## Notebooks

Both notebooks were developed and run on **Google Colab** (GPU runtime recommended).

| Notebook | Description |
|---|---|
| [`segmentation_unet.ipynb`](notebooks/segmentation_unet.ipynb) | Trains/evaluates the U-Net model for automatic RBC segmentation from raw microscopy images (8-class masks, 80×80 patches). |
| [`classification_efficientnetb0_5x2cv.ipynb`](notebooks/classification_efficientnetb0_5x2cv.ipynb) | Trains/evaluates the EfficientNetB0 classifier on segmented RBC patches (80×80), 8-class classification with a 5×2 cross-validation scheme, plus ROC/confusion-matrix analysis and comparison against baseline CNNs. |

> Large training-log/plot outputs were trimmed from the committed notebooks to keep the repo lightweight. Re-run the cells (or open in Colab) to regenerate full outputs.

### Running the notebooks

1. Click the "Open in Colab" badge at the top of this README (or open a notebook directly from `notebooks/` on GitHub and choose **Open in Colab**).
2. Mount your Google Drive (the notebooks use `google.colab.drive`) and update the dataset paths to point to your local copy of the dataset (see [`data/README.md`](data/README.md)).
3. Select a GPU runtime: `Runtime → Change runtime type → GPU`.
4. Run cells top to bottom.

To run locally instead of Colab, install dependencies from `requirements.txt` and remove/replace the `google.colab` mount cell with local file paths.

## Dataset

The **100K-RBC-PathOlogics** dataset (100K+ RBC images, 8 classes, 4 scanners, masks + class labels from two hematopathologists) is not included in this repository due to its size. See [`data/README.md`](data/README.md) for details and access instructions.

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
pip install -r requirements.txt
```

## Citation

If you use this code or dataset, please cite the paper:

```bibtex
@article{elmanna2024rbc,
  title   = {Deep Learning Segmentation and Classification of Red Blood Cells Using a Large Multi-Scanner Dataset},
  author  = {Elmanna, Mohamed and Elsafty, Ahmed and Ahmed, Yomna and Rushdi, Muhammad and Morsy, Ahmed},
  journal = {arXiv preprint arXiv:2403.18468},
  year    = {2024},
  url     = {https://arxiv.org/abs/2403.18468}
}
```

## License

- **Code** in this repository is released under the [MIT License](LICENSE).
- The **paper** is distributed under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/), per arXiv.
- See [`data/README.md`](data/README.md) for dataset licensing/access terms.

## Contact

For questions about the paper or code, please open a GitHub issue, or refer to the corresponding author's contact details on the [arXiv page](https://arxiv.org/abs/2403.18468).

# Dataset — 100K-RBC-PathOlogics

This folder intentionally does not contain the raw dataset (100,000+ images would make the
repository unmanageable on GitHub). Instead, use this file to point users to where the data
actually lives.

## Description

- **Size:** 100,000+ red blood cell (RBC) images
- **Classes:** 8 RBC morphology classes
- **Sources:** 4 different microscope scanners (multi-scanner diversity)
- **Annotations:** Class labels *and* segmentation masks, created independently by two
  hematopathologists
- **Patch size used in experiments:** 80×80 pixels

## Access

> Fill this in with wherever you are hosting the dataset, for example:
- The 100K-RBC-PathOlOgics and 100K-RBC-MaskPathOlOgics datasets used in this work represent an early version of the recently published PathOlOgics_RBCs datasets in the following figshare link.
- figshare: `https://doi.org/10.6084/m9.figshare.24119511.v1`

## Expected local layout

The notebooks assume a Google Drive folder structure roughly like:

```
data/
├── images/            # raw RBC images per scanner
├── masks/              # segmentation masks (for U-Net training)
└── labels.csv          # class labels per image, used for classification
```

Update the path variables near the top of each notebook (where `google.colab.drive.mount(...)`
is called) to match your own dataset location before running.

## Citation

If you use the dataset, please cite the paper (see main [README](../README.md#citation)).

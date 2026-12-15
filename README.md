# Brain tumour segmentation on BraTS 2020

[Read the capstone report (PDF)](./Shyngys_Baizhan_Bachelor%27s_Capstone_Project.pdf)

How can a model label 99% of an MRI scan correctly and still miss most of a
tumour region? In the BraTS scans, most voxels belong to the background.
For my bachelor's project, I compared segmentation models using mean
intersection over union and separate Dice scores for the tumour core,
oedema and enhancing tumour.

The clearest example is on page 25. Attention U-Net scored 0.0704 on
enhancing tumour, while U-Net with a ResNet50 encoder scored 0.7590.
Overall accuracy hid that gap.

## Where to look

| Printed pages | Section |
| --- | --- |
| 10–11 | MRI sequences, labels and preprocessing |
| 12–18 | Model architectures, training and metrics |
| 19–24 | Validation results, per-class scores and example masks |
| 25–28 | Class imbalance, limitations and conclusions |

The PDF viewer counts six pages of front matter. Printed page 25 is page
31 in the viewer.

*A Comprehensive Comparative Study of Deep Learning Models for Biomedical
Image Segmentation*

Shyngys Baizhan, Nazarbayev University, April 2025

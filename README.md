# Brain tumour segmentation on BraTS 2020

[Read the capstone report (PDF)](./Shyngys_Baizhan_Bachelor%27s_Capstone_Project.pdf)

How can a model label 99% of an MRI scan correctly and still miss most of a
tumour region? In the BraTS scans, most voxels belong to the background.
For my bachelor's project, I compared segmentation models using mean
intersection over union and separate Dice scores for the tumour core,
oedema and enhancing tumour.

Page 25 illustrates the gap. Despite high overall accuracy, Attention
U-Net scored just 0.0704 on the enhancing tumour region.

[Explore the original training notebooks](https://github.com/soyelshyngys/Brain-Tumor-Segmentation-Research)
to inspect the masks and the saved validation output. One label differs
between the two records. Page 25 attributes the 0.7590 enhancing tumour
score to ResNet50 U-Net. In the saved notebooks that value appears in the
DeepLabV3+ run. The PDF preserves the report as submitted.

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

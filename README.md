# ARE-VIUNet: Attention Residual EfficientNet-Infused U-Net

Research implementation for brain-tumor segmentation from multi-modal brain MRI, provided as an executed Kaggle notebook.

**Original implementation:** `enhanced-are-viunet-attention-residual-efficientn(2).ipynb`  
**Notebook status:** Preserved as supplied. The documentation in this repository is separate from the notebook; it does not modify the original implementation.

## Overview

ARE-VIUNet combines an EfficientNetB0 encoder with a U-Net-style decoder, residual convolutional blocks, and attention-gated skip connections. The notebook processes 3D NIfTI MRI volumes into 2D sagittal slices and formulates segmentation as a binary tumor-region prediction task.

The three MRI input channels are:

1. T2-FLAIR
2. T1ce
3. T2

The notebook resizes slices to `128 × 128`, stacks the three modalities into a `128 × 128 × 3` input, and converts non-zero segmentation labels into a binary foreground mask of shape `128 × 128 × 1`.

## Repository contents

```text
ARE-VIUNet/
├── README.md
├── enhanced-are-viunet-attention-residual-efficientn(2).ipynb
└── docs/
    ├── architecture.md
    ├── methodology.md
    ├── data.md
    ├── reproducibility.md
    └── results.md
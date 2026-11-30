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
```

The notebook should be uploaded to this repository without editing its cells or outputs. The files under `docs/` describe the implementation as it appears in the notebook.

## Model design

- **Encoder:** EfficientNetB0 (`include_top=False`, `weights=None`)
- **Skip features:** `block2a_expand_activation`, `block3a_expand_activation`, `block4a_expand_activation`, and `block6a_expand_activation`
- **Bridge:** EfficientNetB0 `top_activation`
- **Decoder:** Four upsampling decoder blocks with attention-gated skip features and residual blocks
- **Output head:** Additional upsampling, 32-filter convolution, batch normalization, and a one-channel sigmoid output

See [Architecture](docs/architecture.md) for details.

## Dataset and preprocessing

The notebook points to the BraTS-Africa dataset on Kaggle. It reads NIfTI files, applies min-max normalization separately to each modality volume, extracts sagittal slices, resizes images to `128 × 128`, and skips slices whose original segmentation-mask sum is below 50. It loads the `95_Glioma` and `51_OtherNeoplasms` category folders.

The executed notebook reports arrays of:

- Images: `(9360, 128, 128, 3)`
- Binary masks: `(9360, 128, 128, 1)`

Dataset access and file layout are described in [Data](docs/data.md). Do not redistribute the dataset or patient data through this repository; follow the dataset's access terms.

## Training configuration recorded in the notebook

| Setting | Value |
|---|---|
| Input size | 128 × 128 × 3 |
| Output size | 128 × 128 × 1 |
| Encoder | EfficientNetB0, randomly initialized (`weights=None`) |
| Optimizer | Adam |
| Learning rate | 0.0001 |
| Loss | Dice loss + binary focal cross-entropy |
| Batch size | 4 |
| Maximum epochs | 100 |
| Split | `train_test_split`, 80% training / 20% validation, `random_state=42` |
| Precision policy | `mixed_float16` |
| Callbacks | Early stopping, reduce-on-plateau, best-checkpoint saving |
| Notebook environment | TensorFlow 2.19.0; Python 3.12.13 metadata |
| Kaggle accelerator metadata | NVIDIA Tesla T4 |

The notebook first defines a custom focal-loss function and later redefines `focal_loss` using `tf.keras.losses.BinaryFocalCrossentropy()`. The compiled model uses the later definition. This documentation reflects the executed notebook rather than rewriting it.

## Results recorded by the notebook

The `model.evaluate(X_val, y_val)` output reports:

| Metric | Recorded value |
|---|---:|
| Loss | 0.0359 |
| Dice coefficient | 0.9744 |
| IoU | 0.9531 |
| Precision | 0.9758 |
| Recall | 0.9769 |
| Binary accuracy | 0.9970 |

These are the notebook's reported validation results. They are not presented here as independent reproductions, external validation, patient-level estimates, or clinical evidence. See [Results and interpretation](docs/results.md).

## Running the notebook

1. Open the original notebook in Kaggle.
2. Add the BraTS-Africa dataset version used by the experiment, subject to its access conditions.
3. Enable a compatible GPU accelerator.
4. Run the notebook cells in order.

The dataset path in the notebook is Kaggle-specific. Re-running elsewhere requires making the dataset available and adapting the path in a separate working copy. The preserved original should remain unchanged.

The notebook installs `segmentation-models` and `nibabel` and imports TensorFlow, OpenCV, NumPy, pandas, Matplotlib, scikit-learn, tqdm, and Seaborn.

## Important scope and limitations

- This is a 2D slice-based binary segmentation implementation, not a 3D volumetric segmentation pipeline.
- The notebook performs a random split over extracted slices, not a documented patient-level split. Consequently, slices from the same patient may occur in both partitions. The reported validation metrics should be interpreted with this limitation in mind.
- The notebook's advanced classification report and ROC/precision-recall calculations flatten validation pixels; these are pixel-level analyses, not patient-level diagnostic evaluations.
- The notebook includes an error message for one patient folder whose T2 file is reported as empty. The reported final array shape is 9,360 slices.
- The results are research-experiment outputs and do not establish clinical readiness or suitability for diagnosis.

## Citation

**Researcher:** Samuel Ashagrre Guigsa ,Samuel Ashagrre Guigsa,Yohannes Abinet Worku,Wendimu Baye Messelle,Kelemework Kindie  Moges,Tesfahun Nurrie Mengestie,Alemitu Mersha Demsew,Mintesnot Abebe  Workneh .
we will add  citations of  the  ARE-VIUNet paper using its final published bibliographic information. Add the DOI, proceedings details, and publication status here once confirmed. Do not invent citation details.

## Contact

**Researcher:** Samuel Ashagrre Guigsa (Main Author)  
               

**GitHub:** https://github.com/samuelashu21  
**ORCID:** https://orcid.org/0009-0009-7201-7032

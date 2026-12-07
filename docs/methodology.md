# Methodology

This document describes the workflow implemented in the preserved Kaggle notebook.

## 1. Dataset loading

The notebook uses the BraTS-Africa dataset path configured in Kaggle and processes two category directories:

- `95_Glioma`
- `51_OtherNeoplasms`

For each patient folder, it searches for the T2-FLAIR (`*t2f*`), T1ce (`*t1c*`), T2 (`*t2w*`), and segmentation (`*seg*`) NIfTI files. NIfTI volumes are loaded using NiBabel.

The notebook logs an error for a patient folder where the T2 file is empty. It continues processing other folders.

## 2. MRI normalization

Each MRI modality volume is normalized independently using min-max normalization:

$$X_{norm} = \frac{X - X_{min}}{X_{max} - X_{min} + 10^{-8}}$$

## 3. Slice extraction and resizing

The notebook extracts sagittal slices by iterating over the first volume dimension. It uses corresponding slices from T2-FLAIR, T1ce, T2, and the segmentation volume.

Slices are skipped when the sum of the original segmentation slice is less than 50. The three image slices are resized to `128 × 128`; the segmentation slice is resized using nearest-neighbor interpolation.

The three MRI slices are stacked in the order T2-FLAIR, T1ce, T2. The image tensor is stored as `float32`.

## 4. Binary mask construction

The notebook converts the segmentation to a binary mask using:

$$y_{binary} = (y > 0)$$

A final channel dimension is added, resulting in a target shape of `128 × 128 × 1`.

## 5. Dataset partition

The notebook calls scikit-learn `train_test_split` with:

- `test_size=0.2`
- `random_state=42`

The resulting shapes printed by the notebook are:

- Training images: `(7488, 128, 128, 3)`
- Validation images: `(1872, 128, 128, 3)`

This split is applied after all 2D slices have been assembled. It is therefore a slice-level random split; the notebook does not implement patient-grouped partitioning.

## 6. Augmentation

A Keras Sequential augmentation object is defined with:

- Random horizontal flip
- Random rotation with factor `0.1`
- Random zoom with factor `0.1`

The notebook's `model.fit` call receives `X_train` and `y_train` directly. The augmentation object is defined separately and is not passed into that training call.

## 7. Objective function

The compiled model uses the sum of Dice loss and binary focal cross-entropy.

$$L_{combined} = L_{Dice} + L_{Focal}$$

The notebook initially defines a custom focal-loss function, then later redefines `focal_loss` using `tf.keras.losses.BinaryFocalCrossentropy()`. The later definition is the one referenced by the compiled `combined_loss`.

## 8. Optimization and callbacks

The model is compiled with Adam and learning rate `1e-4`. In the recorded run with the encoder backbone frozen, the network contains 17,862,456 (17.86M, 68.14 MB) total parameters—13,806,805 (52.67 MB) trainable and 4,055,651 (15.47 MB) non-trainable—superseding any earlier 21.05M reference from a different configuration. Metrics include Dice coefficient, IoU, Keras Precision, Keras Recall, and BinaryAccuracy.

Training uses batch size 4, maximum 100 epochs, and `shuffle=True`. Callbacks include:

- EarlyStopping monitoring `val_loss`, patience 8, restoring best weights
- ReduceLROnPlateau monitoring `val_loss`, factor 0.5, patience 3, minimum learning rate `1e-6`
- ModelCheckpoint saving `ARE_VIUNet.keras`, monitoring `val_dice_coef`, mode `max`, and saving only the best model

## 9. Evaluation and visualization

The notebook evaluates the model on `X_val` and `y_val`, prints loss and Dice, generates sample segmentation visualizations, saves `ARE_VIUNet_Final.keras`, and performs additional pixel-level analyses including a classification report, ROC curve, precision-recall curve, and confusion matrix.
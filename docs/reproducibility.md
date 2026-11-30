# Reproducibility Notes

## Environment recorded in the notebook

Notebook metadata and executed outputs report:

- Python kernel metadata: Python 3.12.13
- TensorFlow: 2.19.0
- Kaggle accelerator metadata: NVIDIA Tesla T4
- GPU output during execution: two Tesla T4 devices were listed
- Mixed precision policy: `mixed_float16`

The notebook installs:

```bash
pip install segmentation-models
pip install nibabel
```

It also imports TensorFlow/Keras, OpenCV, NumPy, pandas, Matplotlib, scikit-learn, tqdm, Seaborn, and NiBabel.

This is a record of the notebook environment, not a fully pinned dependency lockfile. Exact versions for every imported package are not specified in the notebook.

## Reproduction procedure

1. Use Kaggle or another compatible Python environment.
2. Obtain authorized access to the BraTS-Africa dataset.
3. Enable a compatible NVIDIA GPU.
4. Ensure the dataset is mounted at the path expected by the notebook, or adapt the path only in a separate working copy.
5. Execute the notebook sequentially.
6. Retain the generated training history, evaluation output, plots, and saved Keras model if the experiment is rerun.

## Saved model files

The notebook defines a best-model checkpoint named:

```text
ARE_VIUNet.keras
```

It also saves a final model named:

```text
ARE_VIUNet_Final.keras
```

The actual checkpoint files are not included in this documentation package.

## Reproducibility caveats visible in the notebook

- `train_test_split` is applied to extracted slices, not patient identifiers.
- The notebook defines an augmentation pipeline, but the shown `model.fit` call does not use it.
- The model's EfficientNetB0 encoder is instantiated with `weights=None`.
- The notebook uses mixed precision and a GPU-enabled Kaggle environment.
- The dataset path is environment-specific.
- The notebook logs an empty T2 file for one patient folder and continues.

These notes are included to make the existing experiment transparent. They do not change the original notebook.

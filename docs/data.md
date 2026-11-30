# Dataset and Data Handling

## Dataset source

The notebook's configured dataset path is:

```text
/kaggle/input/datasets/shahriyarhasib/brats-africa-dataset/BraTS-Africa Dataset/BraTS-Africa
```

It expects the following category folders beneath the dataset root:

```text
BraTS-Africa/
├── 95_Glioma/
│   └── patient folders/
└── 51_OtherNeoplasms/
    └── patient folders/
```

Within each patient folder, the notebook searches for NIfTI files matching these patterns:

- `*t2f*` — T2-FLAIR
- `*t1c*` — T1ce
- `*t2w*` — T2
- `*seg*` — segmentation mask

## Processing details

- NIfTI loading: NiBabel `nib.load(...).get_fdata()`
- Normalization: independent min-max normalization for each MRI volume
- Slice orientation: sagittal, using `volume[i, :, :]`
- Slice filtering: skip a slice if `np.sum(seg_slice) < 50`
- Image resize: OpenCV resize to `128 × 128`
- Mask resize: OpenCV nearest-neighbor interpolation
- Input channel order: T2-FLAIR, T1ce, T2
- Binary mask: all non-zero segmentation labels are mapped to foreground

## Recorded array sizes

The executed notebook reports:

| Array | Shape |
|---|---|
| MRI images | `(9360, 128, 128, 3)` |
| Binary masks | `(9360, 128, 128, 1)` |

The notebook logs one failed patient-folder read because the T2 NIfTI file is empty. The documentation preserves that fact rather than inferring a corrected patient count.

## Data access and responsible use

The dataset itself is not included in this code documentation package. Users must obtain it through the dataset's authorized Kaggle page and comply with the dataset license, access rules, and any applicable data-use conditions.

Do not commit MRI volumes, segmentation masks, patient identifiers, or other restricted data to a public repository. The repository should contain code and documentation only, unless redistribution is explicitly permitted.

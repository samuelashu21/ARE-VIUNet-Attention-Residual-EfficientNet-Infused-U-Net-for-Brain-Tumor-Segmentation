# ARE-VIUNet Architecture

## Summary

The notebook implements a segmentation network named ARE-VIUNet: Attention Residual EfficientNet-Infused U-Net. It uses EfficientNetB0 as the encoder and a custom U-Net-like decoder. Attention gates filter encoder skip features before concatenation, while residual blocks refine decoder representations.

## Input and output

- Input tensor: `128 × 128 × 3`
- Channels: T2-FLAIR, T1ce, T2
- Output tensor: `128 × 128 × 1`
- Output activation: sigmoid
- Task represented in the notebook: binary foreground/tumor-region segmentation

## Encoder

The encoder is instantiated as:

- `EfficientNetB0`
- `include_top=False`
- `weights=None`
- Input tensor connected to the model input

Therefore, the notebook does not load ImageNet pretrained weights; the encoder starts with randomly initialized weights.

The notebook obtains four skip tensors from these EfficientNetB0 layers:

1. `block2a_expand_activation`
2. `block3a_expand_activation`
3. `block4a_expand_activation`
4. `block6a_expand_activation`

The bridge tensor is taken from `top_activation`.

## Attention gate

For decoder gating tensor `g` and encoder skip tensor `s`, the notebook:

1. Applies a 1×1 convolution to `g`.
2. Applies a 1×1 convolution to `s`.
3. Adds the projected tensors and applies ReLU.
4. Applies a 1×1 convolution and sigmoid activation.
5. Multiplies the resulting attention map elementwise with `s`.

The gated skip tensor is concatenated with the upsampled decoder tensor.

## Residual block

The residual block applies two 3×3 convolutions with batch normalization; a ReLU follows the first convolution. The shortcut is projected with a 1×1 convolution. The main and shortcut paths are added, followed by ReLU.

## Decoder

Four decoder blocks are called with filter widths:

| Decoder block | Filters |
|---|---:|
| d1 | 512 |
| d2 | 256 |
| d3 | 128 |
| d4 | 64 |

Each decoder block upsamples its input, gates the corresponding skip tensor, concatenates the two tensors, and applies a residual block.

After the fourth decoder block, the notebook applies another 2× upsampling operation, a 32-filter 3×3 convolution with ReLU, batch normalization, and a one-filter 1×1 sigmoid output convolution. The output layer explicitly uses `dtype="float32"`.

## Conceptual flow

```text
Multi-modal MRI (128 × 128 × 3)
              |
       EfficientNetB0
          Encoder
              |
        Bridge feature
              |
     Upsampling decoder
              |
   Attention-gated skip joins
              |
     Residual refinement
              |
       Final upsampling
              |
       1 × 1 sigmoid
              |
 Binary tumor mask (128 × 128 × 1)
```

This diagram is a conceptual summary of the model-building function in the notebook, not a replacement implementation.

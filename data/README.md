# Where the digits come from

The [recipe and split fingerprints](../dataset.json) identify generated
examples. Each split cycles through 0–9 in order. The generator uses
Pillow 11.3.0 with FreeType 2.13.3 and the default font. It varies size,
position and stroke width on an 80 × 80 canvas.

| Set | Seed | Count | Use |
|---|---:|---:|---|
| Training | 42 | 1,200 | Update model weights |
| Validation | 43 | 200 | Choose rejection thresholds |
| Test | 44 | 300 | Evaluate once after decisions |

One block of ten out of every three blocks gets up to 4° rotation.
The rest get up to 23° rotation and horizontal shear up to 0.32 in either
direction. The provider calls these groups `printed` and `handwritten`.
Both are rendered. In the test set they contain 100 and 200 examples.
The generator downsamples to 16 × 16 with a box filter, scales intensities
to [−1, 1] and pads with six background pixels per side.

## Why the historical comparison stays partial

The authors trained on 7,291 handwritten and 2,549 printed digits. They
tested on 2,007 handwritten and 700 printed digits. The printed counts
sum to 3,249; the paper also mentions 3,349. Keep that discrepancy visible.
See [the paper, data description and §5](https://proceedings.neurips.cc/paper_files/paper/1989/file/53c3bce66e43be4f209556518c2fcb54-Paper.pdf).

A future study with real records needs permission, provenance, original
labels and checked split identities. Matching counts alone cannot establish
identity. Keep any new data in a separate approved study. Record font
licenses and hold out entire families for a new-font test. Do not upload
personal handwriting, mail or address images to this repository.

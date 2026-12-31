# SSL_Dense_Leopart

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-STEP 96x320 (pre-training unlabelled; linear segmentation probe, 19 classes) |
| Verdict | **pass** - converged, probe above random-init |
| Metric | seg-probe val mIoU (19 classes) = **0.2301** (reference: chance / trivial baseline = 0.1503) |
| Training loss, first 10 % → last 10 % | 3.69278 → 1.75982 |
| Compute | 0.042 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Leopart (Ziegler & Asano 2022) reduced: dense clustering - 64 prototypes, the momentum map of one view is assigned by Sinkhorn-Knopp (eps 0.05) and the matched cells of the other view predict it (swapped CE, tau 0.1). Workshop: ResNet-18 map instead of a ViT, no foreground focusing; pre-training 4000 steps x 32; probe 1500 steps, 5027 train / 2981 val frames; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ssl_dense.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ssl_dense.py --model leopart
python - <<'EOF'
import json; print(json.load(open("runs/sslb_leopart/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.

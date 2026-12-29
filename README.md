# WM_Latent_CSWM

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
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
| Data | simulated physics / synthetic video generated in code (seed 777) |
| Verdict | **pass** - converged, better than the reference |
| Metric | test Hits@1 (1-step, 100 candidates) = **0.7727** (reference: chance / trivial baseline = 0.6427) |
| Training loss, first 10 % → last 10 % | 0.28943 → 0.08287 |
| Compute | 0.003 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

C-SWM (Kipf et al. 2020): CNN object extractor (K 3 slots), object encoder MLP, action-conditioned GNN transition, contrastive hinge loss (margin 1, negatives = shuffled states); 800 train / 100 test sequences of 12 frames, point mass with actions; 5000 max steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b9.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b9.py --model cswm
python - <<'EOF'
import json; print(json.load(open("runs/wmb_cswm/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.

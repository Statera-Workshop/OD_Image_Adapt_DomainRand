# OD_Image_Adapt_DomainRand

**Phase 2 item `DomainRandomization` - S-verification (works + converges on simple data) on FashionLetters36**

Part of the Physical AI Spider Grid (PAI-SG) Phase 2 series of the Statera Working Group. This repository is at the **S level**: one setting, no tuning, seed 777 (other seeds where listed). It shows that the method runs and converges on the controlled data named above; it is not a benchmark, and differences smaller than the seed spread below are not evidence. The detailed verification (D) is added later.

## Status

| item | function (Taxonomy v0.8) | learning paradigm | evidence_level | S verdict (seed 777) | value |
|---|---|---|---|---|---|
| DomainRandomization | M01 perception.detection | supervised | from_scratch | pass | 0.579 mean over 11 seeds (range 0.499 - 0.635) |

## Method

CenterNet trained with random gamma, per-channel colour gains, low-frequency background patterns and background brightness; evaluated on clean FL36 and on the held-out FL36-C corruption (blur / noise / contrast / JPEG are not randomised).

Paper: Tobin et al., Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World, IROS 2017 (arXiv:1703.06907)

## Results (FL36 test, 1,024 images)

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| dr_rand | 777 | pass | mAP50_FL36_36cls | 0.635 | 7.861 -> 0.913 | 0.85 | map50_fl36c=0.000, sec_per_epoch=100.900, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s778 | 778 | pass | mAP50_FL36_36cls | 0.561 | 7.791 -> 0.934 | 0.83 | map50_fl36c=0.000, sec_per_epoch=99.300, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s779 | 779 | pass | mAP50_FL36_36cls | 0.593 | 7.461 -> 0.953 | 0.82 | map50_fl36c=0.001, sec_per_epoch=97.400, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s780 | 780 | pass | mAP50_FL36_36cls | 0.569 | 7.378 -> 0.955 | 0.88 | map50_fl36c=0.000, sec_per_epoch=104.300, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s781 | 781 | pass | mAP50_FL36_36cls | 0.596 | 7.777 -> 0.928 | 0.87 | map50_fl36c=0.002, sec_per_epoch=103.100, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s782 | 782 | pass | mAP50_FL36_36cls | 0.589 | 7.359 -> 0.937 | 0.86 | map50_fl36c=0.014, sec_per_epoch=102.900, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s783 | 783 | pass | mAP50_FL36_36cls | 0.611 | 7.628 -> 0.931 | 0.86 | map50_fl36c=0.000, sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s784 | 784 | pass | mAP50_FL36_36cls | 0.573 | 8.563 -> 0.961 | 0.86 | map50_fl36c=0.000, sec_per_epoch=102.500, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s785 | 785 | pass | mAP50_FL36_36cls | 0.499 | 7.484 -> 1.015 | 0.88 | map50_fl36c=0.000, sec_per_epoch=104.200, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s786 | 786 | pass | mAP50_FL36_36cls | 0.566 | 7.850 -> 0.951 | 0.88 | map50_fl36c=0.000, sec_per_epoch=104.300, peak_vram_gb=0.840, params=14434489 |
| dr_rand_s787 | 787 | pass | mAP50_FL36_36cls | 0.577 | 7.688 -> 0.949 | 0.87 | map50_fl36c=0.000, sec_per_epoch=103.500, peak_vram_gb=0.840, params=14434489 |

Reference - fp32 reference:

| run | seed | S verdict | metric | value | loss first 10 % -> last 10 % | GPU-h | details |
|---|---|---|---|---|---|---|---|
| base_fp32 | 777 | pass | mAP50_FL36_36cls | 0.578 | 7.828 -> 0.908 | 0.83 | sec_per_epoch=98.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s778 | 778 | pass | mAP50_FL36_36cls | 0.607 | 7.858 -> 0.893 | 0.83 | sec_per_epoch=98.800, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s779 | 779 | pass | mAP50_FL36_36cls | 0.587 | 7.513 -> 0.915 | 0.81 | sec_per_epoch=97.000, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s780 | 780 | pass | mAP50_FL36_36cls | 0.591 | 7.302 -> 0.915 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s781 | 781 | pass | mAP50_FL36_36cls | 0.640 | 7.760 -> 0.852 | 0.86 | sec_per_epoch=102.600, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s782 | 782 | pass | mAP50_FL36_36cls | 0.568 | 7.293 -> 0.925 | 0.84 | sec_per_epoch=100.500, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s783 | 783 | pass | mAP50_FL36_36cls | 0.601 | 7.605 -> 0.879 | 0.84 | sec_per_epoch=100.400, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s784 | 784 | pass | mAP50_FL36_36cls | 0.605 | 8.330 -> 0.880 | 0.85 | sec_per_epoch=100.900, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s785 | 785 | pass | mAP50_FL36_36cls | 0.450 | 7.577 -> 1.039 | 0.87 | sec_per_epoch=103.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s786 | 786 | pass | mAP50_FL36_36cls | 0.610 | 7.803 -> 0.861 | 0.86 | sec_per_epoch=102.300, peak_vram_gb=0.840, params=14434489 |
| base_fp32_s787 | 787 | pass | mAP50_FL36_36cls | 0.588 | 7.635 -> 0.921 | 0.85 | sec_per_epoch=101.900, peak_vram_gb=0.840, params=14434489 |

S verdict rule: completed; training loss of the last 10 % of the steps <= 0.8 x the first 10 % (1.05 for a fine-tune that starts from a converged model, 0.95-1.0 for adaptation); value >= the job's minimum (stored in `results/<run>/result.json`). `loss.jsonl` holds every step.

## Weights (Release v1.0)

| file | run | SHA-256 |
|---|---|---|
| dr_rand_model.pth | dr_rand | `74ba8d3331500ae37512a81dd621089fd8977ba97d0ff5b48add323b0ef12e6e` |

## Reproduce

```bash
git clone https://github.com/Statera-Workshop/OD_Image_1-Stage_CenterNet od_repo && git -C od_repo checkout f323948   # FL36 generator + detector code
export P2_ROOT=$PWD/p2 P2_OD_REPO=$PWD/od_repo   # FL36: generate with od_repo/data_processing_fl36.py into $P2_ROOT/datasets
cd code && python data_prep.py fl36c && python data_prep.py semseg   # derived FL36-C / FL36_SemSeg
python det_train.py --method dr --name dr_rand --epochs 30 --lr 0.0001
```

Environment of the results: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4, torchvision 0.20.1. Detector, data, loss, post-processing and mAP50 come unchanged from Statera-Workshop/OD_Image_1-Stage_CenterNet (commit f323948); `code/` adds only the method and the per-step loss log.

## Limitations

- S level: one seed per row, no hyper-parameter search, short schedules (CenterNet 30 epochs; official 140).
- The data are small and controlled; nothing here is a robot, Jetson or driving-stack result.
- Laptop GPU numbers (time, memory) are for reference only.

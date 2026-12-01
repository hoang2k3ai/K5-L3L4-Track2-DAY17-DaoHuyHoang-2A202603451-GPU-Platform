# OPTIMISE — các lượt đo S1

Nút thắt trước sửa: compute-bound, `move+compute = 37.26 ms` so với `data wait = 13.41 ms`; bằng chứng `results/s1/profile_baseline_summary.json`.

Mỗi dòng: tag — nút thắt trước sửa → đổi đúng 1 thứ → số trước/sau → tại sao.

| tag | đổi gì | train img/s | loss_tail | infer img/s | p95 ms | cold s | agreement | tại sao |
|---|---|---:|---:|---:|---:|---:|---:|---|
| baseline | — | 711.0 | 1.943 | 2176.3 | 5.45 | 0.122 | 1.000 | *(dòng bạn đã viết)* |
| amp_infer | autocast fp16 | 242.3 | 1.839 | 427.6 | 45.40 | 1.39 | 1.000 | *(chưa điền — lượt không giúp ích)* |
| batch64_infer | `INFER_BATCH 16→64` | 643.8 | 1.844 | 2843.3 | 9.18 | 0.245 | 1.000 | *(chưa điền)* |
| batch64_train | `BATCH_SIZE 16→64` | 829.6 | 1.637 | 2006.0 | 15.36 | 0.514 | 1.000 | *(chưa điền)* |
| infer_batch128 | `INFER_BATCH 64→128` | 1270.4 | 1.643 | 2847.8 | 16.74 | 0.171 | 1.000 | *(chưa điền)* |
| channels_last | `.to(memory_format=channels_last)` + input contiguous | 1314.1 | 1.619 | 2918.1 | 15.98 | 0.187 | 1.000 | *(chưa điền)* |
| bf16_cl | autocast bf16 | 1356.7 | 1.662 | 4227.4 | 8.51 | 0.345 | 0.996 | *(chưa điền)* |
| **bf16_cl_256** (export) | `INFER_BATCH 128→256` | 1279.8 | 1.675 | **4591.6 = 2.11×** | 15.17 | 0.274 | 0.9955 | *(chưa điền)* |

Tag được export: `bf16_cl_256` → `results/s1.json` (`X_gpu_img_s = 4591.629642700303`, `T_cold_s = 0.27377339999657124`).

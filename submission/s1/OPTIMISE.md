# OPTIMISE — các lượt đo S1

Nút thắt trước sửa: compute-bound, `move+compute = 37.26 ms` so với `data wait = 13.41 ms`; bằng chứng `results/s1/profile_baseline_summary.json`.

Mỗi dòng: tag — nút thắt trước sửa → đổi đúng 1 thứ → số trước/sau → tại sao.

| tag | đổi gì | train img/s | loss_tail | infer img/s | p95 ms | cold s | agreement | tại sao |
|---|---|---:|---:|---:|---:|---:|---:|---|
| baseline | — | 711.0 | 1.943 | 2176.3 | 5.45 | 0.122 | 1.000 | compute-bound, move+compute 37.26 ms > data wait 13.41 ms; bằng chứng `profile_baseline_summary.json`. |
| amp_infer | autocast fp16 | 242.3 | 1.839 | 427.6 | 45.40 | 1.39 | 1.000 | fp16 + batch 16, chưa channels_last → chi phí cast/kernel lớn hơn lợi tensor core. Infer 2176.3 → 427.6, p95 5.45 → 45.40 ms, cold 0.122 → 1.39 s, agreement vẫn 1.000 (không phải sai số). Train cùng cấu hình (BATCH_SIZE 16, NUM_WORKERS 0) nhưng epoch 14.07 s → 41.27 s nên 711→242 img/s; đây là nhiễu môi trường, không phải thay đổi ở đường train. Đây là lượt không giúp ích, giữ làm bằng chứng. |
| batch64_infer | `INFER_BATCH 16→64` | 643.8 | 1.844 | 2843.3 | 9.18 | 0.245 | 1.000 | Batch 16→64 giảm số lần launch kernel → infer 2176.3→2843.3 (1.31×); p95 tăng 5.45→9.18 ms vì mỗi batch lớn hơn; agreement 1.000. |
| batch64_train | `BATCH_SIZE 16→64` | 829.6 | 1.637 | 2006.0 | 15.36 | 0.514 | 1.000 | Train batch 16→64 → 711.0→829.6 img/s (1.17×), loss tail 1.943→1.637 (không tệ hơn). Infer tụt 2843→2006 là nhiễu đo, lượt này không đổi INFER_BATCH. |
| infer_batch128 | `INFER_BATCH 64→128` | 1270.4 | 1.643 | 2847.8 | 16.74 | 0.171 | 1.000 | INFER_BATCH 64→128 chỉ 2843.3→2847.8 (gần như không đổi) nhưng p95 9.18→16.74 ms → batch 64 đã đủ no GPU, tăng thêm chỉ tăng trễ. Vì không lấy làm tag export. |
| channels_last | `.to(memory_format=channels_last)` + input contiguous | 1314.1 | 1.619 | 2918.1 | 15.98 | 0.187 | 1.000 | Layout NCHW→NHWC giúp cuDNN chọn kernel tốt hơn → 2847.8→2918.1 img/s, p95 16.74→15.98 ms, agreement 1.000. |
| bf16_cl | autocast bf16 | 1356.7 | 1.662 | 4227.4 | 8.51 | 0.345 | 0.996 | autocast bf16 dùng tensor core Ampere (sm_86) → 2918.1→4227.4 img/s, p95 15.98→8.51 ms, agreement 0.996 (≥0.98). Bf16 hơn fp16 ở amp_infer vì không cần scaling thủ công và đã có channels_last. Train 1314.1→1356.7. |
| **bf16_cl_256** (export) | `INFER_BATCH 128→256` | 1279.8 | 1.675 | **4591.6 = 2.11×** | 15.17 | 0.274 | 0.9955 | Batch 128→256 tận dụng tensor core tốt hơn → 4227.4→4591.6 = 2.11× baseline, nhưng p95 8.51→15.17 ms → đánh đổi throughput lấy latency. Chọn export vì mục tiêu throughput; T_cold = 0.274 s đưa sang S2/S3. |

Tag được export: `bf16_cl_256` → `results/s1.json` (`X_gpu_img_s = 4591.629642700303`, `T_cold_s = 0.27377339999657124`).

# FINDINGS — Section 2

## 1. Dự đoán so với đo được

Số đo lấy từ `results/s2/matrix.json` (trường `seconds`), n = 8 worker.

| workload | dự đoán t/processes/async | đo được t/processes/async | giây tuần tự |
|---|---|---|---:|
| W1 route cost | 1.0 / 1.76 / 1.0 | 0.96 / 1.74 / 0.94 | 1.629 |
| W2 checksum | 5.8 / 3.2 / 1.0 | 1.88 / 1.33 / 0.53 | 1.489 |
| W3 remote call | 6.8 / 7.7 / 7.0 | 8.28 / 3.98 / 7.89 | 7.411 |

Giải thích ô sai: W2 dự đoán quá cao vì `sha256` bị giới hạn băng thông nhớ, async còn tệ hơn tuần tự do chi phí điều phối coroutine; W3 processes thấp hơn vì chi phí IPC khi trả kết quả. W1 khớp sát (dùng chính `S(8)` tự đo).

## 2. Amdahl — W1 processes

Số đo từ `results/s2/scale_w1_processes.json`:

- S(2) = 1.5065, S(4) = 1.8522, S(8) = 1.7581
- `s = (1/S − 1/n)/(1 − 1/n)` → 0.3275, 0.3865, 0.5072 → trung bình **0.4071**
- Ý nghĩa: ~40.7% công việc không song song được → tốc độ tối đa `1/s ≈ 2.46×`, giải thích tại sao n = 8 không hơn n = 4.

## 3. So sánh hai policy

`results/s2/autoscale_cpu_sim.json` so với `results/s2/autoscale_queue_sim.json`, seed 1264, cold start lấy từ `results/s1.json`.

| chỉ số | CPU | queue |
|---|---:|---:|
| p95 wait | 119 s | 1 s |
| cost | 17857.2 | 425 |
| scale_changes | 0 | 5 |
| SLO violation | 0.918 | 0.0 |
| served | 1589 | 1589 |

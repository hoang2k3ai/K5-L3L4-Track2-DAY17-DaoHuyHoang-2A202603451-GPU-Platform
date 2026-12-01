# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Đào Huy Hoàng
- MSSV: 2A202603451
- Lớp: H201
- Email: 26ai.hoangdh@vinuni.edu.vn
- Link repo bài nộp: https://github.com/hoang2k3ai/K5-L3L4-Track2-DAY17-DaoHuyHoang-2A202603451-GPU-Platform
- Ngày học Day17 theo lịch lớp: 12/01/2026
- Môi trường S1 và laptop S2: S1 = RTX 2050 local, S2 = laptop Windows 11
- Nguồn S1: số đo thật

## 2. Tóm tắt cách làm

CP1 setup env/data; S1 profile compute-bound rồi 7 tag, tốt nhất `bf16_cl_256` 2.11×, export `s1.json`; S2 commit predictions `282ca6b` trước matrix, sửa 4 file code, shard 0 trùng / imbalance 1.03×, queue p95 1 s / cost 425; S3 chọn LogiX-VN + 3 manifest; `status 14/14`, `grade 67/67`, chưa làm bonus.

## 3. Kết quả và bằng chứng

### S1 — GPU

Dẫn đến [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md) và [s1.json](../../results/s1.json). Tag baseline 2176.3 img/s; 7 tag tối ưu; tag được export là `bf16_cl_256` (4591.6 img/s = 2.11×). Raw benchmark tại `results/s1/bench_*.json`, profile tại `results/s1/profile_baseline_summary.json`. Lượt không giúp ích `amp_infer` (427.6 img/s) được giữ lại và giải thích trong OPTIMISE.

### S2 — Cụm worker

Dẫn đến [dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json). Commit lưu dự đoán trước matrix: `282ca6b`. Bằng chứng gồm: spawn, matrix 12/12 ô, scale W1 (`S(8)=1.76`), shard 6000 kiện / 0 trùng / imbalance 1.03×, và so sánh CPU (p95 119 s, cost 17857.2) với queue (p95 1 s, cost 425).

### S3 — Thiết kế scale

Dẫn đến [design.yaml](../../submission/s3/design.yaml), [DESIGN.md](../../submission/s3/DESIGN.md) và từng manifest: [01-gpu-inference.yaml](../../submission/s3/manifests/01-gpu-inference.yaml), [02-cpu-ingress.yaml](../../submission/s3/manifests/02-cpu-ingress.yaml), [03-autoscaling.yaml](../../submission/s3/manifests/03-autoscaling.yaml). Ứng dụng chọn là LogiX-VN; tám câu hỏi được trả lời trong `DESIGN.md` mục 1–8.

## 4. Quyết định kỹ thuật

`4591.63 img/s` — đo bằng `python -X utf8 run.py s1 bench --tag bf16_cl_256` trên RTX 2050, field `infer.img_s` trong `results/s1/bench_bf16_cl_256.json`, đơn vị ảnh/giây; đổi `INFER_BATCH 256→128` → 2847.8; bỏ autocast → 2918.1.

## 5. Khó khăn và cách xử lý

`ProcessPoolExecutor` không có `starmap` (AttributeError) → `ex.map(fn, *zip(*tasks))`; `hash()` random giữa process → dùng `sha256`; `UnicodeEncodeError: 'charmap'` trên Windows → dùng `python -X utf8`.

## 6. Tự đánh giá

CP1–CP5 đạt, script 67/67 (TA 33 + bonus 10 chưa chấm); AI dùng để giải thích khái niệm, gợi ý code, chạy lệnh kiểm chứng, dọn format; phần tự làm là dự đoán, phân tích và chọn thiết kế.

## 7. Tài liệu tham khảo

CIFAR-10 từ [cave.cs.toronto.edu](https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz), tài liệu lab.

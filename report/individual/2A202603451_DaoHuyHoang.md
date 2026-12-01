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

*(phần bạn tự viết — hiện vẫn là câu hướng dẫn chưa được thay)*

## 3. Kết quả và bằng chứng

### S1 — GPU

Dẫn đến [STACK.md](../../submission/s1/STACK.md), [OPTIMISE.md](../../submission/s1/OPTIMISE.md) và [s1.json](../../results/s1.json). Ghi tag baseline, các tag tối ưu, tag được export và đường dẫn raw benchmark/profile tương ứng. Giải thích thay đổi không giúp ích trong OPTIMISE bằng số của chính mình.

### S2 — Cụm worker

Dẫn đến [dự đoán ban đầu](../../submission/s2/predictions.yaml), [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json). Commit lưu dự đoán trước matrix: `282ca6b`. Chỉ ra bằng chứng spawn, matrix, scaling, shard và so sánh hai policy.

### S3 — Thiết kế scale

Dẫn đến [design.yaml](../../submission/s3/design.yaml), [DESIGN.md](../../submission/s3/DESIGN.md) và từng manifest: [01-gpu-inference.yaml](../../submission/s3/manifests/01-gpu-inference.yaml), [02-cpu-ingress.yaml](../../submission/s3/manifests/02-cpu-ingress.yaml), [03-autoscaling.yaml](../../submission/s3/manifests/03-autoscaling.yaml). Ghi ứng dụng được chọn và vị trí trả lời tám câu hỏi.

## 4. Quyết định kỹ thuật

`4591.63 img/s`: đo bằng `s1 bench --tag bf16_cl_256`, đơn vị ảnh/giây, đổi batch/autocast thì về ~2848/~2918 img/s.

## 5. Khó khăn và cách xử lý

`ProcessPoolExecutor` không có `starmap` → dùng `ex.map(fn, *zip(*tasks))`; `hash()` không ổn định → `sha256`.

## 6. Tự đánh giá

Ước tính 67/67 điểm script, phân biệt với 33 điểm TA; công cụ AI dùng để gợi ý code, chạy lệnh, kiểm chứng checker — phần phân tích tự viết.

## 7. Tài liệu tham khảo

CIFAR-10 từ `cave.cs.toronto.edu`, tài liệu lab.

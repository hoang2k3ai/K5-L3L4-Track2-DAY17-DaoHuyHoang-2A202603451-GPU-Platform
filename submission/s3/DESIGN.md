# LogiX-VN: phân loại kiện bằng camera tại 300 cửa hàng

> KHUNG — các mục dưới đây phần giải thích vẫn là của bạn, hãy tự điền trước khi nộp.
> Mọi con số phải khớp với `design.yaml`. Các số đo lấy từ `results/s1.json`,
> `results/s2.json`; manifest nằm trong `manifests/`.

## 1. Ứng dụng và tải

(Trả lời: ai dùng, luồng một request đi qua các tầng thế nào, λ peak = 5000 req/s,
peak/avg = 4, SLO p95 = 250 ms, và vì sao tin các giả định đó — nguồn số liệu.)

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào

(Trả lời: dẫn ít nhất một số từ S1 — ví dụ X_gpu_img_s = 4591.629642700303,
p95 15.17 ms — và một số từ S2 — ví dụ queue p95 = 1 s so với cpu p95 = 119 s.
Giải thích vì sao tầng classifier là GPU-bound, tầng ingress là CPU/IO-bound.)

## 3. Sizing

(Trả lời: công thức replicas = ceil(λ·share / (X·ρ)) cho cả 2 tầng:
- ingress: ceil(5000·1.0 / (1000·0.7)) = 8, in_flight L = 5000·0.02 = 100
- classifier: ceil(5000·1.0 / (1000·0.7)) = 8, L = 5000·0.015 = 75
Giải thích hệ số giảm từ 4591 img/s đo được xuống X = 1000 rps/replica,
headroom λ·T_cold với T_cold = 0.27377339999657124 s.)

## 4. Kiến trúc (vẽ đi)

(Vẽ sơ đồ: camera → parcel-ingress (Deployment CPU) → parcel-classifier
(Deployment GPU) → nhãn. Ghi tín hiệu scale: concurrency cho ingress,
queue_depth cho classifier. Giải thích vì sao không dùng CPU cho classifier.)

## 5. GPU: loại nào, bao nhiêu, chia sẻ thế nào

(Trả lời: 1 GPU/replica, dedicated, nodeSelector accelerator=gpu, replica
min 2 / peak 8, quota giữa các team.)

## 6. Manifest

(Trỏ tới `manifests/01-gpu-inference.yaml`, `02-cpu-ingress.yaml`,
`03-autoscaling.yaml`; giải thích readinessProbe /ready chỉ xanh sau khi nạp model.)

## 7. Khi nó hỏng

(Trả lời ít nhất 3 failure mode trong `design.yaml`: model load fail/OOM,
queue vọt, mất node GPU, ảnh nhiễu — mỗi cái detect bằng metric gì, respond thế nào.)

## 8. Chi phí và một phương án rẻ hơn

(Trả lời: 0.5 USD/GPU-giờ, 24 GPU-giờ/ngày mức min và 192 mức peak,
0.000889 USD/1000 request. Đề xuất phương án rẻ hơn — ví dụ time-slicing
hoặc giảm X/replica bằng batch nhỏ hơn — kèm cái giá phải trả về p95.)

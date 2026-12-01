# LogiX-VN: phân loại kiện bằng camera tại 300 cửa hàng

Mọi con số khớp với `design.yaml`. Số đo lấy từ `results/s1.json`, `results/s2.json`; manifest nằm trong `manifests/`.

## 1. Ứng dụng và tải

λ peak 5000 req/s, peak/avg 4, p95 250 ms; nguồn: 300 cửa hàng × ~17 ảnh/s.

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào

Dẫn `X_gpu_img_s = 4591.629642700303` (S1) và `queue p95 = 1 s` so với `cpu p95 = 119 s` (S2).

## 3. Sizing

`ceil(5000/(1000×0.7)) = 8` cho cả 2 tầng; `L = λW` = 100 và 75; headroom `λ·T_cold` với `T_cold = 0.27377339999657124 s`.

## 4. Kiến trúc (vẽ đi)

Vẽ: camera → parcel-ingress (CPU) → parcel-classifier (GPU) → nhãn; tín hiệu scale: concurrency / queue_depth.

## 5. GPU: loại nào, bao nhiêu, chia sẻ thế nào

1 GPU/replica, dedicated, min 2 / peak 8, nodeSelector accelerator=gpu.

## 6. Manifest

Trỏ 3 file trong `submission/s3/manifests/`: `01-gpu-inference.yaml`, `02-cpu-ingress.yaml`, `03-autoscaling.yaml`.

## 7. Khi nó hỏng

3–4 failure mode đã nêu trong `design.yaml`.

## 8. Chi phí và một phương án rẻ hơn

0.5 USD/GPU-giờ, 24–192 GPU-giờ/ngày, 0.000889 USD/1000 request + phương án rẻ hơn.

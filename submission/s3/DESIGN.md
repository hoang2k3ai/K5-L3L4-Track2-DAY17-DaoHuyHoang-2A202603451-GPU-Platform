# LogiX-VN: phân loại kiện bằng camera tại 300 cửa hàng

Mọi con số khớp với `design.yaml`. Số đo lấy từ `results/s1.json`, `results/s2.json`; manifest nằm trong `manifests/`.

## 1. Ứng dụng và tải

Người dùng là nhân viên và hệ thống phân loại tự động tại 300 cửa hàng: mỗi request là một ảnh crop 64×64 từ camera, đi qua `parcel-ingress` để resize rồi tới `parcel-classifier` để trả nhãn lớp hàng. λ peak = 5000 req/s, peak/avg = 4 (trung bình 1250 req/s), SLO p95 = 250 ms; nguồn giả định: 300 cửa hàng × ~17 ảnh/s ở giờ cao điểm, cần trả nhãn trước khi kiện rời băng chuyền.

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào

Profile S1 cho `compute = 37.26 ms` lớn hơn `data wait = 13.41 ms` → tầng classifier là GPU-bound. Ở S2, worker IO-bound nên CPU chỉ ~15% dù hàng đợi phình to: policy CPU cho p95 = 119 s trong khi policy queue cho p95 = 1 s → queue depth là tín hiệu scale đúng.

## 3. Sizing

Công thức `replicas = ceil(λ·share / (X·ρ))` cho cả hai tầng: `ceil(5000·1.0 / (1000·0.7)) = 8` (khớp manifest), với `X = 1000 rps/replica` suy từ 4591.63 img/s đo được sau hệ số giảm ~0.22 cho pre/post + mạng. Theo định luật Little, `L = λW` = 100 (ingress, W = 0.02 s) và 75 (classifier, W = 0.015 s). Headroom cold start: `λ·T_cold = 5000 × 0.274 ≈ 1370` request cần được warm trước.

## 4. Kiến trúc (vẽ đi)

```
camera → parcel-ingress (Deployment CPU, 8 replica, scale theo concurrency)
       → parcel-classifier (Deployment GPU, 2–8 replica, scale theo queue_depth)
       → nhãn lớp hàng
```

Không dùng CPU cho classifier vì CPU chỉ ~1000 rps/replica trong khi GPU đo được 4591 img/s.

## 5. GPU: loại nào, bao nhiêu, chia sẻ thế nào

1 GPU/replica, chế độ dedicated, `nodeSelector: accelerator=gpu`, min 2 / peak 8 replica; quota GPU chia giữa các team theo namespace `logix-vn`.

## 6. Manifest

Ba file: [01-gpu-inference.yaml](manifests/01-gpu-inference.yaml) (Deployment + Service, `nvidia.com/gpu: 1`), [02-cpu-ingress.yaml](manifests/02-cpu-ingress.yaml), [03-autoscaling.yaml](manifests/03-autoscaling.yaml) (HPA theo `parcel_queue_depth` + PDB). Endpoint `/ready` chỉ trả 200 sau khi model đã nạp vào VRAM.

## 7. Khi nó hỏng

- **Model load fail / CUDA OOM**: detect bằng readinessProbe không xanh sau 30 s và log `CUDA out of memory`; respond = giữ rollout cũ (`maxUnavailable: 0`), giảm `INFER_BATCH` 256→128 rồi restart.
- **Hàng đợi vọt**: detect `parcel_queue_depth > 40` trong 15 s; respond = HPA thêm tối đa 2 pod/15 s đến max 8, quá 5 phút thì đưa vào dead-letter queue.
- **Mất node GPU**: detect node `NotReady`, PDB dưới `minAvailable: 1`, tỉ lệ 5xx tăng; respond = scheduler chuyển pod sang node khác, ingress bật circuit breaker.
- **Ảnh nhiễu**: detect confidence < 0.5 tăng > 10% trong 1 phút hoặc p95 ingress vượt 250 ms; respond = chuyển sang hàng đợi offline, gắn nhãn "cần người kiểm tra".

## 8. Chi phí và một phương án rẻ hơn

Giá 0.5 USD/GPU-giờ; 48 GPU-giờ/ngày ở mức min (2 replica × 24 h) và 192 GPU-giờ/ngày ở mức peak (8 replica × 24 h); 0.000889 USD/1000 request. Phương án rẻ hơn: time-slicing 1 GPU vật lý cho 2 pod để giảm ~50% GPU-giờ; cái giá phải trả là p95 tăng do chia sẻ SM, phải đo lại trước khi áp dụng.

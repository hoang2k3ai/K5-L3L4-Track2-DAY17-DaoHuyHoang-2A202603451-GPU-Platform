# STACK — môi trường GPU của bạn

## 1. Chuỗi phần mềm/phần cứng trên máy bạn

RTX 2050 (sm_86, 4096 MiB) → driver 610.78 → CUDA 12.1 → cuDNN 90100 → PyTorch 2.5.1+cu121 → torchvision 0.20.1+cu121 → pipeline.py

Trường đối chiếu từ `results/env.json`: `nvidia_smi.name`, `nvidia_smi.driver`, `nvidia_smi.memory`, `capability: [8,6]`, `torch_cuda: "12.1"`, `cudnn: 90100`, `torch: "2.5.1+cu121"`.

## 2. Câu hỏi 1

Wheel PyTorch build cho CUDA mới hơn mức driver hỗ trợ thì báo lỗi gì, và lỗi đó nằm ở tầng nào?

Lỗi dạng `CUDA driver version is insufficient for CUDA runtime version` (hoặc `cuda.is_available() == False`) → nằm ở tầng **CUDA runtime/driver API**, lỗi trước khi kernel được launch.

## 3. Câu hỏi 2

Một image chỉ build cho `sm_90` chạy trên GPU của bạn (`sm_86`) sẽ ra sao?

Lỗi `no kernel image is available for execution on the device` → nằm ở tầng **sinh mã PTX/SASS lúc launch kernel**, vì image biên dịch cho `sm_90` không có SASS cho `sm_86`.

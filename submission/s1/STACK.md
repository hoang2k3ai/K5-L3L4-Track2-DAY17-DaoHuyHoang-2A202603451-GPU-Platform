# STACK — môi trường GPU của bạn

> Tự điền phần trong ngoặc vuông. Không dùng AI viết hộ phần giải thích; hãy đối chiếu với `results/env.json` và tự kiểm chứng.

## 1. Chuỗi phần mềm/phần cứng trên máy bạn

(Điền chuỗi từ phần cứng đến framework, ví dụ các tầng: GPU → driver → CUDA/ROCm runtime → cuDNN → PyTorch → torchvision → pipeline. Ghi số liệu lấy từ `results/env.json`: tên GPU, compute capability, driver, torch_cuda, cudnn, torch, torchvision.)

```
[ phần cứng ] → [ driver ] → [ CUDA runtime ] → [ cuDNN ] → [ PyTorch ] → [ torchvision ] → [ pipeline.py ]
```

## 2. Câu hỏi 1

Wheel PyTorch build cho CUDA mới hơn mức driver hỗ trợ thì báo lỗi gì, và lỗi đó nằm ở tầng nào?

(Trả lời của bạn, kèm tên tầng và lý do.)

## 3. Câu hỏi 2

Một image chỉ build cho `sm_90` chạy trên GPU của bạn (`sm_86`) sẽ ra sao?

(Trả lời của bạn, kèm tên tầng và lý do.)

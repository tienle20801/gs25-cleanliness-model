# gs25-cleanliness-model

Client-side ONNX classifier (`mobilenet_v3_small_probe`, 3.57 MB FP32) for GS25 Cleanliness Report 9-slot auto-routing in Google Slides.

- **Input**: `input` — `float32[1, 3, 224, 224]` (RGB, scaled `0..1`, ImageNet normalized `mean=[0.485, 0.456, 0.406]`, `std=[0.229, 0.224, 0.225]`)
- **Output**: `logits` — `float32[1, 9]` over `["cuangoai", "cuatrong", "counter", "gam", "quay", "kho", "tumat", "giaymattruoc", "giaymatsau"]`

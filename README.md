# GS25 cleanliness classifier · V2

Browser inference for nine report categories. MobileNetV3-Small features feed a linear classifier and a weighted vote over the three nearest of 18 class prototypes. Prototypes are averages, not individual images. No source photos, user corrections or training manifest are included in this repository.

- `input`: RGB Float32 `[1, 3, 224, 224]`. Resize the whole frame, divide by 255 and apply per-channel ImageNet mean `[0.485, 0.456, 0.406]` and standard deviation `[0.229, 0.224, 0.225]`.
- `logits`: Float32 `[1, 9]`. Apply softmax in the class order in `model_meta.json`. Require review for scores below 0.70. Flag duplicate categories rather than moving one image to a different category.
- ONNX opset 17, FP32. Verified using ONNX Runtime Web 1.20.1 (single-threaded WASM).

## Validation and limitations

Of 104 automatically labelled crops from 12 slides, four likely swapped pairs were relabelled and five uncertain examples excluded. These labels are provisional, not independently verified ground truth. Four-fold cross-validation grouped by slide: 82/99 top-1 predictions matched the revised labels. Of 56 predictions meeting the threshold, 55 matched. The other 43 require review. Scores are not calibrated probabilities. These are development estimates, not a new-camera or independent field test. Confirm the chosen slots before inserting photos.

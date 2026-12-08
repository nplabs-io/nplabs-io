## NPLABs · Build. Verify. Benchmark.

A small, independent engineering studio run by Bekir Aksekili, an electrical engineering student in Türkiye. I work on vision models moving from PyTorch to ONNX / TensorRT.

**A model can export without errors and still give wrong results. I check that.**

### What I do
- **Build:** fix PyTorch → ONNX / TensorRT export failures
- **Verify:** compare the exported model's outputs with the original (numeric differences, detections)
- **Benchmark:** measure speed on a stated setup, with scripts to reproduce it

### Public cases
| Case | Problem | What I did | How it was verified |
|---|---|---|---|
| [case01: DeformConv](https://github.com/nplabs-io/onnx-export-case01-deformconv) | `torch.onnx.export` finished without error, but ONNX Runtime refused the file | Root cause: DeformConv only exists from opset 19. Fix: opset 18 → 19 | ONNX checker, ONNX Runtime CPU + CUDA, numerical parity, identical detections |
| [case02: BatchNorm folding](https://github.com/nplabs-io/onnx-export-case02-batchnorm-fold) | A ResNet-18 exported cleanly but computed different numbers ([onnxruntime#26504](https://github.com/microsoft/onnxruntime/issues/26504)) | Traced it to BatchNorm folding in the onnxscript 0.5.6 optimizer | Three fixes, each measured against PyTorch outputs |
| [onnx-triage](https://github.com/nplabs-io/onnx-triage) | Bad or missing boxes on Jetson / DeepStream: is it the ONNX or the device? | A 1-minute, CPU-only check to run on a laptop first | Example on two YOLO11s exports of the same weights |

### Engineering principles
- Correctness before performance
- Measure before optimizing
- Compare outputs, not just "it runs"
- Reproducible benchmarks over unsupported speed claims

### Test setup and limits
Windows, x86 CPU, RTX 4070 Laptop (8 GB). No on-device (Jetson / Raspberry Pi) speed claims: for those targets I check operator compatibility only.

### Research archive
- [drone-synth-data](https://github.com/nplabs-io/drone-synth-data): synthetic thermal data for drone detection (closed research project)

### Work with me
[Fiverr](https://fiverr.com/s/Zod2X9m) · [X](https://x.com/aksekili_ai) · [LinkedIn](https://www.linkedin.com/in/bekir-aksekili-350636382/)

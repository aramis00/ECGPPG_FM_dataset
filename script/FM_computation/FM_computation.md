# ECG/PPG Foundation Model Computational Benchmark

A comprehensive benchmarking script for comparing computational requirements (parameters, FLOPs, inference time, training time, memory usage) across ECG and PPG foundation models.

---

## Overview

This script provides a unified framework to:
- **Count model parameters** - Total learnable parameters
- **Estimate FLOPs** - Floating-point operations per forward pass
- **Benchmark inference** - Latency and throughput measurements
- **Benchmark training** - Per-sample training time with adaptive batch sizing
- **Estimate fine-tuning time** - Projected hours for a standard fine-tuning run (100k samples × 10 epochs)

---

## Models Benchmarked

### Multi-Lead ECG Models (8-12 Leads)

| Model | Architecture | Input | Output Dim | Description |
|-------|--------------|-------|------------|-------------|
| **ECG-JEPA** | ViT with structured cross-lead attention | 8 leads × 2500 @ 250Hz | 768 | 2D patch grid (50×50), row+column attention mask |
| **HeartLang** | ViT with QRS tokenization | 256 tokens × 96 | 768 | Pre-tokenized heartbeats, 12 layers |
| **ECG-CPC** | Conv1D encoder + 4 S4 layers | 12 leads × 2400 @ 240Hz | 512 | SSL with Contrastive Predictive Coding |
| **S4 (supervised)** | State Space Model (S4D) | 12 leads × 250 @ 100Hz | 512 | 4-layer S4D diagonal SSM |
| **HuBERT-ECG** | HuBERT adapted for ECG | 12 leads × 2500 @ 500Hz | 768 | 5x decimation, flatten to 6000 samples |
| **ECG-FM** | Wav2Vec2 | 12 leads × 5000 @ 500Hz | 768 | 12-layer transformer, 4-layer CNN frontend |
| **DeepECG** | Wav2Vec2-CMSC | 12 leads × 2500 @ 250Hz | 768 | SSL pretrained encoder |
| **ESI** | ConvNeXtV2-Base 1D | 12 leads × 5000 @ 500Hz | 1024 | 36 blocks (3+3+27+3), GRN activation |
| **MELP** | Wav2Vec2-CMSC variant | 12 leads × 5000 @ 500Hz | 768 | 8-layer transformer, 4-layer CNN |
| **MERL (ResNet18)** | ResNet18-1D | 12 leads × 5000 @ 500Hz | 512 | Standard ResNet18 adapted for 1D |
| **MERL (ViT-Tiny)** | ViT-Tiny 1D | 12 leads × 5000 @ 500Hz | 192 | 12 layers, 3 heads, patch size 50 |
| **KED** | xResNet1D-101 | 12 leads × 1000 @ 100Hz | 768 | 101-layer ResNet with knowledge enhancement |
| **ECGFounder (12-lead)** | Net1D (RegNet-style) | 12 leads × 5000 @ 500Hz | 1024 | 7-stage CNN with SE blocks |
| **ST-MEM** | Spatiotemporal ViT | 12 leads × 2250 @ 250Hz | 768 | Lead-wise patching with masked reconstruction |

### Single-Lead ECG Models

| Model | Architecture | Input | Output Dim | Description |
|-------|--------------|-------|------------|-------------|
| **ECGFounder (1-lead)** | Net1D (RegNet-style) | 1 lead × 5000 @ 500Hz | 1024 | Same architecture as 12-lead |
| **ECG-PT** | Causal GPT | 1 lead × 500 @ 100Hz | 64 | 8 layers, vocab=101, autoregressive |
| **HeartBERT** | RoBERTa | 1 lead × 512 (tokenized) | 768 | 6 layers, vocab=52k, BPE tokenization |

### PPG Models

| Model | Architecture | Input | Output Dim | Description |
|-------|--------------|-------|------------|-------------|
| **PPG-PT** | Causal GPT | 1 lead × 500 @ 50Hz | 64 | Same as ECG-PT, vocab=101 |
| **PaPaGei** | ResNet1D-MoE | 1 lead × 1250 @ 125Hz | 512 | 18 blocks, 6 experts, base_filters=32 |
| **PulsePPG** | ResNet1D | 1 lead × 12000 @ 50Hz | 512 | 12 blocks, base_filters=128, kernel=11 |

---

## Key Metrics

### Parameters
Total number of learnable parameters in the model, computed via `sum(p.numel() for p in model.parameters())`.

> **Note**: Parameter counts are computed from the actual model implementations in the benchmark code, not from published papers. This ensures fair comparison since all models are measured the same way.

### FLOPs (Floating Point Operations)
Computed using the `thop` library.

> **Important Limitation**: `thop` does NOT correctly count matrix multiplications inside `nn.MultiheadAttention` (specifically q @ k and attn @ v operations). Transformer models may be **undercounted by ~50%**. This affects FLOPs comparisons between CNN and transformer architectures, but does not impact empirically measured metrics (throughput, training time, memory), which capture all operations regardless of theoretical counting.

### Inference Metrics
- **Latency (ms)**: Mean ± std over 50 runs per batch
- **Throughput (samples/sec)**: Samples processed per second
- **Memory (GB)**: Peak GPU memory during inference

### Training Metrics
- **Adaptive Batch Size**: Automatically determined to fit GPU memory (fallback: 32 → 16 → 8 → 4 → 2 → 1)
- **ms/sample**: Fair algorithmic comparison normalized across batch sizes
- **Throughput (samples/sec)**: Actual training throughput with adaptive batch
- **Memory (GB)**: Peak GPU memory during training

### Fine-tuning Time Estimate
Projected time to fine-tune on 100,000 samples for 10 epochs, based on per-sample training time.

---

## Benchmark Results

> **Note (April 2026)**: ECG-FM and DeepECG values were updated after an implementation change to their input handling — they now feed the 12 ECG leads as `Conv1d` channels (matching the `fairseq-signals` configuration with `in_d=12`), rather than flattening leads into the time axis. Other models are unchanged from the original December 2025 / January 2026 runs. Updated raw values are in `results/ecg_benchmark_A100_20260430_105057.{csv,json}`, `results/ecg_benchmark_t4_20260430_111335.{csv,json}`, and `results/ecg_benchmark_20260430_131019.{csv,json}` (CPU).

### Hardware Configurations

| Hardware | GPU | VRAM | Batch Size | PyTorch |
|----------|-----|------|------------|---------|
| **A100** | NVIDIA A100-SXM4-80GB | 80 GB | 32 | 2.9.0+cu126 |
| **T4** | Tesla T4 | 16 GB | 32 | 2.9.0+cu126 |
| **CPU** | Intel Xeon (Colab) | N/A | 8 | 2.9.0+cpu |

---

### A100 Results (NVIDIA A100-SXM4-80GB)

#### Multi-Lead ECG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | Train Batch | ms/sample | Train/s | FT Time (h) | Inf Mem | Train Mem |
|-------|--------|--------|------------|---------|-------------|-----------|---------|-------------|---------|-----------|
| HuBERT-ECG | 92.8M | 18.0 | 40.7 | 786 | 32 | 3.7 | 268 | 1.0 | 1.0 GB | 4.1 GB |
| ECG-FM | 90.4M | 53.8 | 116.3 | 275 | 32 | 9.9 | 101 | 2.8 | 2.2 GB | 9.8 GB |
| DeepECG | 90.4M | 26.9 | 61.5 | 520 | 32 | 5.6 | 178 | 1.6 | 2.0 GB | 6.1 GB |
| ESI | 85.6M | 46.8 | 117.4 | 273 | 32 | 11.8 | 85 | 3.3 | 1.0 GB | 15.9 GB |
| ECG-JEPA | 85.4M | 45.4 | 172.6 | 185 | 32 | 15.3 | 65 | 4.3 | 1.7 GB | 10.4 GB |
| ST-MEM | 85.2M | 65.5 | 142.7 | 224 | 32 | 14.1 | 71 | 3.9 | 1.1 GB | 11.4 GB |
| MELP | 62.0M | 27.3 | 82.0 | 390 | 32 | 7.7 | 129 | 2.1 | 0.9 GB | 6.1 GB |
| HeartLang | 47.7M | 9.9 | 54.7 | 586 | 32 | 6.1 | 165 | 1.7 | 0.8 GB | 4.9 GB |
| ECGFounder (12-lead) | 30.8M | 2.3 | 14.2 | 2256 | 32 | 1.6 | 628 | 0.4 | 0.6 GB | 2.5 GB |
| KED | 7.9M | 1.2 | 13.4 | 2388 | 32 | 1.7 | 584 | 0.5 | 0.5 GB | 1.1 GB |
| MERL (ViT-Tiny) | 5.5M | 0.7 | 6.8 | 4678 | 32 | 0.9 | 1097 | 0.3 | 0.4 GB | 1.0 GB |
| MERL (ResNet18) | 3.8M | 3.5 | 3.3 | 9616 | 32 | 0.5 | 1938 | 0.1 | 0.5 GB | 1.3 GB |
| ECG-CPC | 3.0M | 7.0 | 22.1 | 1447 | 32 | 3.0 | 336 | 0.8 | 0.9 GB | 4.1 GB |
| S4 (supervised) | 2.2M | 1.1 | 5.1 | 6256 | 32 | 0.5 | 1899 | 0.1 | 0.6 GB | 1.1 GB |

#### Single-Lead ECG & PPG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | Train Batch | ms/sample | Train/s | FT Time (h) | Inf Mem | Train Mem |
|-------|--------|--------|------------|---------|-------------|-----------|---------|-------------|---------|-----------|
| HeartBERT | 83.5M | 43.5 | 89.0 | 360 | 32 | 8.9 | 112 | 2.5 | 1.2 GB | 6.8 GB |
| ECGFounder (1-lead) | 30.8M | 2.3 | 14.3 | 2238 | 32 | 1.5 | 659 | 0.4 | 0.6 GB | 2.4 GB |
| PulsePPG | 29.4M | 55.5 | 27.1 | 1180 | 32 | 2.9 | 347 | 0.8 | 1.3 GB | 4.7 GB |
| PaPaGei | 5.0M | 0.2 | 5.9 | 5414 | 32 | 1.6 | 638 | 0.4 | 0.05 GB | 0.2 GB |
| ECG-PT | 0.4M | 0.3 | 20.0 | 1602 | 32 | 0.9 | 1153 | 0.2 | 1.0 GB | 1.0 GB |
| PPG-PT | 0.4M | 0.3 | 19.6 | 1629 | 32 | 0.9 | 1160 | 0.2 | 1.0 GB | 1.0 GB |

---

### T4 Results (Tesla T4, 16GB)

#### Multi-Lead ECG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | Train Batch | ms/sample | Train/s | FT Time (h) |
|-------|--------|--------|------------|---------|-------------|-----------|---------|-------------|
| HuBERT-ECG | 92.8M | 18.0 | 224.5 | 143 | 32 | 18.7 | 54 | 5.2 |
| ECG-FM | 90.4M | 53.8 | 618.0 | 52 | 32 | 57.6 | 17 | 16.0 |
| DeepECG | 90.4M | 26.9 | 307.2 | 104 | 32 | 27.1 | 37 | 7.5 |
| ESI | 85.6M | 46.8 | 620.6 | 52 | 16 | 58.1 | 17 | 16.1 |
| ECG-JEPA | 85.4M | 45.4 | 708.0 | 45 | 32 | 71.9 | 14 | 20.0 |
| ST-MEM | 85.2M | 65.5 | 616.7 | 52 | 32 | 58.6 | 17 | 16.3 |
| MELP | 62.0M | 27.3 | 419.4 | 76 | 32 | 44.3 | 23 | 12.3 |
| HeartLang | 47.7M | 9.9 | 269.0 | 119 | 32 | 32.7 | 31 | 9.1 |
| ECGFounder (12-lead) | 30.8M | 2.3 | 115.5 | 277 | 32 | 8.9 | 112 | 2.5 |
| KED | 7.9M | 1.2 | 20.4 | 1571 | 32 | 2.4 | 417 | 0.7 |
| MERL (ViT-Tiny) | 5.5M | 0.7 | 18.5 | 1727 | 32 | 2.0 | 512 | 0.5 |
| MERL (ResNet18) | 3.8M | 3.5 | 37.1 | 863 | 32 | 4.3 | 232 | 1.2 |
| ECG-CPC | 3.0M | 7.0 | 123.0 | 260 | 32 | 12.0 | 84 | 3.3 |
| S4 (supervised) | 2.2M | 1.1 | 24.5 | 1309 | 32 | 2.2 | 455 | 0.6 |

#### Single-Lead ECG & PPG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | Train Batch | ms/sample | Train/s | FT Time (h) |
|-------|--------|--------|------------|---------|-------------|-----------|---------|-------------|
| HeartBERT | 83.5M | 43.5 | 427.9 | 75 | 32 | 46.2 | 22 | 12.8 |
| ECGFounder (1-lead) | 30.8M | 2.3 | 115.5 | 277 | 32 | 8.9 | 112 | 2.5 |
| PulsePPG | 29.4M | 55.5 | 312.6 | 102 | 32 | 43.0 | 23 | 11.9 |
| PaPaGei | 5.0M | 0.2 | 7.3 | 4357 | 32 | 1.7 | 590 | 0.5 |
| ECG-PT | 0.4M | 0.3 | 78.3 | 409 | 32 | 4.3 | 233 | 1.2 |
| PPG-PT | 0.4M | 0.3 | 78.6 | 407 | 32 | 3.7 | 267 | 1.0 |

---

### CPU Results (Intel Xeon, Batch Size 8)

#### Multi-Lead ECG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | ms/sample | Train/s | FT Time (h) |
|-------|--------|--------|------------|---------|-----------|---------|-------------|
| HuBERT-ECG | 92.8M | 18.0 | 863.3 | 9.3 | 474.7 | 2.1 | 131.8 |
| ECG-FM | 90.4M | 53.8 | 8030.1 | 4.0 | 967.9 | 1.0 | 268.9 |
| DeepECG | 90.4M | 26.9 | 4197.6 | 8.0 | 461.7 | 2.2 | 128.2 |
| ESI | 85.6M | 46.8 | 2554.9 | 3.1 | 982.9 | 1.0 | 273.0 |
| ECG-JEPA | 85.4M | 45.4 | 4047.9 | 2.0 | 2432.5 | 0.4 | 675.7 |
| ST-MEM | 85.2M | 65.5 | 2832.0 | 2.8 | 1008.3 | 1.0 | 280.1 |
| MELP | 62.0M | 27.3 | 2093.2 | 3.8 | 739.1 | 1.4 | 205.3 |
| HeartLang | 47.7M | 9.9 | 1163.2 | 6.9 | 707.5 | 1.4 | 196.5 |
| ECGFounder (12-lead) | 30.8M | 2.3 | 242.4 | 33.0 | 99.1 | 10.1 | 27.5 |
| KED | 7.9M | 1.2 | 122.0 | 65.6 | 48.9 | 20.4 | 13.6 |
| MERL (ViT-Tiny) | 5.5M | 0.7 | 97.5 | 82.1 | 63.3 | 15.8 | 17.6 |
| MERL (ResNet18) | 3.8M | 3.5 | 159.9 | 50.0 | 74.9 | 13.4 | 20.8 |
| ECG-CPC | 3.0M | 7.0 | 842.6 | 9.5 | 270.6 | 3.7 | 75.2 |
| S4 (supervised) | 2.2M | 1.1 | 151.9 | 52.7 | 100.1 | 10.0 | 27.8 |

#### Single-Lead ECG & PPG Models

| Model | Params | GFLOPs | Infer (ms) | Infer/s | ms/sample | Train/s | FT Time (h) |
|-------|--------|--------|------------|---------|-----------|---------|-------------|
| HeartBERT | 83.5M | 43.5 | 1910.7 | 4.2 | 1080.2 | 0.9 | 300.0 |
| ECGFounder (1-lead) | 30.8M | 2.3 | 206.2 | 38.8 | 103.2 | 9.7 | 28.7 |
| PulsePPG | 29.4M | 55.5 | 2134.8 | 3.7 | 801.2 | 1.2 | 222.5 |
| PaPaGei | 5.0M | 0.2 | 28.3 | 283 | 8.4 | 120 | 2.3 |
| ECG-PT | 0.4M | 0.3 | 505.0 | 15.8 | 372.3 | 2.7 | 103.4 |
| PPG-PT | 0.4M | 0.3 | 320.2 | 25.0 | 355.2 | 2.8 | 98.7 |

---

### Cross-Hardware Comparison (Speedup vs CPU)

#### Multi-Lead ECG Models

| Model | Params | Architecture | CPU (samples/s) | A100 (samples/s) | T4 (samples/s) | A100 Speedup | T4 Speedup |
|-------|--------|--------------|-----------------|------------------|----------------|--------------|------------|
| ECG-FM | 90.4M | Wav2Vec2 | 4.0 | 275 | 52 | 69× | 13× |
| DeepECG | 90.4M | Wav2Vec2 | 8.0 | 520 | 104 | 65× | 13× |
| HuBERT-ECG | 92.8M | HuBERT | 9.3 | 786 | 143 | 85× | 15× |
| ESI | 85.6M | ConvNeXtV2 | 3.1 | 273 | 52 | 88× | 17× |
| ECG-JEPA | 85.4M | ViT | 2.0 | 185 | 45 | 93× | 23× |
| ST-MEM | 85.2M | ViT (ST-MEM) | 2.8 | 224 | 52 | 80× | 19× |
| MELP | 62.0M | Wav2Vec2 | 3.8 | 390 | 76 | 103× | 20× |
| HeartLang | 47.7M | ViT | 6.9 | 586 | 119 | 85× | 17× |
| ECGFounder (12-lead) | 30.8M | CNN (RegNet) | 33.0 | 2256 | 277 | 68× | 8× |
| KED | 7.9M | xResNet101 | 65.6 | 2388 | 1571 | 36× | 24× |
| MERL (ViT-Tiny) | 5.5M | ViT-Tiny | 82.1 | 4678 | 1727 | 57× | 21× |
| MERL (ResNet18) | 3.8M | ResNet18 | 50.0 | 9616 | 863 | 192× | 17× |
| ECG-CPC | 3.0M | Conv+4×S4 | 9.5 | 1447 | 260 | 152× | 27× |
| S4 (supervised) | 2.2M | S4D | 52.7 | 6256 | 1309 | 119× | 25× |

#### Single-Lead ECG & PPG Models

| Model | Params | Architecture | CPU (samples/s) | A100 (samples/s) | T4 (samples/s) | A100 Speedup | T4 Speedup |
|-------|--------|--------------|-----------------|------------------|----------------|--------------|------------|
| HeartBERT | 83.5M | RoBERTa | 4.2 | 360 | 75 | 86× | 18× |
| ECGFounder (1-lead) | 30.8M | CNN (RegNet) | 38.8 | 2238 | 277 | 58× | 7× |
| PulsePPG | 29.4M | ResNet1D | 3.7 | 1180 | 102 | 319× | 28× |
| PaPaGei | 5.0M | ResNet1D-MoE | 283 | 5414 | 4357 | 19× | 15× |
| ECG-PT | 0.4M | GPT | 15.8 | 1602 | 409 | 101× | 26× |
| PPG-PT | 0.4M | GPT | 25.0 | 1629 | 407 | 65× | 16× |

---

### Key Insights

1. **Training time is dominated by sequence length and FLOPs, not parameters**
   - HuBERT-ECG (92.8M params) trains ~3× faster than ECG-FM (90.4M params) on A100
   - This reflects HuBERT-ECG's aggressive downsampling (5× lead decimation + lead flattening → 93 tokens) vs ECG-FM's multi-channel input → 312 tokens

2. **Training memory scales with sequence length × hidden dim, not parameters alone**
   - ESI (5000 samples × 1024 wide ConvNeXtV2 channels) uses the most training memory in the suite (~16 GB on A100)
   - Wav2Vec2 models (ECG-FM, DeepECG, MELP) fit comfortably at batch=32 across A100 / T4 / CPU

3. **Inference throughput vs training throughput rank similarly — except when a model is memory-bounded**
   - Training stores activations for backprop; inference does not. When VRAM forces a smaller training batch, the per-sample training cost looks worse than the inference cost would predict.
   - After the April 2026 ECG-FM/DeepECG update, this affects only **ESI on T4** (training batch capped at 16 vs 32 elsewhere). All other models train at batch=32 on both A100 and T4, so their training and inference throughputs rank in the same order.
   - For model-selection use cases, **fine-tuning time (FT Time)** is the most directly actionable metric; for deployment use cases (high-volume EHR backfill, population screening, wearables), **inference throughput** is the binding metric.

4. **Efficient architectures for deployment**
   - **Fastest inference (A100)**: MERL (ResNet18) (9,616/s), S4 (supervised) (6,256/s)
   - **Best params/performance**: MERL (ViT-Tiny) (5.5M params, 1097 train/s)
   - **Lowest memory**: ECG-PT / PPG-PT (0.4M params, 1.0 GB)

5. **Standard attention beats custom patterns in wall-clock time**
   - ST-MEM (85.2M, 65.5 GFLOPs) is faster than ECG-JEPA (85.4M, 45.4 GFLOPs) despite higher FLOPs
   - Standard `nn.TransformerEncoder` benefits from highly optimized CUDA kernels
   - Custom structured attention (row+column masks) adds overhead not reflected in FLOPs

6. **T4 vs A100 performance gap**
   - Transformer models: 5-8× slower on T4
   - CNN models: 3-5× slower on T4
   - Models requiring batch reduction: 10-50× slower

7. **PulsePPG has high FLOPs due to long sequences**
   - Despite being a ResNet1D, PulsePPG processes 12,000 samples (240s @ 50Hz)
   - This results in 55.5 GFLOPs, comparable to transformer models

---

## Benchmark Column Definitions

| Column | Full Name | Unit | What It Measures | Lower/Higher Better |
|--------|-----------|------|------------------|---------------------|
| **Model** | Model Name | - | Name of the ECG/PPG foundation model | - |
| **Params** | Parameters | M (millions) | Total learnable weights in the model | ⬇️ Lower = smaller model, easier to deploy |
| **GFLOPs** | Giga Floating Point Operations | billions | Computational cost per forward pass (1 sample) | ⬇️ Lower = less computation, more efficient |
| **Infer (ms)** | Inference Time | milliseconds | Time to process one batch through the model | ⬇️ Lower = faster inference |
| **Infer/s** | Inference Throughput | samples/sec | Number of samples processed per second | ⬆️ Higher = faster processing |
| **Train Batch** | Training Batch Size | count | Adaptive batch size that fits GPU memory | ⬆️ Higher = more efficient training |
| **ms/sample** | Training Time per Sample | milliseconds | Time to train on one sample (fair comparison) | ⬇️ Lower = faster training |
| **Train/s** | Training Throughput | samples/sec | Number of samples trained per second | ⬆️ Higher = faster training |
| **FT Time (h)** | Fine-tuning Time | hours | Estimated time to fine-tune on 100k samples × 10 epochs | ⬇️ Lower = faster training |
| **Inf Mem** | Inference Memory | GB | Peak GPU memory during inference | ⬇️ Lower = runs on cheaper GPUs |
| **Train Mem** | Training Memory | GB | Peak GPU memory during training | ⬇️ Lower = runs on cheaper GPUs |

### How Metrics Are Calculated

| Metric | Calculation Method | Notes |
|--------|---------------------|-------|
| **GFLOPs** | `thop.profile(model, input)` | Theoretical compute; transformers may be undercounted by ~50% |
| **Infer (ms)** | Mean of 50 runs after 5 warmup runs | Uses `torch.cuda.synchronize()` for accurate GPU timing |
| **Infer/s** | `(batch_size / infer_ms) × 1000` | Derived from inference time |
| **Train Batch** | Progressive fallback: 32 → 16 → 8 → 4 → 2 → 1 | Automatically determined to fit GPU memory |
| **ms/sample** | `train_step_ms / batch_size` | Normalized for fair comparison across batch sizes |
| **FT Time** | `ms_per_sample × 100k × 10 / 3600000` | Estimate: 100k samples × 10 epochs |
| **GPU Mem** | `torch.cuda.max_memory_allocated()` | Peak memory = model + activations + gradients |

### Interpretation Guide

| Use Case | Key Metrics to Compare |
|----------|------------------------|
| **Real-time inference** (e.g., wearables) | Infer/s, Infer (ms), Inf Mem |
| **Large-scale batch processing** | Infer/s, Train/s |
| **Edge deployment** (limited hardware) | Params, Inf Mem, GFLOPs |
| **Research/training** | FT Time, Train Mem, ms/sample |
| **Model selection** | Balance Params vs Throughput vs downstream accuracy |

---

## Hardware Notes

### Tested Hardware

| Component | Specification | Platform |
|-----------|---------------|----------|
| **CPU** | Intel Xeon @ 2.20GHz, 4 cores, 50GB RAM | Google Colab High-RAM |
| **GPU (A100)** | NVIDIA A100-SXM4-80GB, 80GB VRAM | Google Colab High-RAM |
| **GPU (T4)** | NVIDIA Tesla T4, 16GB VRAM | Google Colab High-RAM |

### GPU Memory Requirements (Approximate)

| Model Category | Inference (GB) | Training (GB) |
|----------------|----------------|---------------|
| Small (ECG-PT, S4) | 0.5-1.0 | 1.0-2.0 |
| Medium (MERL, ECGFounder) | 1.0-2.0 | 2.0-4.0 |
| Large (HuBERT-ECG, ECG-FM, ESI) | 1.0-5.0 | 4.0-16.0 |

---

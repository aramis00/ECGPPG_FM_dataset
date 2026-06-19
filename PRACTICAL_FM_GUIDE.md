# Practical Guide to ECG/PPG Foundation Models for Clinical Researchers

A step-by-step guide for clinicians and researchers seeking to apply ECG/PPG foundation models (FMs) to their own datasets.

---

## Table of Contents

1. [Introduction: What are Foundation Models?](#introduction-what-are-foundation-models)
2. [Quick Start Decision Flowchart](#quick-start-decision-flowchart)
3. [Step 1: Define Your Task and Constraints](#step-1-define-your-task-and-constraints)
4. [Step 2: Select a Foundation Model](#step-2-select-a-foundation-model)
5. [Step 3: Set Up Environment and Download Weights](#step-3-set-up-environment-and-download-weights)
6. [Step 4: Understand Preprocessing Requirements](#step-4-understand-preprocessing-requirements)
7. [Step 5: Extract Embeddings from Your ECG Data](#step-5-extract-embeddings-from-your-ecg-data)
8. [Step 6: Adapt to Your Clinical Task](#step-6-adapt-to-your-clinical-task)
9. [Step 7: Evaluate Rigorously](#step-7-evaluate-rigorously)
10. [Common Pitfalls and Troubleshooting](#common-pitfalls-and-troubleshooting)
11. [Resources and Links](#resources-and-links)

---

## Introduction: What are Foundation Models?

Foundation models are large-scale neural networks pretrained on massive amounts of unlabeled data using self-supervised learning. They learn general-purpose representations that can be adapted to many downstream tasks.

### Key Concepts

| Term | Definition |
|------|------------|
| **Embedding** | A fixed-length numerical vector representing an ECG recording. Typically 256-1024 dimensions. |
| **Encoder** | The neural network component that transforms raw ECG signals into embeddings. |
| **Linear Probing** | Training only a simple linear classifier on frozen (fixed) embeddings. |
| **Fine-tuning** | Updating all model weights on your task-specific data. |
| **Frozen Evaluation** | Using a frozen encoder with a learnable head (can be linear or attention-based). |

### Why Use Foundation Models?

1. **Small labeled datasets**: FMs can achieve strong performance with limited labels by leveraging knowledge from pretraining
2. **Reduced training time**: Linear probing trains in minutes, not hours
3. **State-of-the-art features**: FMs often outperform hand-crafted ECG features
4. **Transfer learning**: Pretrained representations may transfer to new populations and tasks, though performance is task- and dataset-dependent

---

## Quick Start Decision Flowchart

```
┌─────────────────────────────────────────┐
│     How much labeled data do you have?  │
└────────────────────┬────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼                         ▼
  < 1,000 samples           > 10,000 samples
        │                         │
        ▼                         ▼
  Linear Probing            Consider Fine-tuning
  (frozen weights +         (update all or
   linear head)              partial weights)
        │                         │
        │                         │
        └────────────┬────────────┘
                     │
                     ▼
        ┌────────────────────────┐
        │   Do you have GPU?     │
        └───────────┬────────────┘
                    │
       ┌────────────┴────────────┐
       │                         │
       ▼                         ▼
     Yes                        No
       │                         │
       ▼                         ▼
  Any model                Pre-extract embeddings
  (HuBERT-ECG,             on cloud GPU, then
   ST-MEM, etc.)           use locally or consider 
                            lightweight models (see script/FM_computation/FM_computation.md)
```

---

## Step 1: Define Your Task and Constraints

Before selecting a model, clearly identify:

### 1.1 Clinical Endpoint

Examples: 

| Task Type | Examples | Typical Output |
|-----------|----------|----------------|
| **Diagnosis** | Arrhythmia detection, MI classification | Multi-label classification |
| **Risk Prediction** | 1-year mortality, HF hospitalization | Binary classification or regression |
| **Phenotyping** | Cardiac structure, LVEF estimation | Regression |
| **Screening** | Afib detection, LVH screening | Binary classification |

### 1.2 Data Characteristics

Ask yourself:

- **Sample size**: How many labeled ECGs do you have?
  - `< 500`: Strongly prefer linear probing
  - `500-5,000`: Linear probing recommended; fine-tuning may overfit
  - `> 5,000`: Fine-tuning becomes viable with regularization

- **ECG format**: 
  - Number of leads (12-lead, single-lead, or reduced-lead)?
  - Sampling rate of your data (e.g., 250Hz, 500Hz)?
  - Duration (5s, 10s, variable)?

- **Label quality**: 
  - Are labels noisy or derived from clinical notes?
  - Are there missing labels?

### 1.3 Computational Resources

| Resource | Minimum for Linear Probing | Minimum for Fine-tuning |
|----------|---------------------------|------------------------|
| **GPU** | Optional (can pre-extract) | Required (8+ GB VRAM) |
| **RAM** | 16 GB | 32+ GB |
| **Storage** | ~500 MB per model | Same |

---

## Step 2: Select a Foundation Model

### 2.1 Model Selection Guide

Choose based on your ECG format and task requirements:

#### For 12-Lead ECG

| Model | Best For | Pretrain Data | Feature Dim | Input (Hz × sec) |
|-------|----------|---------------|-------------|------------------|
| **ECGFounder** | General diagnosis | 10.7M ECGs (HEEDB) | 1024 | 500 × 10s |
| **HuBERT-ECG** | Broad diagnostic coverage | 9.1M ECGs (multi-source) | 768 | 500 × 5s |
| **ST-MEM** | Spatio-temporal features | 189K ECGs | 768 | 250 × 9s |
| **ECG-JEPA** | Latent-space prediction (JEPA) | 180K ECGs | 768 | 250 × 10s |
| **MERL** | Fast inference | 771K ECGs (MIMIC-IV) | 512 | 500 × 10s |
| **ECGFM-KED** | Knowledge-enhanced | 800K ECGs (MIMIC-IV) | 768 | 100 × 10s |
| **ECG-CPC** | State-space modeling | 10.7M ECGs (HEEDB) | 512 | 240 × 10s |
| **ECG-FM** | Wav2Vec2-based | 870K ECGs | 768 | 500 × 10s |
| **DeepECG-SSL** | Multi-source SSL | 1.9M ECGs (MIMIC-IV, Code-15, MHI*) | 768 | 250 × 10s |
| **MELP** | Multi-scale ECG-text | 771K ECGs (MIMIC-IV) | 768 | 500 × 10s |
| **ECG-ESI** | LLM-augmented ECG-text | 660K ECGs (PTB-XL, CSN, MIMIC-IV) | 1024 | 500 × 10s |
| **HeartLang** | QRS-token (heartbeat-level) | 800K ECGs (MIMIC-IV) | 768 | 100 × 10s, tokenized |

> *Input shapes reflect each model's original specification (what the released pretrained weights expect). Some benchmarking pipelines (e.g., `ecg-fm-benchmarking`) shorten the per-forward-pass window and mean-pool predictions across non-overlapping segments at inference rather than truncating; the effective per-pass context still differs from the pretraining context for several models. Latency numbers cited elsewhere in this guide were measured at the original-spec lengths shown above. See §2.3 for a fuller discussion of how benchmark preprocessing choices interact with rankings.*

#### For Single-Lead ECG

| Model | Best For | Pretrain Data | Notes |
|-------|----------|---------------|-------|
| **ECG-PT (HeartGPT)** | Wearable devices | 42M tokens | GPT-style |
| **HeartBERT** | Holter monitoring | 72M tokens | BERT-style |

#### For PPG Signals

| Model | Best For | Pretrain Data | Notes |
|-------|----------|---------------|-------|
| **PPG-PT (HeartGPT)** | General PPG | 128M tokens | GPT-style |
| **PaPaGei-S** | Wearable PPG | 57K hours | ResNet1D backbone, contrastive pretraining |
| **PulsePPG** | Multi-task PPG | 55K hours | CNN + MLM |

### 2.2 Quick Recommendation

| Scenario | Recommended Model | Reason |
|----------|-------------------|--------|
| **Largest pretraining corpus** | ECGFounder, ECG-CPC | Both pretrained on 10.7M ECGs (HEEDB) |
| **Fastest inference** | MERL (ResNet) | Simple CNN, 9,616 samples/sec on A100 |
| **Limited GPU memory** | MERL or ECG-CPC | Lower memory footprint |
| **Multimodal text-ECG learning** | MERL, MELP, ECGFM-KED, or ESI | ECG-text contrastive pretraining; supports zero-shot classification from text prompts |
| **Open-source state-space architecture** | ECG-CPC | Open-source SSM model |

> *No single FM consistently outperforms others across all tasks and settings. Existing systematic benchmarks evaluate only a subset of available models, and methodological choices (e.g., unified preprocessing across heterogeneous models) may disadvantage models trained with model-specific input pipelines. Performance is task- and dataset-dependent — always validate on your own target endpoint.*

### 2.3 Interpreting Benchmark Rankings

Published benchmarks of ECG FMs apply unified preprocessing pipelines and standardized input specifications across heterogeneous architectures. Standardization enables fair comparison, but the way each benchmark unifies inputs can interact with each model's pretraining specification, and rankings may partly reflect that interaction in addition to pretraining quality.

For [`ecg-fm-benchmarking`](https://github.com/AI4HealthUOL/ecg-fm-benchmarking) (paper v2: arXiv:2509.25095v2, 4 March 2026), we read the public source tree at commit `6367295` to characterize the pipeline as committed. The observations below describe **the public code as written**; the paper authors may have used internal versions or environment-specific overrides that differ from this commit, so each item below is presented as a possibility worth considering when interpreting rankings, not a definitive claim about how the published numbers were produced.

**Observations from the public pipeline:**

1. *Per-forward-pass window is shorter than pretraining for several models.* `run.sh` sets `input-size 2.5` for ECG-CPC, ECGFounder, and MERL, vs. 10 s in pretraining. The runtime appears to chunk validation/test data into non-overlapping windows of `input_size` and mean-pool predictions per recording (`chunkify_valtest=True`, `stride_fraction_valtest=1.0` in `main_lite.py`), so the full recording is still covered at inference. The v2 paper's Discussion (§"Details matter") explicitly notes that *"using 2.5-second crops with test-time averaging outperforms the full 10 seconds inputs"* — i.e., the chunking is presented by the authors as an empirical improvement, not a handicap.

2. *The runtime pipeline applies very little signal-level preprocessing.* The transforms in `main_lite.py` consist of an optional `Resample`, an optional dataset-level `Normalize` (gated by `--normalize`, which is not set in `run.sh` as committed), and `ToTensor`. The `Resample` block contains a conditional (`len(memmap_meta) == 0 and ...`) that — as written — appears to either skip resampling when meta is non-empty or raise `KeyError` when meta is empty; resampling in practice seems to happen at memmap-creation time inside the prep notebook. A `get_model_transforms` hook is checked with `hasattr`, but no model wrapper in the public code appears to define it. We did not find calls to bandpass, notch, NeuroKit `ecg_clean`, min-max scaling, or per-model z-score being invoked at runtime. If this reading is right, every FM as run from the public repo sees raw amplitude in physical units (mV) — i.e., the model-specific preprocessing listed in §4.1 (ECGFounder's notch + bandpass + z-score, HuBERT's FIR bandpass + `[-1, 1]` scaling, MERL's `[0,1] × 1000` min-max, KED's z-score at 100 Hz, MELP/DeepECG-SSL's NeuroKit cleaning, HeartLang's bandpass) is not visibly applied by the public pipeline.

3. *The unified regime appears to coincide with ECG-CPC's pretraining specification.* ECG-CPC's pretraining config `code/conf/config_cpc_ecg_s4_heedb.yaml` sets `normalize: false`, `fs: 240`, `input_size: 10`. ECG-JEPA's reported preprocessing in §4.1 also reduces to raw amplitude. For these two models, the public pipeline as committed appears to match their pretraining regime; for ECGFounder, MERL, HuBERT, and KED there may be a pretraining-test distribution shift along amplitude (and for KED, also along spectrum).

If the public pipeline is what was used for the published numbers, the consequences for interpretation are these:

| Model | Input shape (original → as set in `run.sh`) | Per-pass length sensitivity (architectural) | Apparent match between pretraining preprocessing and public pipeline |
|---|---|---|---|
| **ECG-JEPA** | 250 Hz × 10s = 2500 → 2500 | Patch ViT, but shape matched | Appears matched |
| **ECG-CPC** | 240 Hz × 10s = 2400 → 240 Hz × 2.5s ×4 (mean-pooled) | Conv/SSM with pooling — length-agnostic | Appears matched (pretraining config sets `normalize: false`) |
| **ECGFounder** | 500 Hz × 10s → 500 Hz × 2.5s ×4 (mean-pooled) | CNN with global pool — length-agnostic | Possible mismatch (notch + bandpass + z-score do not appear to be applied); CNN + BatchNorm may absorb amplitude shift during fine-tuning |
| **MERL-ResNet** | 500 Hz × 10s → 500 Hz × 2.5s ×4 (mean-pooled) | ResNet18 — length-agnostic | Possible mismatch (min-max `[0,1] × 1000` does not appear to be applied) |
| **HuBERT-ECG** | 500 Hz × 5s → 100 Hz × 5s = 500 | Conv positional embedding — length-agnostic | Possible mismatch (FIR bandpass and `[-1, 1]` scaling do not appear to be applied) |
| **ST-MEM** | 250 Hz × 9s = 2250 (30 patches) → 250 Hz × 2.4s = 600 (8 patches) | Patch ViT with learned fixed-grid PE — potentially length-sensitive | Amplitude appears matched (raw signal in pretraining per §4.1) |
| **ECGFM-KED** | 100 Hz × 10s = 1000 → 500 Hz × 10s = 5000 | CNN — length-OK, but 5× frequency upsample changes the spectral content seen by the kernels | Possible mismatch (z-score does not appear to be applied; additional spectrum mismatch from upsampling) |

**On ST-MEM specifically.** Among the FMs evaluated, ST-MEM is the only patch ViT with learned fixed-grid positional embeddings where `run.sh` sets a shorter window than pretraining (8 patches vs. 30). The v2 paper reports (§4.3 and Figure 2) that ST-MEM ranks strong under linear evaluation, weaker under frozen evaluation (attention pooling head), and mixed under fine-tuning. The v2 paper's CKA analysis (§4.5, Figure 4) separately observes that ST-MEM's first transformer block is dissimilar from its mostly-homogeneous mid-section (Blk1–Blk10), and interprets this as *"a possible architectural bottleneck"* — a qualified observation on unfinetuned features that the paper does not explicitly chain to the across-mode performance pattern. A positional-embedding-only explanation would predict the linear probe to also be poor, which is not what is reported; the Blk0 observation is one possibility among several for the across-mode pattern.

**On ECG-FM (McKeen et al.).** ECG-FM is one of the eight FMs in the paper (v2 Tables 1–2). In the current public repo (commit `6367295`), however, we did not find dispatch wiring for ECG-FM: `run.sh` lists `ecg_fm` as a model option, but `main_lite_ecg.py` does not appear to contain a dispatch branch for `architecture == "ecg_fm"`, and the wrapper file `ecg_fm_config.py` is committed as fully commented-out code that imports from `fairseq_signals`, which is not in the benchmark's `env.yaml`. The paper authors may have evaluated ECG-FM via an external `fairseq_signals` integration not committed to this repo. Users seeking to reproduce the paper's ECG-FM numbers from the public code will likely need to add a wrapper themselves or work from the original [bowang-lab/ECG-FM](https://github.com/bowang-lab/ECG-FM/) repository directly. Note also that `EcgFmKEDWrapper` in the public code is the **KED** variant (Yu et al. 2024), a different model from ECG-FM.

**What this means for interpreting rankings.** If the public pipeline accurately represents what was run, two structural confounds are worth keeping in mind. First, the unified regime appears to coincide with the pretraining specification of two of the strongest performers (ECG-CPC and ECG-JEPA), so their headline strength may reflect both pretraining quality and a fortunate alignment of test-time input distribution with pretraining distribution. Second, models whose pretraining used filtering or amplitude-specific normalization (HuBERT, MERL, KED, and possibly ECGFounder) appear to be evaluated outside that pretraining distribution; weaker performance in those rankings may reflect a distribution shift rather than only weaker pretraining. ECGFounder remaining strong in this regime is consistent with CNN + BatchNorm absorbing amplitude shift during fine-tuning. None of this contradicts the paper's findings — it is a way of reading them that highlights what an objective ranking of "pretraining quality" cannot directly conclude from this single benchmark.

**Implication for clinical use:** When applying any FM to your own data, prioritize matching each model's original input specification (§2.1) **and** original preprocessing pipeline (§4). A single unified benchmark provides a useful starting point but cannot fully tell you which FM is best for your task if you apply each model's native preprocessing in your own deployment. Treat the published rankings as informative but interpretable in light of how the unified pipeline interacts with each model's pretraining regime.

---

## Step 3: Set Up Environment and Download Weights

### 3.1 Using ecg-fm-benchmarking

The [`ecg-fm-benchmarking`](https://github.com/AI4HealthUOL/ecg-fm-benchmarking) repository provides unified code for foundation models with consistent interfaces for linear probing, frozen evaluation, and fine-tuning.

```bash
# Clone the repository
git clone https://github.com/AI4HealthUOL/ecg-fm-benchmarking.git
cd ecg-fm-benchmarking

# Create conda environment
conda env create -f env.yaml
conda activate lightning3

# A second env file (ecg_fm_env.yaml) exists for ECG-FM. Note: the
# v2 paper reports ECG-FM results, but in the current public clone
# (commit 6367295) we did not find dispatch wiring for ECG-FM in
# main_lite_ecg.py, and ecg_fm_config.py is committed as fully
# commented-out code referencing fairseq_signals (not in env.yaml).
# Selecting MODEL=ecg_fm appears to fall through the dispatch and
# raise an error. The paper authors may have used an external
# integration not committed to the public repo. To reproduce the
# paper's ECG-FM numbers from public code, you may need to add a
# wrapper using fairseq_signals or work from the original repository
# (https://github.com/bowang-lab/ECG-FM/) directly.
conda env create -f ecg_fm_env.yaml
```

> *In the current public clone (commit `6367295`), the architecture dispatch in `main_lite_ecg.py` appears to support `ecg_founder`, `ecg_jepa`, `st_mem`, `merl`, `ecgfm_ked`, `s4`, `net1d`, `cpc`, `hubert_ecg`, `ecg_jepa_scratch`. Note that `EcgFmKEDWrapper` is the **KED** variant (Yu et al. 2024), not ECG-FM (McKeen et al.).*

### 3.2 Download Pretrained Weights

| Model | Source | Command/Link |
|-------|--------|--------------|
| **ECG-CPC** | Figshare | [Download](https://figshare.com/articles/dataset/ECG-CPC_Checkpoint_zip/30192604) |
| **ECGFounder** | HuggingFace | `huggingface-cli download PKUDigitalHealth/ECGFounder` |
| **ECG-JEPA** | Google Drive | [Link](https://drive.google.com/file/d/1gMOT4xjQQg0GZkY1iE6NuDzua4ALw00l/view) |
| **ST-MEM** | Google Drive | [Link](https://drive.google.com/file/d/14nScwPk35sFi8wc-cuLJLqudVwynKS0n/view) |
| **MERL** | Google Drive | [Link](https://drive.google.com/drive/folders/13wb4DppUciMn-Y_qC2JRWTbZdz3xX0w2) |
| **ECGFM-KED** | Zenodo | [Link](https://zenodo.org/records/14881564) |
| **HuBERT-ECG** | HuggingFace | `huggingface-cli download Edoardo-BS/hubert-ecg-base` |
| **ECG-FM** | HuggingFace | `huggingface-cli download wanglab/ecg-fm` |
| **DeepECG-SSL** | HuggingFace | `huggingface-cli download heartwise/SSL_Pretrained_model` |
| **MELP** | HuggingFace | `huggingface-cli download fuyingw/MELP_Encoder` |
| **ECG-ESI** | Google Drive | [Link](https://drive.google.com/drive/folders/1I3ECWBEm-Yxhzl1xgx5JE-tEhDRDtN0o) |
| **HeartLang** | HuggingFace | `huggingface-cli download PKUDigitalHealth/HeartLang` |

**Example download with HuggingFace CLI:**
```bash
pip install huggingface_hub
huggingface-cli download PKUDigitalHealth/ECGFounder --local-dir ./checkpoints/ecg_founder/
```

---

## Step 4: Understand Preprocessing Requirements

### ⚠️ Critical: Each Model Has Specific Preprocessing Requirements

Models were pretrained with specific preprocessing pipelines. Mismatched preprocessing can significantly degrade performance.

### 🔑 Key Recommendation: Consult Original Repositories and Papers

**We strongly recommend checking the original repository and paper for each model to understand its exact preprocessing requirements.** Standardized preprocessing pipelines (as used in some benchmarking frameworks) may not match the original pretraining conditions and can diminish model performance.

Each model author designed their preprocessing based on:
- The characteristics of their pretraining dataset
- Signal quality considerations specific to their data sources
- Architectural requirements of their model

**Always refer to the original source** for:
- Exact filtering parameters (cutoff frequencies, filter type)
- Normalization method and parameters
- Lead selection and ordering
- Any data augmentation applied during pretraining

### 4.1 Preprocessing Summary Table

| Model | Sampling Rate | Normalization | Filtering | Lead Requirements |
|-------|---------------|---------------|-----------|-------------------|
| **ECGFounder** | 500 Hz | Z-score | Notch 50Hz + Bandpass 0.67-40Hz | 12 leads |
| **ECG-JEPA** | 250 Hz | - | - | 8 leads (I, II, V1-V6) |
| **ST-MEM** | 250 Hz | - | - | 12 leads |
| **MERL** | 500 Hz | Min-max [0,1] × 1000 | - | 12 leads |
| **ECGFM-KED** | 100 Hz | Z-score | - | 12 leads |
| **ECG-CPC** | 240 Hz | Z-score (internal) | - | 12 leads |
| **HuBERT-ECG** | 500 Hz | [-1, 1] scaling | FIR Bandpass 0.05-47Hz | 12 leads (flattened) |
| **ECG-FM** | 500 Hz | Z-score (`Standardize()` transform) | - | 12 leads |
| **DeepECG-SSL** | 250 Hz | Z-score (optional mean/std files) | NeuroKit `ecg_clean` (emrich2023, conditional) | 12 leads |
| **MELP** | 500 Hz | Min-max [0, 1] | NeuroKit `ecg_clean` (emrich2023) | 12 leads |
| **ECG-ESI** | 500 Hz | Z-score | None found | 12 leads |
| **HeartLang** | 100 Hz | Min-max ([-3, 3] or [0, 1], dataset-dependent) | Butterworth bandpass 0.67-40Hz or FIR 0.5Hz HPF | Pre-tokenized (256 QRS windows × 96 samples) |

### 4.2 Common Preprocessing Operations

While you should follow the original repo's preprocessing, here are common operations you may encounter:

```python
import numpy as np
import resampy

# Common operations (adapt based on original repo requirements):

# 1. Handle NaN values
ecg = np.nan_to_num(ecg)

# 2. Resample to model's expected rate
if fs_source != fs_target:
    ecg = resampy.resample(ecg, fs_source, fs_target, axis=-1)

# 3. Z-score normalization (if required by model)
mean = ecg.mean(axis=-1, keepdims=True)
std = ecg.std(axis=-1, keepdims=True)
ecg_normalized = (ecg - mean) / (std + 1e-8)

# 4. Min-max normalization (if required by model)
min_val = ecg.min(axis=-1, keepdims=True)
max_val = ecg.max(axis=-1, keepdims=True)
ecg_normalized = (ecg - min_val) / (max_val - min_val + 1e-8)

# 5. Bandpass filtering (if required - check exact parameters from paper)
from scipy.signal import butter, filtfilt
def bandpass_filter(ecg, lowcut, highcut, fs, order=4):
    nyq = fs / 2
    b, a = butter(order, [lowcut/nyq, highcut/nyq], btype='band')
    return filtfilt(b, a, ecg, axis=-1)
```

### 4.3 Original Repository Links for Preprocessing

| Model | Repository | Preprocessing Notes |
|-------|------------|---------------------|
| **ECGFounder** | [GitHub](https://github.com/PKUDigitalHealth/ECGFounder) | Check `util.py` for filtering pipeline |
| **ECG-JEPA** | [GitHub](https://github.com/sehunfromdaegu/ecg_jepa) | 8-lead selection, resampling |
| **ST-MEM** | [GitHub](https://github.com/vuno/ST-MEM) | Check data loading code |
| **MERL** | [GitHub](https://github.com/cheliu-computation/MERL-ICML2024) | Min-max normalization |
| **ECGFM-KED** | [GitHub](https://github.com/control-spiderman/ECGFM-KED/) | Z-score normalization |
| **HuBERT-ECG** | [GitHub](https://github.com/Edoar-do/HuBERT-ECG) | FIR bandpass + lead flattening |
| **ECG-FM** | [GitHub](https://github.com/bowang-lab/ECG-FM/) | Check preprocessing code |
| **DeepECG-SSL** | [GitHub](https://github.com/HeartWise-AI/DeepECG_Docker) | Check `utils/` for preprocessing |
| **MELP** | [GitHub](https://github.com/HKU-MedAI/MELP) | NeuroKit ECG cleaning (emrich2023) |
| **ECG-ESI** | [GitHub](https://github.com/comp-well-org/ESI) | Check repo for preprocessing |
| **HeartLang** | [GitHub](https://github.com/PKUDigitalHealth/HeartLang) | QRS-based tokenization (heartbeat windows) |

### 4.4 Note on Benchmarking Frameworks

⚠️ **Caution:** Benchmarking frameworks apply a unified preprocessing pipeline to enable cross-model comparison; that pipeline may differ from each model's native preprocessing. From reading the public source of [`ecg-fm-benchmarking`](https://github.com/AI4HealthUOL/ecg-fm-benchmarking) at commit `6367295`:

- The runtime transforms in `main_lite.py` appear to consist of an optional `Resample`, an optional dataset-level `Normalize` (gated by `--normalize`, which is not set in `run.sh` as committed), and `ToTensor`. We did not find runtime calls to bandpass/notch filters, model-specific normalization, or NeuroKit `ecg_clean` in the public pipeline. The `get_model_transforms` hook is checked with `hasattr`, but no model wrapper in the public code appears to define it.
- Memmap-stage preparation (the `prepare_data_*` functions in the prep notebook) reads WFDB, reorders channels to a canonical order, and resamples to the dataset's target rate. "Filter" in those functions refers to label filtering (rare-class dropping), not signal filtering.
- If this reading is right, every FM as run from the public repo sees raw amplitude in physical units (mV), and none of the model-specific preprocessing listed in §4.1 is applied at runtime. The paper authors may have used internal versions or environment overrides not committed to the public repo, so this observation describes the public code rather than the experimental conditions used for the published numbers.
- The unified regime as observed in the public code coincides with the pretraining specification of ECG-CPC (config: `normalize: false`) and with ECG-JEPA's reported preprocessing. For other FMs there appears to be a pretraining-vs-test distribution shift along the amplitude (and for KED, spectrum) axis. See §2.3 for how this may interact with rankings.

**For best results in your own application:**
- Use the original repository's preprocessing code when possible
- Consult the original paper's methods section
- Test both original and standardized preprocessing if unsure
- If you must use a unified pipeline for cross-model comparison, consider adding back filtering/normalization to match each model's native distribution where feasible — and report which models had their original preprocessing applied vs. dropped

---

## Step 5: Extract Embeddings from Your ECG Data

### 5.1 What Are Embeddings?

Embeddings are fixed-length numerical vectors that represent each ECG recording. They are typically extracted from the encoder's output after:
- The final layer normalization
- Global average pooling (for CNNs)
- Mean pooling across time (for Transformers)

### 5.2 Feature Extraction Locations

The table below shows the **standard/final layer** extraction points. However, **recent research suggests that intermediate (preceding) layers may contain valuable task-specific information** depending on your clinical endpoint. Consider experimenting with features from different layers if final-layer features underperform.

| Model | Standard Feature Layer | Pooling Method | Output Shape |
|-------|------------------------|----------------|--------------|
| **ECGFounder** | After `stage_list[6]` (final) | Global Average Pooling | (batch, 1024) |
| **ECG-JEPA** | `encoder.norm(x)` (final) | Mean over time | (batch, 768) |
| **ST-MEM** | Transformer block 11 (final) | Mean over patches | (batch, 768) |
| **MERL** | After `layer4` (final) | Global Average Pooling | (batch, 512) |
| **ECGFM-KED** | Backbone + projection | Mean over time | (batch, 768) |
| **ECG-CPC** | S4 encoder output (final) | Mean over time | (batch, 512) |
| **HuBERT-ECG** | `last_hidden_state` (final) | Mean over time | (batch, 768) |
| **ECG-FM** | `encoder_out` (transformer final) | Masked mean: `x.sum(dim=1) / (x != 0).sum(dim=1)` | (batch, 768) |
| **DeepECG-SSL** | `encoder_out` (ECGTransformerClassifier) | Masked mean: `x.sum(dim=1) / (x != 0).sum(dim=1)` | (batch, 768) |
| **MELP** | Transformer encoder output | `torch.mean(x, dim=1)` over time | (batch, 768) |
| **ECG-ESI** | Final latent embedding (post-encoder) | L2-normalized (no temporal pooling) | (batch, 1024) |
| **HeartLang** | CLS token (final transformer block) | CLS extraction (no pooling) | (batch, 768) |

### 5.3 Extracting Features from Intermediate Layers

Recent work has shown that **earlier layers may capture different aspects of the ECG signal**:
- **Early layers**: Often capture low-level morphological features (QRS shape, ST segment)
- **Middle layers**: May capture rhythm patterns and lead correlations
- **Final layers**: Typically capture high-level, abstract representations

**When to try intermediate layers:**
- If final-layer linear probing performs poorly
- For tasks involving specific waveform morphology
- When the pretraining objective differs significantly from your task

```python
# Example: Extracting features from multiple layers (model-specific)
# This is conceptual - actual implementation depends on the model architecture

def extract_multi_layer_features(model, x):
    """
    Extract features from multiple layers for experimentation.
    Concatenate or select based on downstream task performance.
    """
    features = {}
    
    # Register hooks to capture intermediate activations
    activations = {}
    def get_activation(name):
        def hook(model, input, output):
            activations[name] = output.detach()
        return hook
    
    # Register hooks on layers of interest
    # (adjust layer names based on specific model architecture)
    model.layer_6.register_forward_hook(get_activation('layer_6'))
    model.layer_9.register_forward_hook(get_activation('layer_9'))
    model.layer_12.register_forward_hook(get_activation('layer_12'))
    
    # Forward pass
    _ = model(x)
    
    return activations
```

### 5.4 Example: Extracting Embeddings

```python
import torch
import numpy as np
from pathlib import Path

# Assuming you've set up the environment and have the model loaded
# This is conceptual - actual implementation depends on your setup

def extract_embeddings_batch(model, ecg_batch, device='cuda'):
    """
    Extract embeddings from a batch of ECGs.
    
    Args:
        model: Loaded foundation model
        ecg_batch: numpy array of shape (batch, n_leads, n_samples)
        device: 'cuda' or 'cpu'
    
    Returns:
        embeddings: numpy array of shape (batch, feature_dim)
    """
    model.eval()
    with torch.no_grad():
        x = torch.from_numpy(ecg_batch).float().to(device)
        embeddings = model.extract_features(x)  # Model-specific method
        return embeddings.cpu().numpy()

# Process your entire dataset
def extract_all_embeddings(model, ecg_dataset, batch_size=64, device='cuda'):
    """
    Extract embeddings for an entire dataset.
    
    Args:
        model: Loaded foundation model
        ecg_dataset: List or array of ECG recordings
        batch_size: Batch size for processing
        device: 'cuda' or 'cpu'
    
    Returns:
        all_embeddings: numpy array of shape (n_samples, feature_dim)
    """
    all_embeddings = []
    
    for i in range(0, len(ecg_dataset), batch_size):
        batch = ecg_dataset[i:i+batch_size]
        batch_embeddings = extract_embeddings_batch(model, batch, device)
        all_embeddings.append(batch_embeddings)
    
    return np.vstack(all_embeddings)
```

### 5.5 Saving and Loading Embeddings

Once extracted, save embeddings to avoid recomputing:

```python
# Save embeddings
np.savez_compressed('embeddings.npz', 
                     embeddings=embeddings, 
                     labels=labels,
                     patient_ids=patient_ids)

# Load embeddings
data = np.load('embeddings.npz')
embeddings = data['embeddings']
labels = data['labels']
```

---

## Step 6: Adapt to Your Clinical Task

### 6.1 Evaluation Approaches

There are three common adaptation strategies:

| Approach | What's Trained | When to Use | Training Time* |
|----------|----------------|-------------|---------------|
| **Linear Probing** | Only classifier (linear head, e.g., logistic regression) | Small datasets (<1,000 samples) | Minutes |
| **Frozen Evaluation** | Classifier + attention head | Medium datasets (1,000-5,000) | ~30 min |
| **Fine-tuning** | All model weights | Large datasets (>5,000) | Hours |

> *Indicative training times; actual values depend on dataset size, embedding dimension, head architecture, and hardware. See [`script/FM_computation/FM_computation.md`](./script/FM_computation/FM_computation.md) for measured per-sample training times across models and hardware tiers.*

### 6.2 Linear Probing (Recommended for Small Datasets)

```python
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split

# Load your pre-extracted embeddings
embeddings = np.load('embeddings.npz')['embeddings']
labels = np.load('embeddings.npz')['labels']

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    embeddings, labels, test_size=0.2, random_state=42, stratify=labels
)

# Scale features (important for logistic regression)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train logistic regression
clf = LogisticRegression(
    max_iter=1000,
    class_weight='balanced',  # Handle imbalanced classes
    C=1.0,
    random_state=42
)
clf.fit(X_train_scaled, y_train)

# Predict probabilities for evaluation
y_pred_proba = clf.predict_proba(X_test_scaled)
```

### 6.3 Using ecg-fm-benchmarking for Full Pipeline

For an end-to-end pipeline (linear probing, frozen evaluation, or fine-tuning) across the 8 models supported by `ecg-fm-benchmarking`, configure paths and model/evaluation choices in [`run.sh`](https://github.com/AI4HealthUOL/ecg-fm-benchmarking/blob/main/run.sh) and follow the repo's documentation. Note the caveats on standardized preprocessing in §4.4 above.

### 6.4 Fine-tuning Best Practices

If fine-tuning, use these regularization strategies to prevent overfitting:

```python
# Key hyperparameters for fine-tuning
learning_rate = 1e-5  # Much lower than training from scratch
weight_decay = 0.01   # L2 regularization
warmup_steps = 500    # Gradually increase LR
epochs = 10-30        # Monitor validation loss for early stopping
dropout = 0.1-0.3     # Add dropout before classifier

# Discriminative learning rates (optional)
# Lower LR for encoder, higher for head
encoder_lr = 1e-5
head_lr = 1e-3
```

---

## Step 7: Evaluate Rigorously

### 7.1 Evaluation Metrics

| Task Type | Primary Metrics | Secondary Metrics |
|-----------|----------------|-------------------|
| **Binary Classification** | AUROC, AUPRC | Sensitivity, Specificity, F1 |
| **Multi-label Classification** | Macro AUROC, Micro AUROC | Per-class AUROC |
| **Regression** | MAE, RMSE | R², Calibration |

### 7.2 Required Evaluation Components

1. **Held-out Test Set**: Never use for hyperparameter tuning
2. **Confidence Intervals**: Use bootstrapping (n=1000 iterations)
3. **Subgroup Analysis**: Evaluate across demographics (age, sex, race)
4. **Baseline Comparisons**: 
   - Supervised model trained from scratch on same data
   - Traditional ML with hand-crafted features
   - Clinical risk scores (if applicable)

### 7.3 Evaluation Code Example

```python
from sklearn.metrics import roc_auc_score, average_precision_score
import numpy as np

def evaluate_with_bootstrap(y_true, y_pred_proba, n_bootstrap=1000):
    """
    Evaluate with bootstrap confidence intervals.
    
    Args:
        y_true: Ground truth labels
        y_pred_proba: Predicted probabilities
        n_bootstrap: Number of bootstrap iterations
    
    Returns:
        Dictionary with point estimates and 95% CIs
    """
    n_samples = len(y_true)
    
    # Point estimates
    auroc = roc_auc_score(y_true, y_pred_proba)
    auprc = average_precision_score(y_true, y_pred_proba)
    
    # Bootstrap
    auroc_bootstrap = []
    auprc_bootstrap = []
    
    for _ in range(n_bootstrap):
        idx = np.random.choice(n_samples, n_samples, replace=True)
        try:
            auroc_bootstrap.append(roc_auc_score(y_true[idx], y_pred_proba[idx]))
            auprc_bootstrap.append(average_precision_score(y_true[idx], y_pred_proba[idx]))
        except ValueError:
            continue  # Skip if only one class in bootstrap sample
    
    return {
        'auroc': auroc,
        'auroc_95ci': (np.percentile(auroc_bootstrap, 2.5), np.percentile(auroc_bootstrap, 97.5)),
        'auprc': auprc,
        'auprc_95ci': (np.percentile(auprc_bootstrap, 2.5), np.percentile(auprc_bootstrap, 97.5)),
    }

# Example usage
results = evaluate_with_bootstrap(y_test, y_pred_proba[:, 1])
print(f"AUROC: {results['auroc']:.3f} (95% CI: {results['auroc_95ci'][0]:.3f}-{results['auroc_95ci'][1]:.3f})")
```

### 7.4 Subgroup Analysis Template

```python
def subgroup_analysis(df, y_true, y_pred_proba, group_col):
    """
    Evaluate performance across subgroups.
    
    Args:
        df: DataFrame with demographic information
        y_true: Ground truth labels
        y_pred_proba: Predicted probabilities
        group_col: Column name for grouping (e.g., 'sex', 'age_group')
    
    Returns:
        DataFrame with per-subgroup performance
    """
    results = []
    
    for group_value in df[group_col].unique():
        mask = df[group_col] == group_value
        n_samples = mask.sum()
        
        if n_samples < 30:  # Skip small subgroups
            continue
            
        auroc = roc_auc_score(y_true[mask], y_pred_proba[mask])
        
        results.append({
            'group': group_value,
            'n_samples': n_samples,
            'auroc': auroc
        })
    
    return pd.DataFrame(results)
```

---

## Common Pitfalls and Troubleshooting

### ❌ Pitfall 1: Preprocessing Mismatch

**Problem**: Using different preprocessing than what the model was trained with. This is one of the most common reasons for poor FM performance. Standardized preprocessing pipelines in benchmarking frameworks may not match original pretraining conditions.

**Solution**: 
- **Always consult the original paper and repository** for exact preprocessing requirements
- Clone the original repo and use their data loading/preprocessing code directly when possible
- Do not assume that "standardized" preprocessing from benchmark frameworks is optimal
- Test both original and standardized preprocessing if results are unexpectedly poor

### ❌ Pitfall 2: Data Leakage

**Problem**: Patients appearing in both train and test sets.

**Solution**: Split by patient ID, not by ECG recording. Use stratified splits.

```python
# Correct: Split by patient
from sklearn.model_selection import GroupShuffleSplit

gss = GroupShuffleSplit(n_splits=1, test_size=0.2, random_state=42)
train_idx, test_idx = next(gss.split(X, y, groups=patient_ids))
```

### ❌ Pitfall 3: Overfitting with Fine-tuning

**Problem**: Fine-tuning on small datasets leads to worse performance than linear probing.

**Solution**: 
- Start with linear probing
- Use aggressive regularization (high dropout, low LR)
- Early stopping based on validation loss
- Consider frozen evaluation as a middle ground

### ❌ Pitfall 4: Ignoring Class Imbalance

**Problem**: Models predict majority class for all samples.

**Solution**: 
- Use class-weighted loss functions
- Monitor AUPRC in addition to AUROC
- Consider oversampling minority class

### ❌ Pitfall 5: Wrong Sampling Rate

**Problem**: Feeding 500 Hz ECGs to a model expecting 250 Hz.

**Solution**: Always resample to the model's expected rate.

```python
import resampy
ecg_resampled = resampy.resample(ecg, sr_source=500, sr_target=250, axis=-1)
```

---

## Resources and Links

### Model Repositories

| Model | Repository | Weights |
|-------|------------|---------|
| ECGFounder | [GitHub](https://github.com/PKUDigitalHealth/ECGFounder) | [HuggingFace](https://huggingface.co/PKUDigitalHealth/ECGFounder) |
| ECG-JEPA | [GitHub](https://github.com/sehunfromdaegu/ecg_jepa) | [Google Drive](https://drive.google.com/file/d/1gMOT4xjQQg0GZkY1iE6NuDzua4ALw00l/view) |
| HuBERT-ECG | [GitHub](https://github.com/Edoar-do/HuBERT-ECG) | [HuggingFace](https://huggingface.co/Edoardo-BS) |
| ST-MEM | [GitHub](https://github.com/vuno/ST-MEM) | [Google Drive](https://drive.google.com/file/d/14nScwPk35sFi8wc-cuLJLqudVwynKS0n/view) |
| MERL | [GitHub](https://github.com/cheliu-computation/MERL-ICML2024) | [Google Drive](https://drive.google.com/drive/folders/13wb4DppUciMn-Y_qC2JRWTbZdz3xX0w2) |
| ECGFM-KED | [GitHub](https://github.com/control-spiderman/ECGFM-KED/) | [Zenodo](https://zenodo.org/records/14881564) |
| ECG-CPC | [GitHub](https://github.com/AI4HealthUOL/ecg-fm-benchmarking) | [Figshare](https://figshare.com/articles/dataset/ECG-CPC_Checkpoint_zip/30192604) |
| ECG-FM | [GitHub](https://github.com/bowang-lab/ECG-FM/) | [HuggingFace](https://huggingface.co/wanglab/ecg-fm) |
| DeepECG-SSL | [GitHub](https://github.com/HeartWise-AI/DeepECG_Docker) | [HuggingFace](https://huggingface.co/heartwise/SSL_Pretrained_model/tree/main) |
| MELP | [GitHub](https://github.com/HKU-MedAI/MELP) | [HuggingFace](https://huggingface.co/fuyingw/MELP_Encoder) |
| ECG-ESI | [GitHub](https://github.com/comp-well-org/ESI) | [Google Drive](https://drive.google.com/drive/folders/1I3ECWBEm-Yxhzl1xgx5JE-tEhDRDtN0o) |
| HeartLang | [GitHub](https://github.com/PKUDigitalHealth/HeartLang) | [HuggingFace](https://huggingface.co/PKUDigitalHealth/HeartLang/) |

### Benchmark Datasets

| Dataset | Access | Link |
|---------|--------|------|
| PTB-XL | Open | [PhysioNet](https://physionet.org/content/ptb-xl/1.0.3/) |
| MIMIC-IV-ECG | Credentialed | [PhysioNet](https://physionet.org/content/mimic-iv-ecg/1.0/) |
| CODE-15% | Open | [Zenodo](https://zenodo.org/records/4916206) |
| Chapman | Open | [Figshare](https://figshare.com/articles/dataset/Chapman_ECG_dataset/25558926) |
| CPSC 2018 | Open | [PhysioNet](https://physionet.org/content/challenge-2020/1.0.2/) |

### Additional Documentation

- [ecg-fm-benchmarking README](https://github.com/AI4HealthUOL/ecg-fm-benchmarking)
- [ECG Foundation Models Survey](https://arxiv.org/abs/2509.25095)
- [Computational Benchmarks](./script/FM_computation/FM_computation.md)

---

*Last updated: April 2026*


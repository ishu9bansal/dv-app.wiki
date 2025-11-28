# **Introduction**

This document presents a comprehensive architectural deep dive into our Domestic Violence (DV) Detection System. The goal of the system is to identify distress or high-risk situations through natural speech patterns and trigger timely, privacy-preserving safety actions. We outline the end-to-end flow of the solution—starting from audio capture and processing to model inference, decision logic, and alert mechanisms. This deep dive covers four core components: the **High-Level Pipeline Flow**, the **MVP Architecture**, the **Target Architecture**, and the **Model Metrics** used to evaluate performance. Together, these sections provide a clear view of how the system evolves from a rapid, functional prototype to a robust, multimodal, production-grade safety intelligence platform. This foundation ensures reliability, ethical operation, and long-term scalability as the solution and its models improve.

---

# High-Level Pipeline Flow

## 1) VAD — Voice Activity Detection

**Purpose:** detect when speech is present so you only run expensive processing (ASR / feature extraction / model inference) when there’s voice. Saves CPU, battery and reduces false positives from silence/noise.

**What it outputs:** time segments (start, end) of speech, or a continuous `is_speech` boolean stream at short intervals (e.g., every 20–50 ms).

**Implementation tips**

* Use a light-weight on-device VAD (WebRTC VAD, Silero VAD, or a tiny neural VAD).
* Parameters: aggressiveness tradeoff: higher aggressiveness → fewer false positives (non-speech detected) but may clip low-volume speech. Start moderate.
* Post-process: merge adjacent segments separated by <200–300 ms (short pauses are normal). Discard segments shorter than e.g. 300 ms.
* Output a buffer/window of the last N seconds (e.g., 5–10s) to feed downstream.

**Edge cases:** background TV/music → use energy + spectral features to reduce false positives. If noisy, increase VAD sensitivity and rely more on consecutive-frame logic downstream.

---

## 2) ASR — Automatic Speech Recognition (optional, for text features)

**Purpose:** convert spoken audio to text so you can use lexical and semantic cues (threat words, pleas, "help", "stop", repeated requests, profanity tokens, negations).

**When to use:** if lexical cues improve detection and you can afford ASR compute and privacy tradeoffs. If on-device ASR is too heavy, use a light keyword-spotter or run ASR server-side with strong privacy controls.

**Implementation tips**

* For on-device: use compact models (Tiny Whisper, Vosk offline, small Conformer models) and run only on VAD-positive segments.
* For server: encrypt speech during transit, only transmit when user consented; provide offline fallback.
* Post-ASR processing: normalize text, remove ASR artifacts, and run simple keyword/regex checks before heavier NLP embedding pipelines.

**ASR failure modes**

* Low SNR, accented speech, short exclamations → noisy transcripts. Treat ASR output probabilistically (use confidence scores): low-confidence transcripts should be weighed less in fusion.

---

## 3) Feature extraction

**Purpose:** convert raw audio (and/or text) into numerical inputs the model expects.

**Audio features**

* Short-term: log-mel spectrograms, MFCCs, energy, pitch/F0 contour, speaking rate, jitter/shimmer.
* Long-term/conversational features: pause density, turn-taking metrics, RMS variance, trending pitch over last N seconds.

**Text features**

* Tokenize and obtain embeddings (DistilBERT / small transformer), sentiment score, presence of keywords/phrases (`"help"`, `"stop"`, `"don’t"`, threats), repeated words.

**Practical choices**

* Extract features in sliding windows aligned with VAD frames (e.g., window length 1s, hop 0.5s) or variable-length segments based on VAD.
* Keep feature pipelines fast: precompute mel spectrogram frames in streaming fashion; use fixed-size inputs for the model (pad/trim).

**Output:** feature vectors or tensors per time-step (frame) that will be fed to the model. Also pass metadata: ASR confidence, background-noise estimate, device ID, timestamp.

---

## 4) Model inference

**Purpose:** take the features and produce a per-frame or per-segment prediction (e.g., probability of `high_stress`).

**Architectures**

* Frame-wise CNN on spectrograms (outputs softmax per frame).
* Sequence models (LSTM/Transformer) that use multiple consecutive frames to smooth predictions.
* Multimodal fusion (audio + text): combine audio encoder and text encoder outputs to get final probability.

**Output:** `p = P(high_stress)` (float between 0 and 1), optionally other labels (anger, sadness, crying).

**Practical tips**

* Use soft outputs (probabilities) not hard labels to enable downstream debounce logic.
* Keep inference time low: aim for <200–300 ms for near-real-time. For mobile, use quantized models or smaller architectures.
* Attach confidence & quality metrics (ASR confidence, SNR) to the prediction.

---

## 5) Decision logic (debounce / consecutive positives / verification)

This is the critical safety layer between model output and a real-world alert. It dramatically reduces false alarms while keeping responsiveness.

### Goals of decision logic

* Smooth noisy per-frame predictions
* Require temporally consistent evidence before alerting
* Use secondary checks (keywords, escalation patterns) to reduce false positives

### Common strategies

**A. Sliding-window aggregation (recommended)**

* Maintain a sliding time window `W` (e.g., 10–20 seconds).
* Aggregate frame probabilities into a score S within that window: e.g. `S = mean(p)` or `S = weighted_mean(p, weights)` where recent frames weigh more.
* Trigger if `S >= T_window` (e.g., `T_window = 0.6`) AND at least `k` frames within window have `p >= T_frame` (e.g., `T_frame = 0.7`, `k = 3`).

**B. N consecutive positive frames (simple)**

* If you get `N` consecutive frames where `p >= T_frame`, trigger.
* Example: `N = 4` frames at 1-second granularity means 4 continuous seconds of high-stress.

**C. Debounce + hysteresis**

* Once triggered, require a stronger negative evidence to clear the alert (prevents flapping). For example, after an alert, only clear after 3 consecutive windows with `S < 0.3`.

**D. Multi-signal verification**

* Require at least one additional cue before final alert for emergency (configurable): e.g., presence of keyword `"help"` in ASR OR very high audio stress probability (>0.9) OR repeated yelling + crying sound. This reduces false alarms from, say, a movie playing.

**E. Escalation tiers (graded response)**

* **Tier 1 (monitor):** detected but not alerted (log, silent flag).
* **Tier 2 (soft alert):** push a silent notification to the user or trusted contact; show “Are you ok?” with quick cancel.
* **Tier 3 (emergency):** if confirmed or multiple Tier-2s within short timeframe, escalate to emergency contacts or services.

### Example parameter set (good starting point)

* Frame duration: 1 s (model outputs per second)
* Window `W`: 12 s (12 frames)
* `T_frame`: 0.75
* `T_window` (mean over W): 0.6
* `k` (number of frames in W with `p >= T_frame`): 4
* Debounce: require `M=2` windows back-to-back meeting condition to trigger emergency (optional)
* Post-trigger clear: require 3 consecutive windows with mean < 0.3

These values should be tuned on validation data to reach your target recall/FPR balance.

### Pseudocode (streaming)

```python
# streaming input: for each second/frame produce p (prob), asr_conf, snr
window = deque(maxlen=12)  # 12s
consecutive_window_hits = 0

for frame in stream():
    p = model.predict(frame.features)
    window.append(p)

    mean_p = mean(window)
    high_count = sum(1 for x in window if x >= 0.75)

    window_condition = (mean_p >= 0.6) and (high_count >= 4)

    if window_condition:
        consecutive_window_hits += 1
    else:
        consecutive_window_hits = 0

    if consecutive_window_hits >= 2:
        # optional extra verification
        if keyword_detected_recently() or asr_conf_high() or snr_good():
            trigger_alert()
            # enter cooldown/hysteresis
            consecutive_window_hits = 0
```

---

## 6) Alert trigger

**Purpose:** safely escalate once decision logic deems it necessary.

**Alert types**

* Silent message to trusted contacts (text/secure signal) with location and short encrypted audio clip or metadata.
* Push notification to the user (quick cancel).
* Request verification (automated short question “Are you safe?” — respond or cancel).
* Escalate to emergency services only under strict policy (legal/regulatory constraints).

**What to send**

* Minimal required metadata: time, confidence score, short context (X sec), contact ID.
* If audio is transmitted, encrypt it and keep retention short. Ideally, send only derived features or anonymized indicators to protect privacy.

**Safety/user experience**

* Provide an *easy cancel* that does not raise suspicion (e.g., hidden cancel gesture).
* Allow configurable alert policy (immediate family vs. silent check-in vs. 1-call-then-escalate).
* Offer a “false alarm” log so users can see what triggered the system and correct model behavior (with consent).

---

## 7) Failures & mitigations

* **False positives:** mitigate via multi-signal verification, require multiple windows, include keyword checks.
* **False negatives (missed stress):** tune thresholds towards recall in test data; use multimodal signals.
* **ASR errors:** treat ASR text as low-trust when confidence is low; rely more on audio features.
* **Battery / compute constraints:** run VAD + lightweight model on-device; offload heavy model to server only when necessary and permitted.

---

## 8) Logging, auditing and continuous learning

* Log anonymized model outputs, decisions and metadata (with explicit consent) so you can analyze false positives/negatives and retrain.
* Keep an audit trail (who was alerted, when) stored securely for debugging and compliance.

---

## 9) Quick summary flow (single-pass)

1. **VAD** finds speech segment → push segment to processing buffer.
2. **ASR** runs (if enabled) → produce transcript + confidence.
3. **Feature extraction** computes spectrogram + prosodic features + text embeddings.
4. **Model** returns per-frame `p` for `high_stress`.
5. **Decision logic** aggregates `p` over sliding window; applies `k`/`T_frame`/`T_window` checks, keyword checks, and debounce.
6. **Alert trigger** executed according to escalation policy (soft/confirm/emergency) with safe UX & encryption.
7. **Hysteresis** to avoid flapping; logging for later review.

---

# MVP Architecture


## **MVP Goal**
A fast, practical version of DV audio detection using **an existing off-the-shelf emotion model** (no heavy training), a simple **mapping layer**, and a **rule-based decision engine**.

It is optimized for:
- Quick implementation  
- Early testing with real users  
- Producing meaningful DV signals from general emotion models  
- Safety-first alerting  

---

## **MVP — Key AI Methods Used**
### **A. Speech Processing (Audio ML)**
- **VAD (Voice Activity Detection):**  
  Lightweight neural or heuristic model (WebRTC VAD, Silero VAD) to isolate speech.

- **Speech Emotion Recognition (SER):**  
  Off-the-shelf model using **Self-Supervised Learning (SSL)** architectures such as:
  - wav2vec 2.0  
  - wav2vec-based emotion classifiers  
  - CNN + spectrogram-based SER models  

These models output **emotion class probabilities** such as angry, sad, fear, neutral.

### **B. Mapping / Adapter Layer**
- **Deterministic mapping:**  
  E.g., {angry, fear, sad} → high stress → possible DV  
- **Optional: Light ML Layer**  
  Logistic regression or small MLP trained on embeddings to improve calibration.

### **C. Rule-Based Decision Logic**
No deep learning here — instead:
- Sliding window averaging  
- Debounce logic  
- Threshold checks  
- Keyword detection (optional)  
- Multi-signal verification (audio + probability trends)  

### **Technologies**
- PyTorch  
- Torchaudio  
- ONNX Runtime (for mobile inference)  

---

## **MVP — Datasets Used & Prerequisites**
Since MVP does **not** train a new model, the datasets are those used by the **underlying SER model**. Commonly:

### **Public Emotion Datasets**
- **RAVDESS** — acted emotional speech  
- **CREMA-D**  
- **SAVEE**  
- **IEMOCAP** — semi-natural dyadic emotional interactions  
- **Emotion Speech Datasets** used to pretrain wav2vec emotion models  

### **Prerequisites**
- Basic DV label definitions  
- Mapping rules  
- Sample audio tests  
- Small internal set of DV-simulated roleplays (optional but recommended)

---

## **MVP — Open Source Resources Leveraged**
- **Models**
  - `r-f/wav2vec-english-speech-emotion-recognition`
  - Any HuggingFace SER model  
  - Silero VAD / WebRTC VAD  

- **Libraries**
  - PyTorch / Torchaudio  
  - ONNX Runtime (mobile)  
  - HuggingFace Transformers / Datasets  

- **Tools**
  - Librosa (signal processing)  
  - ffmpeg for audio normalization  

---
```mermaid
flowchart

%% INPUT AND PREPROCESSING
A["Microphone Input
(Streaming Audio)"] --> B["VAD
(Voice Activity Detection)"]

B -->|Speech Detected| C["Audio Segment Buffer
(1–5s Segments)"]

%% BASE MODEL
C --> D["Baseline Emotion Model
(e.g., wav2vec SER)"]
D --> D1["Emotion Probabilities
+ Optional Embeddings"]

%% ADAPTER / MAPPING
D1 --> E["Adapter / Mapping Layer
(Map Emotion → DV Labels)
+ Calibration"]

%% DECISION ENGINE
E --> F["Decision Logic
(Sliding Window,Debounce, Verification)"]
F --> G["Tiered DV Detection Output
{monitor, soft_alert, emergency_alert}"]

%% ALERT & UX
G --> H["Alert Module
(Silent Notification,
Check-in,
Emergency Escalation)"]
H --> I["Mobile UX
(Stealth Mode,
Cancel Option,
Consent Controls)"]

%% TELEMETRY
F --> T["Telemetry / Logs
(Opt-in,
Encrypted,
Local/Cloud)"]

```

---

# Target Architecture

## **Final Goal**
A production-grade, highly robust, **multimodal DV detection system** combining:
- Speech analysis  
- NLP / ASR features  
- Temporal context modeling  
- Model lifecycle / update framework  

This architecture aims for:
- High accuracy  
- On-device feasibility  
- Safety, privacy, and ethical compliance  
- Continuous improvements & swappable models  
- Multimodal verification of DV indicators  

---

## **Final Architecture — Key AI Methods Used**

## **A. Audio ML (Advanced Speech Processing)**
### **1. Fine-Tuned / Distilled Wav2Vec2**
- Self-supervised learning representation model  
- Fine-tuned specifically for DV cues  
- Embedding-based detection of stress, anger, fear, threatening tone  

### **2. Audio Feature Extraction**
- Mel spectrograms  
- Energy, pitch, F0  
- Jitter, shimmer  
- Background noise estimation  

### **3. Speaker Diarization (Optional)**
- Identifies who is speaking  
- Helps isolate victim vs aggressor cues  

---

## **B. NLP + ASR**
### **1. On-Device ASR**
- Produces transcripts available for:  
  - Keyword spotting (“stop”, “help”, yelling, threats)  
  - Sentiment analysis  
  - Linguistic features (commands, negation, coercion)

Tech:
- Whisper tiny / Vosk / snmall Conformer ASR

### **2. Text Embedding Models**
- Small BERT or DistilBERT  
- Lexical + semantic embeddings  
- Sentiment classifiers  

---

## **C. Multimodal Fusion (AI + ML Pipeline)**
### **Fusion Adapter / DV Head**
Takes in:
- Audio embeddings  
- Text embeddings  
- Context features  

Combines them using:
- Lightweight MLP  
- Attention-based fusion  
- Probabilistic calibration (temperature scaling)

Outputs:
- DV labels (high-risk, verbal abuse, threats, distress)  
- Calibrated scores  

---

## **D. Temporal ML**
### **Sequence / Time Modeling**
- Bi-LSTM or small transformer  
- Models escalation patterns, repeated screaming, threats  
- Understands time trends in stress signals  

---

## **E. Decision Engine (Safety Layer)**
Not pure AI, but rule-based + AI-supported:
- Sliding window  
- Hysteresis  
- Multi-signal verification  
- Consent-aware rules  
- Context-aware escalation  

---

## **Final Architecture — Datasets & Prerequisites**

## **1. Training Datasets (Multi-Stage)**
### **Emotion Pretraining Datasets**
Same as MVP:
- IEMOCAP  
- RAVDESS  
- CREMA-D  
- EMO-DB  

### **DV-Specific Fine-Tuning Datasets (Critical)**
- **Roleplay DV dataset** (you will build)  
- **Anonymized help-line call fragments** (with NGO partnerships)  
- **Stress / physiological-emotion datasets:**  
  - MSP-Podcast  
  - VOX dataset (speech variability)  

These help the model generalize beyond acted emotion.

---

## **2. Prerequisites**
- Well-defined DV label taxonomy  
- Annotation guidelines  
- Inter-annotator agreement targets  
- Ground truth labeling done by trained annotators  
- Noise-augmented training data for robustness  
- Device diversity tests (different microphones, environments)

---

## **Final Architecture — Open-Source Resources Leveraged**

### **Models**
- **Wav2Vec2 Base / Large**  
- **Wav2Vec2 XLSR** (multilingual)  
- **DistilBERT**  
- **Whisper tiny / base** for on-device ASR  

### **Audio Tools**
- PyTorch  
- Torchaudio  
- WebRTC VAD  
- Silero VAD  
- Pyannote (for diarization, if needed)

### **Fusion & Model Deployment**
- ONNX Runtime Mobile  
- TFLite  
- CoreML  
- HuggingFace Transformers  

### **Training Infrastructure**
- HuggingFace Datasets  
- PyTorch Lightning (optional)  
- Nvidia CUDA toolchain  

### **Data Augmentation**
- Audiomentations  
- SpecAugment  

---

```mermaid
flowchart

%% ===============================
%% INPUT PIPELINE
%% ===============================

A["Microphone Input
(Continuous Audio Stream)"] --> B["VAD + Audio Quality Check
(Noise Level, SNR, Energy)"]
B -->|Speech Segments| C["Smart Audio Buffer
(Recent 5–30s)"]

%% ===============================
%% AUDIO + TEXT PROCESSING
%% ===============================

C --> D["Audio Encoder
(Fine-Tuned Wav2Vec2 / Distilled Student Model)"]
C --> K["Keyword Spotter
(On-Device Small Model)"]
C --> L["On-Device ASR
(Transcript + Confidence)"]

L --> M["Text Encoder
(Small Transformer
+ Sentiment + Keyword Features)"]
K --> M

%% ===============================
%% CONTEXT LAYER
%% ===============================

D --> N["Temporal Context Module
(Streaming Transformer / Bi-LSTM)"]
M --> N

%% ===============================
%% DV HEAD / ADAPTER
%% ===============================

N --> O["Fusion Adapter / DV Head
(Audio + Text + Context Fusion)
Calibrated DV Probabilities"]

%% ===============================
%% DECISION ENGINE
%% ===============================

O --> P["Decision Logic / Policy Engine
(Sliding Window,
Debounce,
Multi-Signal Verification,
Thresholds)"]
P --> Q["Tiered DV Output
{monitor, soft_alert, emergency_alert}"]

%% ===============================
%% ALERT & UX
%% ===============================

Q --> R["Alert Orchestrator
(Stealth Mode,
Check-In,
Trusted Contacts,
Emergency Workflow)"]
R --> S["Mobile UX Layer
(Silent UI,
Cancel Gesture,
Consent Settings)"]

%% ===============================
%% TELEMETRY / MODEL OPS
%% ===============================

P --> T["Telemetry + Analytics
(Encrypted Events,
Score Trends,
False Positives,
A/B Tests)"]
O --> U["Model Lifecycle Mgmt
(Model Switching,
Versioning,
Remote Configs)"]
```

---

# **Side-by-Side Summary**

| Aspect | MVP Architecture | Final Target Architecture |
|--------|------------------|---------------------------|
| **Models** | Off-the-shelf emotion model | Fine-tuned + multimodal DV model |
| **Inputs** | Audio only | Audio + ASR + Text + Keywords + Context |
| **ML Methods** | SER + mapping | Multimodal fusion + sequence modeling |
| **Decision Logic** | Rule-based | Context-aware + multi-signal verification |
| **Data** | Public emotion datasets | Fine-tuned DV dataset + multi-source data |
| **Deployment** | ONNX export of baseline model | Quantized multimodal pipeline; versioned lifecycle |
| **Accuracy** | Moderate | High, robust to noise and language diversity |
| **Safety Features** | Thresholding | Full policy engine + user control + escalation tiers |

---

# Model Metrics
To evaluate model performance, we use a combination of **classification**, **operational**, and **safety-critical** metrics. These capture not only the accuracy of DV detection on labeled data but also the reliability of the system in real-world high-risk scenarios.

---

## **1. Core Classification Metrics**

### **Accuracy**

Measures the overall proportion of correctly classified segments across all DV labels.
Useful for high-level sanity checks, but less informative for imbalanced data (DV-positive events are rare).

### **Precision**

Precision = TP / (TP + FP)
Indicates how often the model is correct when it predicts a DV event.
High precision reduces false alarms and prevents unnecessary or unsafe escalations.

### **Recall (Sensitivity)**

Recall = TP / (TP + FN)
This is a critical metric for DV detection because missing real distress is dangerous.
Prioritized especially for **high-risk DV and high-stress classes**.

### **F1 Score**

Harmonic mean of precision and recall.
Balances false positives and false negatives.
Reported per class (e.g., high-stress, threat, verbal abuse).

### **Macro & Weighted F1**

Macro-F1 treats all classes equally, useful for measuring fairness across labels.
Weighted-F1 accounts for class imbalance and gives an overall performance measure.

### **ROC-AUC & PR-AUC**

* **ROC-AUC** evaluates how well the model separates positive vs. negative DV states.
* **Precision-Recall AUC** is especially useful when DV events are rare.

---

## **2. Operational & Real-Time Metrics**

### **False Positive Rate (FPR)**

Number of incorrect DV alerts per hour or per day.
Critical to maintain user trust and avoid unnecessary panic.

### **False Negative Rate (FNR)**

Probability of **missing a DV event**.
In DV detection, this is one of the most safety-critical metrics.
We track FNR separately for “high-stress” and “high-risk” labels.

### **Latency**

Time taken for:

1. Audio segment processing
2. Model inference
3. Decision logic completion

goal: **< 300 ms per segment on mobile**.

### **Memory Footprint & Model Size**

Important for mobile deployment; aims:

* Model size: **<50MB** (post-quantization)
* RAM usage: **minimal**, low CPU load

---

## **3. Robustness Metrics**

### **Noise Robustness Score**

Performance under:

* Background noise
* Phone call compression
* Outdoor environments
* TV/music interference

Measured as drop in F1/recall under various SNR conditions.

### **Cross-Device Generalization**

Measures how well the model performs across:

* Different phone microphones
* Different brands
* Varying sampling rates

---

## **4. Fairness & Bias Metrics**

To ensure equitable performance across diverse users:

* **Recall parity across gender, age, and accents**
* **Equal Error Rate** for major demographic groups

---

## **5. End-to-End Safety Metrics**

### **False Alerts per User per Month**

Monitors real-world safety impact.
Target: **≤ 1 false alert per 30 days** (configurable).

### **Alert Confirmation Rate**

How often soft alerts escalate or get canceled.

### **Safety Incidents Avoided**

From pilot programs (with consent), track successful interventions and help events triggered by the system.

---

# **Closure**

The architecture detailed in this document demonstrates how our solution balances technological sophistication with user safety, privacy, and ethical responsibility. By progressing from a simple, adaptable MVP to a mature, multimodal Target Architecture—and grounding our decisions in rigorous evaluation metrics—we ensure the system remains both effective and trustworthy. This deep dive serves as a blueprint for future enhancements, model refinements, and product integrations, supporting a continuous improvement lifecycle. As the system evolves, these architectural principles will help maintain reliability, safeguard users, and enable responsible innovation in sensitive real-world environments.

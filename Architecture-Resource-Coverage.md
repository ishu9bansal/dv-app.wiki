# ✅ **1. MVP Architecture — Full Explanation**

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

# ✅ **2. Final Target Architecture — Full Explanation**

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

# **Final Architecture — Key AI Methods Used**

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

# **Final Architecture — Datasets & Prerequisites**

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

# **Final Architecture — Open-Source Resources Leveraged**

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

# 🚀 **Side-by-Side Summary**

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


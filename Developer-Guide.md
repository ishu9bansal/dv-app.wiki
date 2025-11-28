# High-level goals

1. **Fast MVP**: use an existing emotion model as-is + a light adapter mapping to DV labels so the app can run quickly and safely.
2. **Target system**: robust, calibrated, multimodal, on-device-capable DV-detection model with a pluggable adapter and hardened decision logic for production alerts.

---

# Legend / conventions

* “Model” = inference artifact (probabilities, logits, embeddings)
* “Adapter” = deterministic or learned mapping converting model outputs → DV labels + scores
* “Decision Logic” = streaming aggregation, debounce, verification, escalation
* “On-device” = runs without server; fallback to server when permitted

---

# A) INITIAL ARCHITECTURAL DESIGN (MVP)

Goal: minimal engineering to get accurate-enough DV signals and safe alerting.

## Components (MVP)

1. **Audio Capture & Buffer**

   * Input: raw PCM audio (16 kHz mono preferred), streaming buffer (circular, N seconds).
   * Output: frames/segments (e.g., 1s frames or VAD segments).

2. **VAD (lightweight)**

   * Purpose: reduce wasted compute by selecting speech frames.
   * Output: speech segments (start,end) or boolean per frame.

3. **Baseline Emotion Model (off-the-shelf)**

   * Example: `r-f/wav2vec-english-speech-emotion-recognition` (wav2vec-based).
   * Input: 1s–5s audio segment (as model requires).
   * Output: class probability vector `p_emotion` (vector of emotions), optionally `embedding` and `logits`.

4. **Adapter (Mapping Layer)** — *core MVP idea*

   * Implementation: deterministic mapping + lightweight calibrator (logistic regression on top of model probs or embeddings).
   * Input: `p_emotion` and/or `embedding`; optionally ASR keywords.
   * Output: `{dv_label, dv_score}` where `dv_label ∈ {no_dv, possible_dv, high_risk}` and `dv_score ∈ [0,1]`. Also return original `p_emotion` for backward compatibility.

5. **Decision Logic (Streaming / Debounce / Verification)**

   * Sliding window aggregator (e.g., 12s window), thresholds (T_frame, T_window), optional keyword check, N consecutive-window requirement.
   * Output: tiered signal `{monitor, soft_alert, emergency_alert}` with confidence and metadata.

6. **Alert Module (App UX)**

   * Triggers app flows: silent check-in UI, trusted contact SMS/secure message, emergency escalation.
   * Handles stealth cancel, fake cancel, logging.

7. **Telemetry & Local Logging** (opt-in)

   * Store anonymized decisions, short encrypted snippets for review (user consented).

## Data flow (MVP) — ASCII

```
[Mic] -> [VAD] -> [Segment Buffer]
           |-> on segment:
               -> [Baseline Emotion Model] -> p_emotion, embedding
               -> [Adapter] -> dv_score
               -> [Decision Logic (windowed)] -> alert_decision
               -> [Alert Module / UX]
```

## MVP Interfaces (concrete)

* Baseline model output example:

  ```json
  {
    "emotion_probs": {"angry":0.5,"sad":0.2,"neutral":0.2,"happy":0.1},
    "embedding": [0.01, -0.12, ...], // float vector
    "logits": [...]
  }
  ```
* Adapter output:

  ```json
  {
    "dv_label": "possible_dv",
    "dv_score": 0.78,
    "origin": "wav2vec-v1"
  }
  ```
* Decision logic output:

  ```json
  {
    "tier": "soft_alert",
    "reason": "window_mean>=T && high_count>=k",
    "confidence": 0.66
  }
  ```

## MVP Notes & tradeoffs

* Quick to implement; uses existing model quality.
* Mapping must be conservative to avoid false positives; tune thresholds on small in-domain dataset.
* On-device feasibility depends on the chosen baseline model size — many wav2vec variants are large and will need quantization or a smaller student model for mobile.

---

# B) FINAL / TARGET ARCHITECTURAL DESIGN

Goal: production-grade robustness, multimodal reasoning, strong on-device performance, easy model swapping, and continuous lifecycle.

## Key principles

* **Modular & Pluggable**: any model can be swapped as long as it honors the standard model-adapter interface.
* **Multimodal fusion**: combine audio, text (ASR), and conversational context features for robust DV inference.
* **Lightweight production model**: distilled student model or small wav2vec variant fine-tuned on DV labels + quantized for mobile.
* **Calibrated scores & adapter**: learned adapter (MLP/logReg) trained on embeddings to produce comparable DV score across model versions.
* **Safety-first decision logic**: multi-signal verification + human-in-loop policies where needed.

## Components (target)

1. **Audio Capture & Smart Buffer**

   * Circular buffer with timestamps, VAD metadata, device metadata, energy/SNR estimate.

2. **Advanced VAD + Speaker Diarization (optional)**

   * Separate speakers (victim vs other) if feasible; diarization helps map who is distressed.

3. **ASR (on-device small model or keyword-spotter)**

   * Output: transcripts + ASR confidence. Also run targeted keyword spotting (e.g., “help”, “stop”, threats).

4. **Text Encoder (small transformer)**

   * Input: ASR transcripts; output: embeddings and textual features (sentiment, keywords count).

5. **Audio Encoder (fine-tuned wav2vec2 / distilled student)**

   * Trained/fine-tuned to produce embeddings sensitive to DV signals (prosody + paralinguistics).

6. **Temporal Context Module (sequence model)**

   * Small transformer or bi-LSTM that consumes sequences of audio+text embeddings over time to model escalation patterns and context.

7. **Adapter / DV Head (learned fusion)**

   * Small fusion MLP that consumes: audio embedding, text embedding, context encoding, and auxiliary signals (SNR, ASR_conf, speaker_role) → outputs calibrated DV probabilities and multiple DV sub-labels (e.g., `stress`, `verbal_abuse`, `threat`, `crying`).

8. **Decision Logic & Policy Engine**

   * Sliding window, hysteresis, multi-signal verification, escalation policy engine with configurable parameters fetched via remote config.

9. **Alert & Response Orchestrator**

   * UI engine, secure messaging, emergency call API (with legal checks), stealth UX controls, human reviewer path.

10. **Model Management & Telemetry**

    * Versioned models, A/B rollout, telemetry pipeline (privacy-preserving), analytics dashboards, retraining pipeline.

## Data flow (target) — ASCII

```
[Mic] -> [VAD] -> [Segment Buffer]
           |-> For each segment:
               -> [Audio Encoder] -> audio_emb
               -> [ASR (or keyword spotter)] -> transcript, asr_conf
               -> [Text Encoder] -> text_emb
               -> [Context Buffer + Temporal Module] -> context_emb
               -> [Adapter/DV Head (fusion)] -> dv_probs, sublabels
               -> [Decision Logic (windowed, verification)] -> alert_decision
               -> [Alert Orchestrator / UX]
               -> [Telemetry / Encrypted Audit Log]
```

## Target Interfaces (concrete)

* Audio encoder output:

  ```json
  {"audio_embedding": [float32 x D], "audio_conf": 0.92}
  ```
* Text encoder output:

  ```json
  {"text_embedding": [float32 x E], "keywords": ["help"], "asr_conf": 0.85}
  ```
* Adapter (fusion) output:

  ```json
  {
    "dv_probs": {"high_risk": 0.78, "verbal_abuse": 0.63, "distress_plea": 0.9},
    "calibrated_score": 0.82,
    "meta": {"model_version":"v1.2.0","latency_ms":120}
  }
  ```

## Decision logic (target) — more sophisticated

* **Windowed aggregation** using context-aware weighting (newer frames higher weight).
* **Escalation rules**:

  * If `calibrated_score >= 0.9 && keyword('help')` -> immediate emergency tier (requires additional policy check).
  * If `mean(window) >= 0.7 && high_count>=k` -> soft_alert, send silent check-in.
  * If `mean(window) >= 0.6` for 2 windows separated by <30s -> escalate.
* **Speaker-aware logic**: only escalate if the speaker identified as the user is the one with high score (diarization required).
* **Human review hook**: for Tier-3 auto-alerts optionally queue a rapid human verification (if allowed and feasible).

## Deployment & Model Ops

* **Model formats**: export to ONNX + quantized TFLite/CoreML as needed. Provide a small fallback model for older devices.
* **Swappable models**: Adapter is the only component needing retraining when swapping models—app logic unchanged.
* **Rollout**: staged release via feature flags and A/B testing, monitor false positive/negative rates and user safety incidents.

---

# C) Full pipeline — end-to-end pseudocode (target)

```python
# streaming loop pseudo
buffer = CircularBuffer(seconds=30)
window = SlidingWindow(frames=12)

while True:
    frame = read_audio_frame()  # 20-100ms
    buffer.append(frame)
    if vad.detect_speech(frame):
        segment = buffer.get_recent_segment(sec=3)  # 1-5s chunk
        audio_emb, audio_meta = audio_encoder(segment)
        transcript, asr_conf = asr.run(segment)  # optional
        text_emb = text_encoder(transcript) if transcript else None

        context_emb = temporal_module.update(audio_emb, text_emb)
        dv_out = adapter.fuse(audio_emb, text_emb, context_emb, audio_meta, asr_conf)

        window.push(dv_out["calibrated_score"])
        decision = decision_engine.evaluate(window, dv_out, keywords=dv_out["keywords"])

        if decision.tier == "emergency_alert":
            orchestrator.trigger_emergency_decision(decision)
        elif decision.tier == "soft_alert":
            orchestrator.trigger_soft_alert(decision)

        telemetry.log(decision, dv_out, audio_meta)
```

---

# D) Practical parameters & initial defaults (to tune)

* Frame length: 1s segments (model-dependent).
* Window length: 10–15s (12 frames) with hop 1s.
* T_frame initial: 0.75, T_window initial: 0.6, high_count k=4, require 2 consecutive windows for emergency.
* Calibrate scores with temperature scaling using in-domain validation set.

(Tune these on held-out DV-labeled data to reach acceptable recall vs FPR balance.)

---

# E) Model switching & adapter strategy (how swapping works)

1. **Model produces** `emotion_probs` OR `embedding` (standardize outputs).
2. **Adapter** is either:

   * Deterministic mapping (if only probs are available), or
   * Learned mapping (small classifier trained on embeddings + DV labels).
3. When you swap models:

   * If new model gives same outputs (probs/embeddings), **retrain/retune adapter** with small calibration set if possible.
   * If new model provides only embeddings, use learned adapter. If only probs, use deterministic mapping + calibrator.
4. Adapter acts as the compatibility shim; app logic (decision engine, UX) is unchanged.

---

# F) Metrics to track from day one

* **Model metrics:** recall/precision/F1 per DV class, ROC-AUC, PR-AUC.
* **Operational metrics:** False alerts per user per month, median inference latency, model size, energy per inference.
* **Fairness metrics:** per-demographic recall parity.
* **Safety metrics:** number of escalations, canceled alerts, user feedback on false alarms.

---

# G) Final recommendations / next actions

1. **MVP**: implement initial architecture using off-the-shelf wav2vec emotion model + deterministic adapter and decision logic. Validate on small in-domain pilot.
2. **Collect in-domain labeled data** (roleplay + consented calls) ASAP for adapter calibration and fine-tuning.
3. **Prototype mobile export** of baseline model (ONNX) and measure size/latency. If too big, create a distilled student and quantize.
4. **Implement the adapter as a separate pluggable module** with a well-documented interface — this makes model switching trivial and safe.

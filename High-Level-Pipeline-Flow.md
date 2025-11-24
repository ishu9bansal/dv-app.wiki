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


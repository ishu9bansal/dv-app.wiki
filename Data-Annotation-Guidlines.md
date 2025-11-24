# Annotation guideline — **Domestic-violence / Stress detection from conversation (audio / STT)**

## 1. Project overview (one-liner for annotators)

You will listen to short audio segments or read corresponding transcriptions and label the speaker’s **stress level** and any **domestic-violence–relevant indicators** (threats, verbal abuse, cries, etc.). This helps build a system that can detect emergency situations and trigger safety flows.

---

## 2. Ethical & operational rules (must-read)

1. **Consent & privacy:** Only annotate recordings where consent has been obtained according to our IRB/ethics protocol. Do not attempt to identify or deanonymize speakers.
2. **Safety:** If annotators encounter real emergency content (e.g., live call with immediate danger) follow the safety escalation protocol (contact project lead only). Do not try to intervene.
3. **Mental health support:** Annotators may be exposed to upsetting material. Provide access to support resources and allow opt-out/breaks.
4. **Data handling:** Never copy, share, or download raw audio outside the annotation tool. Use redaction tools if storing short clips for review (mask names and PII).

---

## 3. Labeling unit & granularity

* **Primary unit:** **Turn-level** (one continuous speaker turn) when conversation segmentation is available.
* **Fallback / alternative:** **Sliding window** of 3–5 seconds with 50% overlap for continuous monitoring scenarios.
* **Why:** Turn-level captures an entire spoken utterance and context; sliding windows useful for continuous streaming detection.

---

## 4. Core label schema (required fields)

1. **Stress_Level (primary label, REQUIRED)** — categorical:

   * `0` = **No stress / Calm**
   * `1` = **Mild stress / Agitation** (elevated tone, faster speech, tense but not panicked)
   * `2` = **High stress / Acute distress** (crying, pleading, screaming, panic, urgent tone)
2. **DV_Indicator (multi-select, OPTIONAL but strongly recommended):**

   * `verbal_abuse` (insults, demeaning language directed at someone)
   * `threats` (explicit threats of harm — "I'll hurt you", "I'll kill you")
   * `pleading` (requests for help, begging)
   * `physical_noise` (sounds of striking, objects breaking)
   * `crying` (audible sobbing)
   * `silence_after_shout` (a long sudden silence after a raised voice)
   * `background_aggression` (aggressor audible in background)
   * `none`
3. **Speaker_Role (optional):** `speaker_victim`, `speaker_other`, `unknown`
4. **Confidence (required):** `high`, `medium`, `low` — annotator’s subjective confidence
5. **Language / Accent / Notes (free text):** optional contextual notes (e.g., "heavy background TV", "phone line crackle").

---

## 5. Definitions & annotation rules (with decision trees)

### Stress_Level definitions

* **No stress / Calm (0):**

  * Tone steady, low to neutral pitch, normal speaking rate.
  * No signs of tension, pleading, or panic.
* **Mild stress / Agitation (1):**

  * Raised pitch or volume, slightly faster or clipped speech, short sharp breaths, irritation or frustration.
  * May include sarcasm, mild shouting, or anxious laughter.
* **High stress / Acute distress (2):**

  * Loud shouting, crying, pleading, panic, hyperventilation, clearly urgent or frightened tone.
  * Audible fear, repeated pleas for help, or speech that implies imminent danger.

**Decision rule:** If unsure between 1 and 2, prefer labeling **2 (High stress)** when the content contains pleading, crying, or explicit urgent phrases ("help", "stop", "please don't"). For borderline cases, use `confidence=low` and flag for adjudication.

### DV_Indicator usage

* Mark `threats` only for explicit threatening language or statements implying intended harm.
* Mark `verbal_abuse` for insults and demeaning language even if not physically threatening.
* Mark `physical_noise` when sounds plausibly indicate physical violence (blunt impact, breaking glass). If unsure, mark as `low` confidence and add a note.
* `crying` should be marked if audible sobbing or whimpering is present.

---

## 6. Handling ambiguous or edge cases

* **Multiple emotions in one turn:** Choose label based on predominant *stress intensity*. Use DV_Indicator to capture additional context (e.g., turn contains both anger and crying -> choose `High stress`, mark `crying`).
* **Overlap / multi-speaker:** If target speaker is not isolated and multiple voices overlap, annotate the turn as `unknown` speaker role, tag `background_aggression` if aggressor voice is audible, and mark `confidence=low`.
* **Silence / non-speech:** If segment is only silence, mark `Stress_Level=0` and `DV_Indicator=none`, but add note if preceded/followed by a shout or break.
* **ASR errors in transcript view:** If relying on STT text, use audio to confirm paralinguistic cues; if audio is unavailable, mark `confidence=low`.
* **Prosodic-only stress (no alarming words):** If only paralinguistic cues indicate stress (shaky voice, breathy, higher pitch), label accordingly; do not rely solely on presence of swear words.

---

## 7. Annotation flow & tool fields

Each annotation record should include:

* `clip_id` (unique)
* `start_time`, `end_time` (seconds from file start)
* `speaker_id` or `turn_id`
* `stress_level` (0/1/2)
* `dv_indicators` (list)
* `speaker_role`
* `confidence`
* `annotator_id`
* `notes` (free text)
* `language`
* `audio_quality` (`good`, `fair`, `poor`)

CSV header example:

```
clip_id,start_time,end_time,turn_id,stress_level,dv_indicators,speaker_role,confidence,annotator_id,notes,language,audio_quality
```

---

## 8. Annotator training & calibration

1. **Recruitment:** native or fluent speakers of the dataset languages; prior annotation experience preferred.
2. **Training session (2–3 hours):**

   * Walkthrough guideline document.
   * Annotate 20 calibration clips together with trainer, discuss disagreements.
   * Complete 50 calibration tasks individually; get feedback.
3. **Calibration pass threshold:** annotators must reach ≥0.65 Cohen’s kappa (see below) on calibration set before annotating production data.
4. **Refresher / re-calibration:** weekly review of randomly sampled disagreements and borderline cases.

---

## 9. Number of annotators, adjudication & agreement targets

* **Annotators per item:** **3** (recommended). This gives majority voting and an adjudicator for ties.
* **Adjudication:** If 3-way labels disagree (e.g., 0,1,2), send to senior annotator/adjudicator who reviews audio + notes and sets the final label. Adjudicator also resolves DV_Indicator conflicts.
* **Inter-annotator agreement targets (load-bearing):**

  * **Cohen’s kappa (pairwise)** or **Fleiss’ kappa (multi-annotator)**:

    * **Calibration target:** ≥ 0.65 (substantial)
    * **Production target:** ≥ 0.75 (substantial to excellent)
    * **Nice-to-have:** ≥ 0.80 (excellent)
* Report per-class F1 agreement as well — often high-stress has lower agreement; track classwise kappas.
* **Acceptable churn:** If after 1,000 annotated units kappa < 0.70, pause and re-train annotators and revise guidelines.

---

## 10. Quality control (ongoing)

* **Gold set:** maintain a set of 200 gold-standard clips labeled by experts. Insert ~5–10% gold clips into annotator batches to measure ongoing accuracy.
* **Spot checks:** Project lead reviews random 2% of annotations weekly.
* **Metrics to track:** annotator accuracy on gold set, inter-annotator agreement, average confidence, annotation speed (clips/hour), percentage of adjudicated items.
* **Feedback loop:** Monthly guideline updates incorporating hard cases and newly discovered phenomena.

---

## 11. Example annotated snippets (with rationale)

### Example A — Clear high stress + pleading

* Audio: "Please — please don't, stop! Somebody help me!"
* `stress_level=2` (High stress) — audible pleading and urgent language.
* `dv_indicators=[pleading]`, `speaker_role=speaker_victim`, `confidence=high`

**Rationale:** direct plea for help + urgent prosody → High stress.

### Example B — Angry, insults (mild stress)

* Audio: "You're such an idiot — can't you do anything right?"
* `stress_level=1` (Mild stress / Agitation)
* `dv_indicators=[verbal_abuse]`, `confidence=high`

**Rationale:** raised irritative tone and verbal abuse, but no pleading/crying.

### Example C — Background physical noise, ambiguous speech

* Audio: muffled shout, crash sound, then silence; the speaker says nothing coherent.
* `stress_level=2` (High stress), `dv_indicators=[physical_noise, background_aggression]`, `confidence=medium`, `notes="Crash sound at 0.8s; overlapping voices."`

**Rationale:** physical noise strongly suggests violent incident; mark high stress even if speech is unclear.

### Example D — Neutral conversation with profanity but no stress

* Audio: "Yeah, that guy was an idiot, whatever." (casual swear)
* `stress_level=0` (No stress), `dv_indicators=[verbal_abuse]`, `confidence=high`

**Rationale:** profanity alone is not stress; tone neutral.

---

## 12. Throughput & expected annotation time

* **Average time per 5–10s clip:** 20–45 seconds (listen + label + notes).
* **Throughput expectation:** 400–1,000 labeled clips per annotator per day (depends on clip length and complexity). Start with conservative target (300/day) during pilot.

---

## 13. Data storage & annotation exports

* Export format: CSV + link to encrypted audio clip ID, or TFRecord/Parquet for large datasets.
* Keep separate tables: `annotations.csv`, `annotators.csv`, `clips_metadata.csv`.
* Example `clips_metadata.csv` fields: `clip_id,source_file,start_time,end_time,language,original_consent_id,audio_quality`.

---

## 14. Adversarial / robustness labeling (optional)

Add tags for:

* `noisy_channel` (heavy line noise)
* `phone_call` vs `in_person`
* `masked_voice` (if voice changed intentionally)

These help later filter training or build robust models.

---

## 15. Practical rollout plan (pilot -> production)

1. **Pilot (2 weeks):** annotate 2,000 clips with 3 annotators + adjudication. Produce gold set of 200.
2. **Evaluate agreement:** compute Fleiss’ kappa and classwise agreement; iterate guideline if kappa < 0.70.
3. **Scale:** recruit more annotators, deploy QC automation (gold insertion), and start collecting in-domain data from NGOs/volunteers.
4. **Continuous improvement:** use adjudicated disagreements to refine training data and model error analysis.

---

## 16. Quick checklist (for project manager)

* [ ] Finalize consent and ethics paperwork.
* [ ] Build annotation UI with required fields and gold-clip insertion.
* [ ] Recruit & train annotators; run calibration.
* [ ] Create gold standard set (200 clips).
* [ ] Run pilot 2,000 clips; measure kappa and classwise metrics.
* [ ] Revise guidelines + retrain if needed.
* [ ] Begin larger scale annotation and anonymized data collection with partners.

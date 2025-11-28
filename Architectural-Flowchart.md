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
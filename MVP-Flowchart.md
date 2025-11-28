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
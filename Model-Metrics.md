# **Model Metrics for DV Detection System**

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


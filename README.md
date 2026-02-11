# Unlocking Societal and Operational Patterns in Aadhaar Enrolment and Update Systems

**UIDAI Data Hackathon 2026 – Final Project Submission**  
**Author:** Devansh Rungta  
**Team ID:** 1595  
**Submission Date:** January 20, 2026  
**Hackathon Link:** [Link](https://event.data.gov.in/challenge/uidai-data-hackathon-2026/)  
**Data Link:** [Link](https://www.data.gov.in/resource/aadhaar-monthly-enrolment-data)

---

## 📌 Overview

This project analyses Aadhaar enrolment, demographic updates, and biometric updates at district and pincode level to uncover:

- Temporal reporting patterns
- Operational regimes
- Spatial concentration
- System stability characteristics
- Lifecycle participation trends

Using harmonised district-level time series (March–December 2025), we construct multidimensional district operational fingerprints, perform unsupervised clustering, and derive system-level diagnostics.

The central insight: **Aadhaar enrolment, demographic updates, and biometric updates operate as three structurally distinct systems.**

---

## 🎯 Problem Statement

The objective is to unlock societal and operational trends in Aadhaar enrolment and update systems by identifying:

- Hidden temporal regimes
- Spatial inequality patterns
- Operational instability
- Structural differences between services
- Policy-relevant diagnostic signals

The ultimate goal is to support evidence-based decision-making and differentiated system monitoring.

---

## 📊 Datasets Used

Three UIDAI-provided datasets were analysed:

1. **Aadhaar Enrolment**
   - Daily enrolments by age group
   - State, district, pincode level

2. **Demographic Updates**
   - Daily updates (name, address, mobile, DOB, etc.)
   - State, district, pincode level
   - Age-group segmented

3. **Biometric Updates**
   - Fingerprint, iris, and face updates
   - State, district, pincode level
   - Age-group segmented

---

## 🧹 Data Cleaning & Harmonisation

### De-duplication
Duplicate rows were aggregated (not dropped) to preserve volume integrity.

| Dataset       | Rows Before | Rows After | % Retained |
|--------------|------------|-----------|------------|
| Enrolment    | 1,006,029  | 983,072   | 97.7%      |
| Demographic  | 2,071,700  | 1,598,099 | 77.1%      |
| Biometric    | 1,861,108  | 1,766,212 | 94.9%      |

### Geographic Harmonisation

Substantial manual cleaning was performed (OpenRefine-assisted):

- Standardised spelling inconsistencies
- Corrected district names in state fields
- Resolved "&" vs "and"
- Harmonised numeric district spellings
- Clustered homonymous districts

Final counts aligned closely with official Indian administrative records.

---

## 🕒 Temporal Diagnostics

### Key Findings

- Severe batch reporting before September 2025
- Non-zero data concentrated at month beginnings
- Large single-day spikes indicating backlogs
- Significant missing days even after September

Missing days (Sep–Dec 2025):

- Enrolment: 43
- Demographic: 32
- Biometric: 38

**Conclusion:**  
Temporal interpretation must treat the data as *intermittent-sampling systems*, not continuous daily processes.

---

## 📈 Service-Level Temporal Regimes

Each service exhibits fundamentally different dynamics:

### 1️⃣ Enrolment
- Campaign-driven
- Highly intermittent
- Extreme batch spikes
- Weak seasonality
- No sustained growth regime

### 2️⃣ Demographic Updates
- High-throughput maintenance system
- Strong seasonality
- Continuous processing
- Near-zero long-term net growth
- Urban-driven

### 3️⃣ Biometric Updates
- Shock-driven episodic compliance
- Heavy-tailed growth distribution
- No meaningful seasonality
- High volatility with smooth cumulative growth

---

## 🔬 Seasonal Decomposition (STL)

We decomposed daily time series using:

\[
X_t = T_t + S_t + R_t
\]

Where:
- \(T_t\): Trend
- \(S_t\): Seasonal
- \(R_t\): Residual

### Seasonal Strength Results

| Dataset      | Seasonal Strength | Interpretation |
|-------------|------------------|---------------|
| Enrolment   | 0.246            | Weak seasonality |
| Demographic | 0.567            | Strong seasonality |
| Biometric   | -0.063           | No seasonality |

This confirms three distinct data-generating processes.

---

## 🗺️ Spatial Concentration Analysis

### Enrolment
- Dominated by Bihar, UP, Maharashtra, West Bengal
- Strong intra-state district concentration
- Rural and campaign-driven

### Demographic Updates
- Urban-driven
- Maharashtra, Gujarat, Delhi, West Bengal dominate
- Distributed across metro districts

### Biometric Updates
- More evenly distributed
- Compliance-oriented
- Urban-industrial corridor concentration

---

## 🧠 District Operational Fingerprints

Rather than clustering by raw volume, districts were represented using behavioural features:

### Feature Dimensions

**Scale**
- Mean daily activity
- Range

**Stability**
- Persistence ratio
- Zero-activity ratio

**Volatility**
- Burstiness  
  \[
  B = \frac{\sigma}{\mu}
  \]
- Peak ratio  
  \[
  R = \frac{\max(x)}{\mu}
  \]

**Shape**
- Skewness
- Kurtosis

**Demographic Structure**
- Age entropy  
  \[
  H = -\sum p_i \log p_i
  \]
- Age dominance

**Activity Stability Index**
\[
1 - B
\]

All features were standardised before clustering.

---

## 🤖 Clustering Methodology

- Algorithm: **K-Means**
- k = 5
- Applied independently to:
  - Enrolment
  - Demographic updates
  - Biometric updates

Clustering was designed to detect **operational regimes**, not scale differences.

---

## 🧩 Operational Archetypes Identified

Across services, five recurring regime types emerge:

1. Urban continuous-service regimes
2. Stable maintenance backbones
3. Campaign-driven intermittent regimes
4. Shock-driven compliance regimes
5. Transitional mixed regimes

---

## 🌍 Key Insights

### 1️⃣ Stability is governed by persistence, not scale

Large volume ≠ stable system  
Persistence is the defining feature of operational backbone districts.

### 2️⃣ Lifecycle inclusion is independent of enrolment volume

Age dominance patterns vary geographically.

### 3️⃣ Demographic updates are structurally the most complex layer

High throughput + strong seasonality + continuous corrections.

### 4️⃣ Biometric updates are shock-driven

Dominated by rare but massive compliance surges.

### 5️⃣ Urbanisation strongly predicts stability

Urban corridors form stable operational backbones.

---

## 🏛️ Policy Implications

- Differentiated monitoring across services
- Urban vs rural operational strategy separation
- Burst-detection early warning systems
- Compliance surge anticipation
- Capacity planning based on regime type

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- STL Decomposition (statsmodels)
- OpenRefine (manual harmonisation)
- Matplotlib / Seaborn
- Geospatial plotting libraries

---

## 📌 Final Conclusion

Aadhaar enrolment, demographic updates, and biometric updates are not variations of a single process.

They are **three structurally distinct operational systems** with:

- Different temporal dynamics  
- Different spatial concentration patterns  
- Different stability regimes  
- Different policy requirements  

Understanding these structural differences is essential for robust system governance and long-term operational resilience.

---

**Author:** Devansh Rungta  
**UIDAI Data Hackathon 2026**

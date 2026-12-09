<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,60:4F46E5,100:F43F5E&height=230&section=header&text=CIMT%20Inflammation%20Prediction&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Can%20routine%20bloodwork%20and%20joint%20counts%20replace%20an%20ultrasound%3F&descAlignY=58&descSize=16&animation=fadeIn" width="100%" alt="CIMT Inflammation Prediction" />

<img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Domain-Rheumatology%20%2F%20Cardiology-4F46E5?style=flat-square" alt="Domain" />
<img src="https://img.shields.io/badge/Status-Research%20prototype-F43F5E?style=flat-square" alt="Status" />

<br/><br/>

**A binary classifier that decides whether a rheumatoid arthritis patient should be sent for a ₹4,500 carotid ultrasound — using markers from a ₹10 workup.**

</div>

> **⚠️ Research only.** This is an academic study on 140 patients. It is **not** a medical device and must not be used for clinical decisions.

---

## 📖 Introduction

**Rheumatoid arthritis (RA)** is an autoimmune disorder that primarily affects the joints, causing inflammation, pain, stiffness, and eventually joint damage and deformity. Chronic inflammation in RA can lead to the thickening of the synovial lining of the joints, resulting in cartilage and bone destruction.

**Carotid intima-media thickness (CIMT)** is a measure used to assess the health of the carotid arteries — the major blood vessels in the neck that supply blood to the brain. CIMT is a marker of atherosclerosis, the build-up of plaque within arterial walls, which can lead to narrowing and hardening of the arteries and increase the risk of stroke and heart disease.

The link between the two is the point of this project: chronic systemic inflammation in RA accelerates that plaque build-up, so RA patients carry a markedly higher cardiovascular risk than the general population.

## 🎯 Objective

**Why a CIMT inflammation predictive model?**

The model suggests whether rheumatoid arthritis patients should undergo a **CIMT test**, based on their **TJC, SJC, ESR and CRP** results — offering a cost-effective alternative for test-necessity assessment. Backed by data, it enhances accuracy over doctors' instincts, addressing cardiovascular risk efficiently.

**Two problems in society, one model:**

<table>
<tr>
<td width="50%" valign="top">

**💸 The financial problem.** CIMT is the single most expensive test in the entire workup — **₹4,500**, which is roughly **90–95% of the total cost** of every test a patient needs. Every scan that was never necessary is money a family did not have to spend. A model that says *"this patient does not need it"* is worth more than the scan it skips.

</td>
<td width="50%" valign="top">

**🩺 The expertise problem.** An experienced rheumatologist can weigh TJC, SJC, ESR and CRP almost instinctively. An intern, an MD in training, or a doctor in a small clinic without a rheumatology department cannot. The model puts that same judgement in their hands, so the quality of the assessment stops depending on who happens to be on duty.

</td>
</tr>
</table>

In short, it inverts the usual workflow: instead of *"the scan says the patient is at risk"*, it becomes *"the file says this patient needs the scan."*

<table>
<tr>
<td align="center" width="25%"><h3>140</h3>patients<br/><sub>single-centre cohort</sub></td>
<td align="center" width="25%"><h3>450×</h3>cost gap<br/><sub>₹4,500 scan vs ₹10 workup</sub></td>
<td align="center" width="25%"><h3>8</h3>models<br/><sub>compared on test accuracy</sub></td>
<td align="center" width="25%"><h3>92.86%</h3>test accuracy<br/><sub>best model (Bagging + AdaBoost)</sub></td>
</tr>
</table>

## 💰 The Cost Case

This is the problem statement the project exists to answer. In the full workup, **the CIMT scan alone accounts for almost the entire bill.**

| Comparison scope | Sum of other tests | CIMT price | Total workup | Difference (CIMT − other) | Multiplier (CIMT ÷ other) | CIMT share of total |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Active inputs only** — TJC + SJC + ESR + CRP (₹10 OPD card) | ₹10 <sub>(₹0 if OPD waived)</sub> | **₹4,500** | ₹4,510 | ₹4,490 | **450×** | **99.78%** <sub>(100% at ₹0)</sub> |
| **All 6 other tests** — inputs + RF + Anti-CCP (AIIMS waived) | ₹460 <sub>(₹450 if OPD waived)</sub> | **₹4,500** | ₹4,960 | ₹4,040 | 9.78× <sub>(10× at ₹450)</sub> | 90.73% <sub>(90.91% at ₹450)</sub> |
| **All 6 other tests** — unwaived govt base tariff (OPD ₹10 + CRP ₹25 + RF ₹100–150 + Anti-CCP ₹450) | ₹585 – ₹635 | **₹4,500** | ₹5,085 – ₹5,135 | ₹3,865 – ₹3,915 | 7.09× – 7.69× | 87.63% – 88.50% |

**Read the first row.** The entire input set for the model — the OPD card, the joint counts, ESR and CRP — costs **₹10**, against **₹4,500** for the ultrasound. That is a **450×** gap, and it is the reason this project is worth building: the model runs on the cheapest tier of the workup to make a decision about the most expensive tier.

Even in the most generous reading (all six tests included), CIMT still consumes **~88–91%** of the total bill.

### The decision rule

```
predicted CIMT ≥ 1.0 mm  →  recommend the CIMT ultrasound
predicted CIMT < 1.0 mm  →  skip the ₹4,500 scan
```

For a patient paying out of pocket, that single flag is the difference between ₹10 and ₹4,510.

> **The trade-off is asymmetric.** A missed high-risk patient is far more costly — clinically and financially — than one unnecessary scan. Accuracy is therefore the wrong target to optimise; the operating threshold must be tuned for **high sensitivity**, accepting extra false positives because a false positive costs ₹4,500 while a false negative can cost a stroke. That is the first item on the roadmap.

## 📊 Data Overview

- **Patient selection:** data collected from **140 rheumatoid arthritis patients** at **ESI-PGIMSR and Hospital Basaidarapur, New Delhi**, fulfilling the **modified ACR criteria**.
- **Metrics recorded:** demographics (age, sex), disease duration, clinical indicators (ESR, TJC, SJC), and biomarkers (CRP, Anti-CCP, RF) for disease severity and immune response.
- **Key variable — `CIMT IN (MM)`:** evaluates carotid intima-media thickness, crucial for assessing cardiovascular risk in rheumatoid arthritis. Patients were selected from the hospital's rheumatology clinic.

### The cohort at a glance

| | |
| :--- | :--- |
| **Cohort size** | 140 patients |
| **Composition** | 101 female (72.1%) · 39 male (27.9%) · ratio 2.5 : 1 |
| **Age** | mean 41.7 years, SD 10.4, range 20 – 61 |
| **Missing values** | none |
| **Outcome** | `CIMT IN (MM)` — carotid intima-media thickness |

## 🧪 Clinical Tests Used in This Study

Seven clinical tests plus three recorded demographics make up the dataset. They sit in a clear cost hierarchy, and that hierarchy is the whole argument for the project: predict the expensive one from the cheap ones.

| Test | Full name | What it measures | Observed range | Tier | Role here |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TJC** | Tender Joint Count | Number of joints painful on palpation, from the 28-joint DAS28 assessment | 2 – 26 | Bedside exam · no cost | Model input |
| **SJC** | Swollen Joint Count | Number of joints with visible swelling | 0 – 20 | Bedside exam · no cost | Model input |
| **ESR** | Erythrocyte Sedimentation Rate | How quickly red blood cells settle — a non-specific marker of inflammation | 20 – 70 mm/hr | Routine blood test · low cost | Model input |
| **CRP** | C-Reactive Protein | Acute-phase protein produced by the liver; more sensitive than ESR for acute inflammation | 0.3 – 4.0 | Routine blood test · low cost | Model input |
| **Anti-CCP** | Anti-Cyclic Citrullinated Peptide antibodies | Autoantibodies highly specific to rheumatoid arthritis | all 140 positive | Specialised serology · high cost | Dropped — zero variance |
| **RF** | Rheumatoid Factor | Autoantibody (IgM) directed against IgG, used in RA diagnosis and prognosis | all 140 positive | Specialised serology · moderate cost | Dropped — zero variance |
| **CIMT** | Carotid Intima-Media Thickness | Ultrasound measurement of the carotid artery wall — marker of subclinical atherosclerosis | 0.45 – 1.31 mm | Imaging · needs a sonographer · high cost | 🎯 **Target** |

**Also recorded, free from the patient file:** age, sex, and duration of disease in years — three demographics that cost nothing and, as the EDA shows, carry most of the signal.

### Diagnostic hierarchy

- **TJC and SJC** are traditionally ordered first, as the primary clinical metrics for rheumatoid arthritis.
- **ESR and CRP** follow, providing additional insight into disease severity and inflammation levels.
- **CIMT, Anti-CCP and RF** are the expensive, specialised tests — often reserved for confirming diagnosis or monitoring progression.

That ordering is exactly why the model matters: the inputs are the cheap tier, the output is the expensive tier.

## 🔎 Features in the Data

`Age` · `Sex` · `Duration of Disease (years)` · `ESR` · `TJC` · `SJC` · `CRP` · `Anti-CCP` · `RF` · `CIMT IN (MM)`

### Importance of each feature

| # | Feature | Role | Why it matters for CIMT | Used? |
| :-: | :--- | :--- | :--- | :---: |
| 1 | **Age** | Indicates the patient's overall health status and potential risk factors associated with age-related diseases. | Older age is often associated with increased risk of inflammation and cardiovascular disease, which can affect CIMT. | ✅ |
| 2 | **Sex** | Influences disease prevalence and presentation — certain conditions are more common or severe in one gender. | Differences in CIMT between sexes may highlight gender-specific risk factors or biological differences contributing to the disease. | ✅ |
| 3 | **Duration of disease (years)** | Provides insight into the chronicity and progression of the underlying condition. | Longer duration may suggest more advanced disease states, potentially correlating with increased CIMT inflammation and severity. | ✅ |
| 4 | **ESR** | A non-specific marker of inflammation, commonly elevated in various inflammatory conditions. | Elevated ESR levels may reflect systemic inflammation, which can contribute to vascular inflammation and CIMT thickening. | ✅ |
| 5 | **TJC** | Measures joint tenderness, used in disease assessment for rheumatic diseases like RA. | Higher TJC scores may indicate more active disease and systemic inflammation, which could contribute to CIMT inflammation (28-joint Disease Activity Score, DAS28). | ✅ |
| 6 | **SJC** | Measures joint swelling and is another important parameter in rheumatic disease evaluation. | Elevated SJC scores suggest ongoing inflammation and disease activity, potentially influencing CIMT inflammation. | ✅ |
| 7 | **CRP** | A marker of inflammation, more sensitive than ESR in detecting acute inflammation. | Elevated CRP levels are associated with increased cardiovascular risk and may indicate vascular inflammation contributing to CIMT. | ✅ |
| 8 | **Anti-CCP** | Antibodies specific to rheumatoid arthritis, used for diagnosis and disease monitoring. | Presence indicates autoimmune inflammation, which can contribute to CIMT thickening and cardiovascular risk in RA patients. | ❌ |
| 9 | **RF** | Another antibody marker used in RA diagnosis and prognosis. | Positive RF status is associated with more severe rheumatoid arthritis and increased cardiovascular risk, potentially influencing CIMT inflammation. | ❌ |
| 10 | **CIMT IN (MM)** | A marker of subclinical atherosclerosis and vascular health, assessed through ultrasound imaging. | Serves as the **primary outcome variable**, reflecting vascular inflammation and atherosclerotic burden. | 🎯 |

## 📈 Descriptive Statistics

| | Mean | SD | Min | Median | Max |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Age (years) | 41.67 | 10.38 | 20 | 40 | 61 |
| Disease duration (years) | 5.14 | 2.15 | 0 | 5 | 10 |
| TJC | 10.70 | 5.86 | 2 | 8 | 26 |
| SJC | 6.81 | 4.50 | 0 | 6 | 20 |
| ESR (mm/hr) | 40.91 | 12.21 | 20 | 40 | 70 |
| CRP | 1.18 | 0.63 | 0.3 | 1.0 | 4.0 |
| **CIMT (mm)** | **0.77** | 0.24 | 0.45 | 0.72 | 1.31 |

## 🎯 The Target Variable

`CIMT IN (MM)` was converted from a continuous measurement into a binary label:

```
CIMT < 1.0 mm   →  0  (no action)
CIMT ≥ 1.0 mm   →  1  (flag for ultrasound)
```

- **Clinical significance:** CIMT is a critical marker for cardiovascular risk assessment. Elevated CIMT — particularly above a threshold such as **1 mm** — identifies individuals with increased cardiovascular risk, enabling targeted intervention.
- **Decision support:** categorising CIMT into binary categories (above or below the critical threshold) facilitates informed decision-making in patient management. Patients exceeding the threshold may need closer monitoring, lifestyle adjustment or additional medical intervention.
- **Model enhancement:** a binary classification approach simplifies model interpretation and focuses the model on the decision doctors actually make — scan or don't scan.

<img src="assets/class_distribution.png" width="700" alt="Class distribution" />

The target is **imbalanced**: 110 patients (78.6%) fall below the threshold and only 30 (21.4%) at or above it. That imbalance matters later — a model that always predicts "safe" already scores **78.57%**, which is the real baseline every model must beat.

## 🔍 Exploratory Data Analysis

### Age

The age composition of the cohort ranged from a minimum of **20** to a maximum of **61** years, mirroring a diverse demographic.

<img src="assets/age_vs_cimt.png" width="820" alt="Age vs CIMT" />

Age is the dominant signal: **no patient under 40 crosses the threshold**, and the ≥ 1 mm group has a mean age of 53.2 ± 5.3 versus 38.5 ± 9.1 for the rest. In practice the classifier is largely learning an age boundary, sharpened by disease activity.

### Gender

<img src="assets/gender_table.png" width="760" alt="Gender distribution by CIMT class" />

This study included **140 subjects, of which 101 were female and 39 male** — a female-to-male ratio of **2.5 : 1**. The mean age of the study group was **41.67 years** with a standard deviation of **10.378**. This study concluded that **rheumatoid arthritis is more common among females than males**.

<table>
<tr><th align="left">Gender</th><th>Patients</th><th>Mean age (years)</th><th>SD</th></tr>
<tr><td align="left">Female</td><td align="center">101</td><td align="center">42.23</td><td align="center">10.79</td></tr>
<tr><td align="left">Male</td><td align="center">39</td><td align="center">40.23</td><td align="center">9.20</td></tr>
<tr><td align="left"><b>Grand total</b></td><td align="center"><b>140</b></td><td align="center"><b>41.67</b></td><td align="center"><b>10.38</b></td></tr>
</table>

**Gender by CIMT class:**

| Gender | CIMT &lt; 1 mm | CIMT ≥ 1 mm | Overall |
| :--- | ---: | ---: | ---: |
| Female | 70.00% | 80.00% | 72.14% |
| Male | 30.00% | 20.00% | 27.86% |

Among patients with CIMT &lt; 1 mm, 70% were male and 70% female-dominated; among patients with CIMT ≥ 1 mm the female share rises to **80%** — women make up a larger portion of the high-risk group.

### Anti-CCP and RF

Among the recorded clinical indicators, **TJC and SJC** are traditionally ordered as the primary diagnostic metrics for rheumatoid arthritis. **ESR and CRP** follow in the diagnostic hierarchy, providing additional insight into disease severity and inflammation levels.

**CIMT, Anti-CCP and RF** are considered more expensive and specialised tests, often reserved for confirming diagnosis or monitoring progression.

Since **all 140 patients** in the dataset tested **positive** for Anti-CCP and RF — they were recruited *because* they have RA — these features were dropped to simplify the analysis and reduce computational overhead. A column with a single value carries no information.

### SJC and TJC

<img src="assets/markers_by_class.png" width="860" alt="Markers by class" />

Joint counts tell a clear story:

- Mean **SJC** in the CIMT &lt; 1 mm group is **6.22**, versus **9.00** in the CIMT ≥ 1 mm group.
- Mean **TJC** in the CIMT &lt; 1 mm group is **9.53**, versus **15.00** in the CIMT ≥ 1 mm group.

Patients above the threshold carry visibly more active disease — not just a different age profile.

### Feature correlation with CIMT

<img src="assets/feature_correlation.png" width="820" alt="Feature correlation" />

| Rank | Feature | Pearson r |
| :--- | :--- | ---: |
| 1 | Age | **+0.56** |
| 2 | Tender joint count | +0.40 |
| 3 | Disease duration | +0.34 |
| 4 | CRP | +0.30 |
| 5 | Swollen joint count | +0.25 |
| 6 | ESR | **−0.09** |

**ESR is the surprise.** Despite being the marker clinicians reach for first, it barely separates the two groups — mean 41.05 below the threshold versus 40.43 above it. It tracks *general* inflammation, not vascular damage. That is exactly the kind of finding a model surfaces and a hunch does not.

## ⚙️ Modelling Approach

```mermaid
flowchart LR
    A["Raw clinical records<br/>140 patients · 10 features"] --> B["Cleaning &<br/>type correction"]
    B --> C["EDA<br/>distributions · correlation"]
    C --> D["Drop zero-variance<br/>Anti-CCP · RF"]
    D --> E["Encode sex<br/>70 / 30 train–test split"]
    E --> F["Train 8 models"]
    F --> G{"Compare test<br/>accuracy"}
    G --> H["Bagging + AdaBoost<br/>92.86%"]
    H --> I["Flag patients<br/>for ultrasound"]
```

Models compared: Logistic Regression · K-Nearest Neighbours · Decision Tree · Random Forest · Gradient Boosting · AdaBoost · Bagging · **Bagging with an AdaBoost estimator**.

### Comparing models

<img src="assets/model_comparison.png" width="900" alt="Model comparison" />

| Classifier | Training accuracy | Testing accuracy | Gap |
| :--- | ---: | ---: | ---: |
| Decision Tree | 100.00% | 78.57% | −21.43 ⚠️ |
| K-Nearest Neighbours | 91.07% | 67.86% | −23.21 ⚠️ |
| Logistic Regression | 89.29% | 82.14% | −7.15 |
| Random Forest | 100.00% | 89.29% | −10.71 |
| Gradient Boosting | 100.00% | 89.29% | −10.71 |
| AdaBoost | 100.00% | 92.86% | −7.14 |
| Bagging | 100.00% | 92.86% | −7.14 |
| **Bagging + AdaBoost** | **95.54%** | **92.86%** | **−2.68** ✅ |

**Bagging and AdaBoost outperform the other classifiers.** Three things stand out:

1. **The single Decision Tree is a textbook overfitter** — perfect on training data, 78.57% on test, which is *exactly* the majority-class baseline. It memorised the training set and learned nothing useful.
2. **KNN performs worse than doing nothing** (67.86% vs 78.57%). Six features in an unscaled space, 140 samples and an imbalanced target is close to the worst case for distance-based models.
3. **Bagging + AdaBoost wins on the metric that matters** — not the highest training score, but the smallest train–test gap (2.68 points) at 92.86% test accuracy.

## 🧠 Why Bagging with AdaBoost

**Bagging Classifier with AdaBoost** achieved high accuracy on both the training and testing sets (**95.54%** and **92.86%** respectively). This indicates that the model performs well and generalises effectively to unseen data.

**The intuition, in plain language:** imagine you are trying to make a decision — like choosing a movie to watch. You ask your friends for recommendations, but instead of asking them once, you ask them multiple times. Each time, you give more weight to the opinions of friends who gave better recommendations in the past.

- Your friends represent **individual models** (like decision trees) inside the Bagging Classifier.
- Each recommendation is a **prediction** made by a model.
- Giving more weight to friends who were right before is how **AdaBoost** works — it focuses on the models that performed well previously.

So Bagging with AdaBoost combines the idea of asking many friends (bagging) with the strategy of weighting the opinions of those who have been more accurate (boosting). It leverages the strengths of multiple models while focusing on the ones that performed well.

### Why this combination works

- **Handling imbalanced data:** AdaBoost is effective with imbalanced classes because it adjusts the weights of misclassified instances during training, helping achieve high accuracy on both classes — crucial here, where the split is 110 : 30.
- **Robustness to overfitting:** performance stayed consistent across training and testing, unlike the Decision Tree, which scored 100% on training but far lower on test — a clear sign of overfitting.
- **Versatility and stability:** it combines the stability of Bagging with the adaptability of AdaBoost, outperforming individual models such as a lone Decision Tree or Random Forest.

## ✅ Conclusion

This study emphasises the importance of **integrating rheumatologic symptoms with traditional risk factors** when assessing cardiovascular risk in rheumatoid arthritis patients.

By predicting CIMT inflammation from **TJC, SJC, ESR and CRP**, the model offers a **cost-effective alternative for test-necessity assessment** — enhancing accuracy and addressing cardiovascular risk more efficiently than relying solely on doctors' instincts.

This approach aids the **early detection of subclinical atherosclerosis**, aiming to improve outcomes and reduce morbidity and mortality in RA patients.

**And it addresses two practical problems at once:**

- **Affordability.** The CIMT scan is ~88–99% of a patient's total test bill — ₹4,500 against an input cost of ₹10. When the model says *"not needed"*, the patient keeps that money. In a country where cost is the main reason people delay diagnostic tests, that is not a convenience — it is the difference between being screened and not being screened at all.
- **Access to expertise.** The same prediction lets an intern, an MD in training, or a doctor without a rheumatology department reach an assessment that would otherwise require an experienced specialist, so care quality stops depending on which doctor the patient happened to meet.

## ⚠️ Honest Limitations

A 92.86% headline deserves context:

- **Tiny test set.** 140 patients × 30% = **42 test rows**. 92.86% is 39 correct; one patient is worth 2.4 percentage points, and the 95% confidence interval is roughly ±8 points.
- **Single centre, single snapshot.** All patients come from one Delhi hospital. No external validation, so generalisation elsewhere is unproven.
- **Accuracy only.** No ROC-AUC, PR-AUC or calibration reported — with a 21% positive class, accuracy alone is a weak summary.
- **No cross-validation.** A single train–test split; stratified 5-fold or repeated splits would give a far more trustworthy estimate.
- **Age may be doing most of the work.** With r = 0.56 and nobody under 40 above the threshold, a simple age rule might approach this performance, and that baseline has not been run.
- **Small cohort, wide inclusion.** 140 patients is enough to demonstrate a pipeline, not to train a deployable clinical model.
- **The 92.86% is accuracy, not sensitivity.** With a cost-driven rule, the number that matters is *"of the patients who truly need the scan, how many did we catch?"* — and that has not been measured yet. A high-accuracy model can still be the wrong model for this decision.
- **No probability calibration.** The deployable version needs a calibrated risk score to set a sensitivity-first threshold, not a hard 0/1 label.

## 🚀 Roadmap

- [ ] **Choose an operating threshold for high sensitivity** — a false negative costs a stroke, a false positive costs ₹4,500
- [ ] Report sensitivity, specificity, PPV and NPV, not accuracy alone
- [ ] Stratified k-fold cross-validation with confidence intervals
- [ ] ROC-AUC / PR-AUC, calibration curves, per-fold confusion matrix
- [ ] Age-only baseline, to prove the extra features earn their place
- [ ] Handle the 110 : 30 imbalance properly (class weights, SMOTE, threshold tuning)
- [ ] Feature scaling inside a `Pipeline` so KNN and SVC are fairly evaluated
- [ ] SHAP values, to explain individual predictions to a clinician
- [ ] Hyperparameter search for the Bagging + AdaBoost ensemble
- [ ] External validation on a second cohort
- [ ] Cost-benefit simulation: total money saved per 1,000 patients

## 📁 Repository layout

```
CIMT_Inflammation_Predictive_Model/
├── CIMT Inflammation Prediction Model.ipynb   # full analysis, EDA → modelling
├── CIMT Inflammation Predictive Model.pptx    # presentation deck
├── Final Master Chart (Cleaned Data)1.xlsx    # cleaned dataset (140 × 12)
├── assets/                                    # figures used in this README
└── README.md
```

## ▶️ Run it

```bash
git clone https://github.com/ShivamBamania/CIMT_Inflammation_Predictive_Model.git
cd CIMT_Inflammation_Predictive_Model
pip install pandas numpy scikit-learn matplotlib seaborn openpyxl jupyter
jupyter notebook "CIMT Inflammation Prediction Model.ipynb"
```

## 👤 Author

**Shivam Bamania** — Data Scientist, Craw Security
[GitHub](https://github.com/ShivamBamania) · [Profile](https://github.com/ShivamBamania/ShivamBamania) · [iamshivambamania@gmail.com](mailto:iamshivambamania@gmail.com)

<div align="center"><sub>Built on data from 140 patients at ESI-PGIMSR & Hospital Basaidarapur, New Delhi.</sub></div>

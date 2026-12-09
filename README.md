<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,60:4F46E5,100:F43F5E&height=230&section=header&text=CIMT%20Inflammation%20Prediction&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Can%20routine%20bloodwork%20and%20joint%20counts%20replace%20an%20ultrasound%3F&descAlignY=58&descSize=16&animation=fadeIn" width="100%" alt="CIMT Inflammation Prediction" />

<img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/Domain-Rheumatology%20%2F%20Cardiology-4F46E5?style=flat-square" alt="Domain" />
<img src="https://img.shields.io/badge/Status-Research%20prototype-F43F5E?style=flat-square" alt="Status" />

<br/><br/>

**A binary classifier that decides whether a rheumatoid arthritis patient should be sent for a carotid ultrasound — using only markers already sitting in their file.**

</div>

> **⚠️ Research only.** This is an academic study on 140 patients. It is **not** a medical device and must not be used for clinical decisions.

---

## 📌 The problem

**Rheumatoid arthritis (RA)** is an autoimmune disease that attacks the joints, but the inflammation does not stay there. Chronic systemic inflammation accelerates **atherosclerosis** — plaque building up inside artery walls — which is why RA patients carry a markedly higher risk of stroke and heart disease.

The standard early-warning test for that risk is **CIMT**: an ultrasound measurement of the thickness of the carotid artery wall. Above roughly **1 mm**, the patient is considered at elevated cardiovascular risk.

The catch is that CIMT requires specialised equipment and a trained sonographer. In a busy rheumatology clinic, most patients get routine bloodwork and a joint examination — and never get scanned until symptoms are obvious.

**The question this project asks:** if a patient's routine markers already tell us their CIMT is likely ≥ 1 mm, can we flag them for an ultrasound instead of scanning everyone?

## 🎯 The idea

Take the cheap, routine measurements that every RA patient already has —

`TJC` `SJC` `ESR` `CRP` `age` `sex` `disease duration`

— and predict the expensive one: `CIMT ≥ 1.0 mm`.

That inverts the usual workflow. Instead of *"the scan says the patient is at risk"*, it becomes *"the file says this patient needs the scan."*

<table>
<tr>
<td align="center" width="25%"><h3>140</h3>patients<br/><sub>single-centre cohort</sub></td>
<td align="center" width="25%"><h3>10 → 7</h3>features<br/><sub>3 dropped after EDA</sub></td>
<td align="center" width="25%"><h3>8</h3>models<br/><sub>compared on test accuracy</sub></td>
<td align="center" width="25%"><h3>92.86%</h3>test accuracy<br/><sub>best model (Bagging + AdaBoost)</sub></td>
</tr>
</table>

## 📊 The data

| | |
| :--- | :--- |
| **Source** | ESI-PGIMSR & Hospital Basaidarapur, New Delhi — rheumatology clinic |
| **Cohort** | 140 patients meeting the modified ACR criteria for rheumatoid arthritis |
| **Composition** | 101 female (72.1%) · 39 male (27.9%) · ratio 2.5 : 1 |
| **Age** | mean 41.7 years, SD 10.4, range 20 – 61 |
| **Outcome** | `CIMT IN (MM)` — carotid intima-media thickness |
| **Missing values** | none |

### Data dictionary

| Feature | Type | Clinical role | Kept? |
| :--- | :--- | :--- | :--- |
| `age` | numeric | Baseline cardiovascular risk | ✅ |
| `sex` | categorical | Disease prevalence and presentation | ✅ |
| `duration of disease in year` | numeric | Chronicity of inflammation | ✅ |
| `TJC` | numeric | Tender joint count — active disease | ✅ |
| `SJC` | numeric | Swollen joint count — active disease | ✅ |
| `ESR` | numeric | Non-specific inflammation marker | ✅ |
| `CRP` | numeric | Acute-phase inflammation marker | ✅ |
| `Anti CCP` | categorical | RA-specific autoantibody | ❌ constant |
| `RF` | categorical | RA autoantibody | ❌ constant |
| `CIMT IN (MM)` | numeric | **Target** — subclinical atherosclerosis | 🎯 |

**Why Anti-CCP and RF were dropped:** all 140 patients tested **positive** — they were recruited *because* they have RA. A column with a single value carries zero information and only adds noise, so both were removed before modelling.

### Descriptive statistics

| | Mean | SD | Min | Median | Max |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Age (years) | 41.67 | 10.38 | 20 | 40 | 61 |
| Disease duration (years) | 5.14 | 2.15 | 0 | 5 | 10 |
| TJC | 10.70 | 5.86 | 2 | 8 | 26 |
| SJC | 6.81 | 4.50 | 0 | 6 | 20 |
| ESR (mm/hr) | 40.91 | 12.21 | 20 | 40 | 70 |
| CRP (mg/L) | 1.18 | 0.63 | 0.3 | 1.0 | 4.0 |
| **CIMT (mm)** | **0.77** | 0.24 | 0.45 | 0.72 | 1.31 |

## 🔍 What the EDA revealed

<img src="assets/class_distribution.png" width="720" alt="Class distribution" />

The target is **imbalanced**: 110 patients (78.6%) are below the threshold, only 30 (21.4%) are at or above it. That imbalance matters later — a model that always predicts "safe" already scores **78.57%**, which sets the real baseline every model must beat.

<img src="assets/age_vs_cimt.png" width="820" alt="Age vs CIMT" />

Age is the dominant signal. **No patient under 40 crosses the threshold**, and the ≥ 1 mm group has a mean age of 53.2 ± 5.3 versus 38.5 ± 9.1 for the rest. In practice the classifier is largely learning an age boundary, sharpened by disease activity.

<img src="assets/feature_correlation.png" width="820" alt="Feature correlation with CIMT" />

Correlation with CIMT ranks the predictors clearly:

| Rank | Feature | r |
| :--- | :--- | ---: |
| 1 | Age | **+0.56** |
| 2 | Tender joint count | +0.40 |
| 3 | Disease duration | +0.34 |
| 4 | CRP | +0.30 |
| 5 | Swollen joint count | +0.25 |
| 6 | ESR | **−0.09** |

**ESR is the surprise.** Despite being the marker clinicians reach for first, it barely separates the two groups — mean 41.05 in the < 1 mm group versus 40.43 in the ≥ 1 mm group. It tracks *general* inflammation, not vascular damage. That is exactly the kind of finding a model surfaces and a hunch does not.

<img src="assets/markers_by_class.png" width="860" alt="Markers by class" />

Joint counts tell the clearer story: patients above the threshold average **15.0 tender** and **9.0 swollen** joints against **9.5** and **6.2** below it — a real gap in disease activity, not just age.

## 🧪 Target engineering

`CIMT IN (MM)` was converted from a continuous measurement into a binary label:

```
CIMT < 1.0 mm   →  0  (no action)
CIMT ≥ 1.0 mm   →  1  (flag for ultrasound)
```

The **1 mm cut-off** is the clinically conventional marker of elevated cardiovascular risk. Binarising the target also keeps the model aligned with the actual decision a doctor has to make — *scan or don't scan* — rather than predicting a thickness value nobody acts on.

## ⚙️ Pipeline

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

Models compared: Logistic Regression · K-Nearest Neighbours · Decision Tree · Random Forest · Gradient Boosting · AdaBoost · Bagging · **Bagging (AdaBoost estimator)**.

## 📈 Results

<img src="assets/model_comparison.png" width="900" alt="Model comparison" />

| Model | Train acc. | Test acc. | Generalisation gap |
| :--- | ---: | ---: | ---: |
| Decision Tree | 100.00% | 78.57% | **−21.43** ⚠️ |
| K-Nearest Neighbours | 91.07% | 67.86% | −23.21 ⚠️ |
| Logistic Regression | 89.29% | 82.14% | −7.15 |
| Random Forest | 100.00% | 89.29% | −10.71 |
| Gradient Boosting | 100.00% | 89.29% | −10.71 |
| AdaBoost | 100.00% | 92.86% | −7.14 |
| Bagging | 100.00% | 92.86% | −7.14 |
| **Bagging + AdaBoost** | **95.54%** | **92.86%** | **−2.68** ✅ |

Three things stand out:

1. **The single Decision Tree is a textbook overfitter** — perfect on training data, 78.57% on test, which is *exactly* the majority-class baseline. It memorised the training set and learned nothing useful.
2. **KNN is worse than doing nothing** (67.86% vs 78.57%). Six features in an unscaled space, 140 samples, and an imbalanced target is close to the worst case for distance-based models.
3. **Bagging + AdaBoost wins on the metric that matters** — not the highest training score, but the smallest gap between train and test (2.68 points), at 92.86% test accuracy.

### Why Bagging *with* AdaBoost

Two ideas stacked:

- **Bagging** trains many models on bootstrap samples and averages them — variance goes down, stability goes up.
- **AdaBoost** re-weights the samples each round, forcing later learners to concentrate on the cases the ensemble keeps getting wrong — bias goes down, and the minority class stops being ignored.
- **Together**, the bagged ensemble of boosted learners smooths out the individual boosting rounds, which is what keeps the train–test gap small while still handling the 110 : 30 imbalance.

## 🧭 Honest limitations

A 92.86% headline deserves context, and leaving this out is how student projects lose credibility:

- **Tiny test set.** 140 patients × 30% = **42 test rows**. 92.86% is 39 correct; one patient is worth 2.4 percentage points. The 95% confidence interval on that number is roughly ±8 points.
- **Single centre, single snapshot.** All patients come from one Delhi hospital. No external validation, so generalisation elsewhere is unproven.
- **Accuracy only.** No ROC-AUC, PR-AUC or calibration reported — with a 21% positive class, accuracy alone is a weak summary.
- **No cross-validation.** A single train–test split. Stratified 5-fold or repeated splits would give a far more trustworthy estimate.
- **Age may be doing most of the work.** With r = 0.56 and nobody under 40 above the threshold, a simple age rule might approach this performance. A model that cannot beat an age-only baseline is not adding clinical value — and that comparison has not been run yet.
- **Small cohort, wide inclusion.** 140 patients is enough to demonstrate a pipeline, not to train a deployable clinical model.

## 🚀 Roadmap

- [ ] Stratified k-fold cross-validation with confidence intervals
- [ ] ROC-AUC / PR-AUC, calibration curves, confusion matrix per fold
- [ ] Age-only baseline, to prove the extra features earn their place
- [ ] Handle the 110 : 30 imbalance properly (class weights, SMOTE, threshold tuning)
- [ ] Feature scaling inside a `Pipeline` so KNN and SVC are fairly evaluated
- [ ] SHAP values, to explain individual predictions to a clinician
- [ ] Hyperparameter search for the Bagging + AdaBoost ensemble
- [ ] External validation on a second cohort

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

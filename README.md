
# 🛠️ Industrial Predictive Maintenance: End-to-End ML Pipeline

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)  [![pt-br](https://img.shields.io/badge/lang-pt--br-green.svg)](README.pt-br.md) 

### **Business Impact: Reducing Downtime via Intelligent Failure Prediction**

Unplanned machinery downtime costs the manufacturing industry billions annually. This project delivers a high-precision predictive maintenance system using the [**AI4i 2020 Predictive Maintenance Dataset**](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset), achieving a robust balance between early failure detection and alarm reliability.

---

## 🚀 Key Results

|**Metric**|**Score**|**Impact**|
|---|---|---|
|**ROC AUC**|**0.9860**|Exceptional ability to distinguish between healthy and failing states.|
|**Optimized Recall**|**85%**|Successfully captures 8.5 out of 10 failures before they occur.|
|**Precision**|**~75.4%**|Minimizes "False Alarms," ensuring maintenance teams focus on real threats.|
|**Calibration**|**Isotonic**|Probabilities are aligned with real-world frequency for reliable decision-making.|

---
## 🧠 Explainable AI (XAI) & Insights

To ensure the model is trustworthy for plant engineers, I implemented **SHAP** to explain the "why" behind every prediction.

> ![SHAP Summary Plot](./images/shap-model-insights.png)
> 
> _Caption: SHAP values highlighting Torque and Process Temperature as the primary drivers of mechanical failure._

---

## 📊 Performance Analysis

> ![Final confusion matrix](./images/final-confusion-matrix.png)
> 
> _Caption: Confusion Matrix showcasing the strategic trade-off between sensitivity and precision._

---
## 🧠 Technical Highlights

- **Model Tournament:** Evaluated multiple architectures (Logistic Regression, RF, SVM, XGBoost). **LightGBM** emerged as the winner due to its superior speed/accuracy ratio.

- **Handling Imbalance:** Implemented **SMOTE** within a specialized pipeline to handle rare failure events without inducing data leakage.

- **Explainable AI (XAI):** Integrated **SHAP** (Shapley Additive Explanations) to provide transparency, allowing maintenance engineers to understand _why_ a machine is flagged for risk.

- **Production Packaging:** The final model is serialized into a **Production Package** using `joblib`, including the calibrated estimator, the optimized decision threshold, and the validated feature schema.

---
## 🧪 Feature Selection Benchmarking

To ensure the model remained lightweight for **Edge Computing** deployment without sacrificing accuracy, I conducted a "Tournament of Feature Selection Methods" to find the most robust subset of sensors:

- **Filter Methods:** Correlation Analysis and Variance Thresholding to remove redundant signals.
- **Wrapper Methods:** Recursive Feature Elimination (RFE) to find the optimal feature count.
- **Embedded Methods:** LightGBM and Random Forest "Gain-based" importance.
- **The Winner (Boruta):** I ultimately selected **Boruta** as the champion method. It outperformed others by identifying the "Shadow Features," ensuring that only sensors with statistically significant predictive power (The **Champion Features**) were included.

---
## 🛠️ Tech Stack

- **Data Science:** Pandas, NumPy, Scikit-Learn
- **Feature Selection:** Boruta-Py, RFE
- **Imbalanced Data:** Imbalanced-Learn (SMOTE)
- **Gradient Boosting:** LightGBM, XGBoost
- **Interpretability:** SHAP
- **Deployment Tools:** Joblib (Serialization)

---

## 📂 Project Structure


1.  **`01_data_ingestion_and_eda.ipynb`**: **Data Acquisition & Health Check.** Automated consumption of the UCI Predictive Maintenance dataset via API, followed by a deep dive into data hygiene. Focuses on identifying class imbalances, handling missingness, and analyzing sensor signal patterns to differentiate between normal operation and multiple failure modes.

2.  **`02_feature_engineering_and_selection.ipynb`**: **The Feature Tournament.** Creation of domain-specific features and benchmarking multiple selection methods (**Correlation Analysis, RFE, and Boruta**). This stage defines the "Champion Feature" set, optimizing dimensionality while preserving the most predictive sensor signals.

3.  **`03_model_tournament.ipynb`**: **Architectural Benchmarking.** A head-to-head competition between multiple baseline algorithms (**LightGBM, XGBoost, Random Forest, and SVC**) using stratified cross-validation. The goal is to identify which model architecture naturally captures the non-linear patterns of industrial failures before committing to intensive optimization.

4.  **`04_model_refinement_and_business_impact.ipynb`**: **Optimization & ROI Analysis.** Fine-tuning the winning model's hyperparameters and applying **Isotonic Calibration** to ensure predicted probabilities reflect real-world failure risks. The notebook concludes with **SHAP** interpretability (XAI) and a **Business Impact** analysis to calculate ROI based on maintenance costs and prevented breakdowns.


---

## 🔧 Installation & Usage

To reproduce this project or explore the notebooks, you can either set up a local environment or use **Docker** for a seamless, isolated experience.

### **1. Clone the Repository**

```bash
git clone https://github.com/your-username/ML-Industrial-Predictive-Maintenance-Pipeline.git
cd ML-Industrial-Predictive-Maintenance-Pipeline
```

### **2. Choose Your Environment**

#### **Option A: Using Docker (Recommended)**
This is the fastest way to avoid dependency conflicts. It launches a containerized Jupyter environment with all libraries pre-installed.

1. **Build the image:**
   ```bash
   docker build -t predictive-maintenance-ml .
   ```
2. **Run the container:**
   ```bash
   docker run -p 8888:8888 predictive-maintenance-ml
   ```
3. **Access:** Open your browser and go to `http://localhost:8888`.

#### **Option B: Local Setup (Manual)**
1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

### **3. Running the Pipeline**

The project follows a modular structure to ensure a robust workflow. Run the notebooks sequentially from **01 to 04** to maintain pipeline integrity.

**Pipeline Flow:** `01_Data_Ingestion` → `02_Feature_Selection` → `03_Model_Tournament` → `04_Impact_Analysis`

> [!IMPORTANT]  
> **Sequential Execution:** Please follow this order strictly. Each stage generates specific artifacts (Parquet files), configurations (JSON), and model binaries required for the subsequent steps.

### **4. Using the Pre-trained Model**

The final calibrated model is stored in a production-ready package:

```python
import joblib

# Load the model package
model_package = joblib.load('models/lgbm_calibrated_v1.joblib')

# Predict probability of failure
# Ensure input data matches the 'champion_features' schema
prediction = model_package.predict_proba(new_sensor_data)
```

---
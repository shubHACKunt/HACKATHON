

🩺 HEALYTICS

AI-Powered Medical Claim Denial Prediction & Chatbot Assistant with Gemma Integration



📖 Overview

HEALYTICS is a healthcare analytics project that leverages machine learning and LLM-based reasoning to predict medical claim denials and provide explainable insights into the causes behind them.
The system combines a CatBoost-based predictive model with a Gemma LLM chatbot, integrated into a Streamlit dashboard, to help healthcare providers and billing teams proactively identify and address claim denials.

Developed as part of a 1-day Healthcare AI Hackathon, this project demonstrates a complete, explainable AI pipeline — from dataset generation to model deployment and conversational integration.



💡 Problem Statement

Medical claim denials are one of the largest hidden drains on hospital revenue.
Every year, more than $3 trillion in medical claims are submitted, out of which nearly $262 billion are denied — and 65% of those are never resubmitted, resulting in unrecoverable financial loss.

This leads to:
	•	Increased administrative costs
	•	Delayed reimbursements and cash flow bottlenecks
	•	Reduced patient satisfaction due to billing errors
	•	Wasted time on manual claim correction and resubmission

The denial management process often lacks predictive insight. Hospitals only find out about a denial after it happens.
HEALYTICS solves this by predicting denials before submission, explaining why they might occur, and guiding users via an AI chatbot assistant.



🧠 Dataset Creation

🏥 Data Sources and Fact Sheets

Because healthcare data is sensitive and restricted, we designed a synthetic but domain-realistic dataset using information derived from trusted public fact sheets and coding standards:
	•	NIH (National Institutes of Health) — Claim process & patient attribute guidelines
	•	WRDS (Wharton Research Data Services) — Financial variables and payer trends
	•	SNOMED CT — Diagnosis and procedure terminologies
	•	CMS (Centers for Medicare & Medicaid Services) — Claim denial patterns and payer rules

🧩 Dataset Design Process
	1.	Fact Sheet Curation
Extracted real-world denial reasons, CPT–ICD10 pairing rules, and payer-specific criteria.
	2.	Rule Generation
Converted domain knowledge into logical rules such as:
	•	Invalid CPT/ICD pairing → Denial
	•	Missing modifier code → Denial
	•	Out-of-network plan type → Denial
	•	Gender mismatch with CPT code (e.g., male + maternity procedure) → Denial
	3.	Synthetic Data Generation
Simulated realistic claims with features such as:
	•	Patient Information: Gender, Age, Visit Type
	•	Administrative: Payer, Plan Type, Claim Amount, Dates
	•	Clinical: CPT, ICD10 Codes, Dx Pairing Validity
	•	Outcome Label: Approved / Denied
	4.	Dataset Composition

Feature	Description
Gender	Male / Female
Payer	Insurance provider (e.g., Medicare, BlueCross)
Plan_Type	HMO / PPO / Medicaid / Commercial
CPT	Procedure code
ICD10_Codes	Diagnosis code
Dx_Pairing_Validity	Valid / Invalid pairing flag
Claim_Amount	Numeric value
Outcome	Approved / Denied

Dataset size: ~80,000 records

⚙️ Methodology

1. Preprocessing
	•	Label encoding for categorical variables
	•	Outlier treatment for Claim_Amount
	•	Stratified train-test split (80/20)
	•	Feature scaling (where applicable for baseline models)

2. Model Training

We trained and compared several models:
	•	CatBoost Classifier
	•	LightGBM
	•	XGBoost
	•	Random Forest
	•	Logistic Regression
	•	MLP Classifier (Neural Network)

Each model was evaluated using cross-validation and tuned for optimal hyperparameters.

3. Model Evaluation Metrics
	•	Accuracy
	•	Precision
	•	Recall
	•	F1-score
	•	ROC-AUC
	•	Confusion Matrix
	•	SHAP-based feature importance

4. Model Selection

CatBoost was chosen as the final model for production deployment because:
	•	Handles categorical features natively
	•	Offers high interpretability (built-in SHAP support)
	•	Robust performance on imbalanced and mixed-type data
	•	Minimal preprocessing required

5. Explainability
	•	Used SHAP values from CatBoost to interpret which features most strongly influenced each prediction.
	•	Displayed as interactive visual plots within the Streamlit dashboard.


🧰 Tools & Technologies

Category	Tools Used
Language	Python 3.10+
Libraries	pandas, numpy, scikit-learn, catboost, shap, matplotlib
Visualization & UI	Streamlit
Model Serialization	Joblib
Chatbot Integration	Gemma 3:1b via Ollama
Data Sources	NIH, CMS, WRDS, SNOMED CT
Version Control	GitHub


💬 Gemma Chatbot Integration

The Gemma assistant acts as an intelligent conversational layer within the dashboard.

Functions:
	•	Explains reasons for model predictions
	•	Answers medical coding queries (CPT/DX)
	•	Provides contextual reasoning from claim data
	•	Supports general LLM-based medical analytics

Implementation Highlights:
	•	Integrated via Ollama API
	•	Real-time text generation and response streaming
	•	Coexists seamlessly inside Streamlit interface
	•	Functions as a floating chatbot window


🌐 Streamlit Dashboard

The dashboard offers an intuitive, interactive interface for:
	•	Submitting or uploading claim data
	•	Viewing real-time prediction results
	•	Exploring SHAP explanations
	•	Conversing with the integrated Gemma chatbot

It includes:
	•	Responsive layout
	•	Full background image
	•	Sidebar for model selection or settings
	•	Dynamic visualization of results

Launch the dashboard:

streamlit run app/streamlit_app.py




🧾 Results

Model	Accuracy	Precision	Recall	F1 Score
CatBoost	93.4%	0.92	0.94	0.93
LightGBM	91.8%	0.90	0.91	0.91
XGBoost	90.2%	0.88	0.90	0.89
Random Forest	87.5%	0.85	0.87	0.86
Logistic Regression	81.3%	0.79	0.80	0.79
MLP	85.6%	0.83	0.84	0.83

Best Model: CatBoost
Key Feature Drivers (SHAP):
	1.	Dx_Pairing_Validity
	2.	CPT Code Category
	3.	Payer Type
	4.	Plan Type
	5.	Claim Amount



🚀 Installation & Setup

# Clone repository
git clone https://github.com/<your-username>/HEALYTICS.git
cd HEALYTICS

# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run app/streamlit_app.py


⸻

🔮 Future Scope
	•	Integration with FHIR/HL7 data exchange standards
	•	Real-time claim validation APIs
	•	Expansion of Gemma + RAG for knowledge-grounded responses
	•	Full-scale deployment using Docker + FastAPI
	•	Integration with real hospital billing systems

🧑‍⚕️ Project Context

Developed as part of a Healthcare AI Hackathon, HEALYTICS demonstrates how AI + LLMs can drive efficiency, explainability, and automation in healthcare revenue cycle management.


👥 Contributors
	•	Shubham Singh — Machine Learning, Streamlit Development, LLM Integration
	•	Nikitha Marapaka
	• Akanksha Poreddy



🏷️ License

This project is licensed under the MIT License — free for research, learning, and adaptation.



🙏 Acknowledgements

Thanks to:
	•	NIH, CMS, WRDS, and SNOMED CT for factual and reference data
	•	CatBoost and Streamlit communities
	•	Gemma & Ollama for enabling efficient local LLM integration


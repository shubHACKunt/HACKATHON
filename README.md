🩺 HEALYTICS

AI-Powered Medical Claim Denial Prediction & Gemma Chatbot Integration

⸻

📘 Overview

HEALYTICS is an AI-driven healthcare analytics system that predicts medical claim denials, explains the reasons behind them, and integrates a Gemma-powered LLM chatbot for interactive assistance.

Built with CatBoost, Streamlit, and Gemma, it provides end-to-end insight into the hospital revenue cycle — helping healthcare organizations reduce losses and improve efficiency.

⸻

💡 Motivation

Claim denials are a major challenge in healthcare — over $262 billion worth of claims are denied annually, and 65% of those are never resubmitted.

HEALYTICS aims to tackle this issue by:
	•	Predicting denials before submission.
	•	Explaining the reasons behind each denial.
	•	Empowering RCM teams with real-time insights through an intelligent chatbot assistant.

⸻

🧠 Dataset Creation

The dataset was custom-built using factual resources from healthcare authorities and public datasets:
	•	NIH (National Institutes of Health)
	•	WRDS (Wharton Research Data Services)
	•	SNOMED CT
	•	CMS (Centers for Medicare & Medicaid Services)

Using these, we created a fact sheet and derived rules to simulate realistic claim approval and denial scenarios.
Each record represents a medical claim with fields such as:
	•	Patient Demographics
	•	Payer and Plan Type
	•	CPT & ICD-10 Codes
	•	Dx Pairing Validity
	•	Claim Amount, Date, etc.

The result is a synthetic yet domain-grounded dataset for supervised ML training.

⸻

⚙️ System Features

Module	Description
🧮 Prediction Engine	Predicts whether a claim will be approved or denied
🔍 Explainability (SHAP)	Provides visual explanations of model predictions
💬 Gemma Chatbot	AI assistant that explains claim results and supports healthcare Q&A
📊 Dashboard Analytics	Interactive Streamlit dashboard for visualization
🧾 Rule-Based Data Creation	Generated realistic claim data from healthcare standards


⸻

🧩 Machine Learning Models

Multiple models were trained and compared, including:

Model	Highlights	Result
🟩 CatBoost	Handles categorical data natively, explainable via SHAP, high accuracy	✅ Final model used
LightGBM	Fast gradient boosting, efficient	High
XGBoost	Tuned via grid search, reliable performance	High
Random Forest	Ensemble baseline	Moderate
Logistic Regression	Interpretable linear model	Moderate
MLP (Neural Net)	Captures nonlinear patterns	Variable

CatBoost achieved the best accuracy and explainability, making it the final production model.

⸻

🧮 Model Evaluation
	•	Accuracy
	•	Precision / Recall / F1-score
	•	Confusion Matrix
	•	Feature Importance (SHAP values)

The combination of high interpretability and robust performance made CatBoost ideal for healthcare claim analysis.

⸻

🧾 Tech Stack

Languages & Libraries
	•	Python 3.10+
	•	pandas, numpy, scikit-learn
	•	CatBoost, LightGBM, XGBoost
	•	SHAP, Matplotlib
	•	Joblib

Frameworks
	•	Streamlit (Dashboard UI)
	•	Gemma / Ollama (Chatbot Integration)

⸻

🌐 Streamlit Dashboard

The dashboard serves as the front-end for:
	•	Uploading or manually entering claim data
	•	Getting real-time prediction (Approved / Denied)
	•	Visualizing SHAP explanations
	•	Chatting with Gemma, the built-in healthcare assistant

It also features:
	•	A background image for full-page aesthetics
	•	Smooth layout for both analytics and chatbot interaction

Launch locally with:

streamlit run app/streamlit_app.py


⸻

🤖 Gemma Chatbot Integration

The integrated Gemma assistant adds conversational intelligence to the app:
	•	Explains reasons for claim denial predictions
	•	Assists with CPT / DX code clarification
	•	Provides medical policy reasoning
	•	Supports general LLM-based Q&A

Gemma runs locally via Ollama for privacy and offline support.

⸻


🚀 Installation

# Clone repository
git clone https://github.com/<your-username>/HEALYTICS.git
cd HEALYTICS

# Install dependencies
pip install -r requirements.txt

# Run the dashboard
streamlit run app/streamlit_app.py


⸻

🔮 Future Enhancements
	•	Integration with FHIR / HL7 standards
	•	Automated Denial Prevention System
	•	Gemma + RAG pipeline for medical documentation retrieval
	•	Docker + FastAPI deployment for scalable inference
	•	Live connection to EHR / claim management systems

⸻

🧑‍⚕️ Project Context

Developed as part of a 1-day Healthcare AI Hackathon, HEALYTICS showcases:
	•	Data-driven innovation in healthcare operations
	•	Explainable AI for trust and transparency
	•	LLM-powered medical analytics

⸻

👥 Contributors
	•	Shubham Singh – Machine Learning 
	•	Nikitha Marapaka - Streamlit
  • Akanksha Poreddy - LLM Integration
⸻

🏷️ License

This project is licensed under the MIT License — free to use and modify for educational or research purposes.

⸻

🌟 Acknowledgements

Special thanks to:
	•	NIH, CMS, WRDS, and SNOMED CT for data references
	•	The open-source ML and Streamlit community
	•	Gemma & Ollama for enabling local LLM integration


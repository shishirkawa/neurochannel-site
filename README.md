# 🧠 NeuroChannel AI
### EEG-Based Behavioral Addiction Classification & Channel Importance Analysis

NeuroChannel AI is a machine learning research platform designed to analyze EEG-derived features, classify Behavioral Addiction Disorder, and identify the EEG channels that contribute useful information to the classification process.

The project combines machine learning, EEG feature analysis, channel selection, and explainable AI into an integrated research application.

---

## 🎯 Project Objectives

The primary objectives are:

- Classify EEG subjects into Healthy Control and Behavioral Addiction Disorder categories.
- Analyze the contribution of individual EEG channels.
- Identify and rank important EEG channels.
- Compare classification performance using different channel configurations.
- Provide interpretable model predictions using Explainable AI techniques.

## 🔬 EEG Dataset

The research uses EEG-derived features from 19 scalp electrodes.

**EEG Channels:**

FP1, FP2, F7, F3, Fz, F4, F8, T3, C3, Cz, C4, T4, T5, P3, Pz, P4, T6, O1, O2.

**Frequency Bands:**
- Delta
- Theta
- Alpha
- Beta
- High Beta
- Gamma

**Feature Types:**
- Absolute Band Power (AB)
- Coherence (COH)

The documented feature structure contains 1,140 expected EEG features:
- 114 Absolute Band Power features.
- 1,026 Coherence features.

Actual dataset schemas are validated against the available source files.

## ⚙️ Key Features

The application is being developed around the following modules:

- **Dashboard:** Research overview and dataset statistics.
- **Dataset Management:** Upload, preview, and validate EEG datasets.
- **Channel Analysis:** Analyze and visualize the 19 EEG channels.
- **Model Performance:** Evaluate and compare machine learning models.
- **Channel Selection:** Compare Top-3, Top-5, All-19, and custom channel configurations.
- **Prediction:** Classify new subjects using extracted EEG features.
- **Explainable AI:** Understand model predictions using SHAP.
- **Experiment History:** Maintain experiment records and results.
- **Reports:** Generate research summaries and evaluation reports.

Feature availability depends on successful integration and validation of the underlying research implementations.

## 🧪 Machine Learning Methodology

The research explores:

- Channel-wise classification.
- ROC-AUC-based channel ranking.
- ANOVA F-test.
- L1 Logistic Regression.
- Borda Count ranking.
- Top-K channel selection.
- Model performance evaluation.
- SHAP-based explainability.

The application integrates five existing model implementations from the research project. Their algorithms and evaluation results are documented separately.

## 🏗️ Technology Stack

**Frontend**
- React.js
- TypeScript
- Vite
- Tailwind CSS
- Recharts

**Backend**
- Python
- FastAPI

**Machine Learning & Data Processing**
- Scikit-learn
- Pandas
- NumPy
- SciPy
- Imbalanced-learn
- SHAP

**Storage**
- SQLite
- Local file storage

## 📁 Project Structure

The project is organized into the following major components:

```text
NeuroChannel-AI/
│
├── frontend/          # React frontend
├── backend/           # FastAPI backend
├── Datasets/           # Research datasets
├── Models/             # Existing ML implementations
├── Documentation/      # Research documentation
│
├── prompt.md           # Application development prompt
├── README.md           # Project documentation
└── .gitignore
```

The actual directory structure may evolve as development progresses.

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or compatible version required by the project dependencies.
- Node.js and npm.
- Git.

### Backend Setup

Open a terminal:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload --port 8000
```

### Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed by Vite in your terminal.

*Note: Update these commands if the final project structure or backend entry point differs.*

## 📊 Research Approach

The research workflow consists of:

1. EEG dataset inspection and validation.
2. Behavioral Addiction Disorder and Healthy Control filtering.
3. EEG feature preprocessing.
4. Channel-wise classification.
5. Channel importance ranking.
6. Borda Count aggregation.
7. Top-K channel selection.
8. Model training and evaluation.
9. Explainable AI analysis.
10. Experiment comparison and reporting.

## ⚠️ Research Disclaimer

NeuroChannel AI is an academic research prototype. Its predictions and analysis are not clinically validated and must not be used as a substitute for professional diagnosis or treatment.

## 👨‍💻 Project Information

**Project:** NeuroChannel AI  
**Domain:** Artificial Intelligence / Machine Learning / EEG Analysis  
**Focus:** Behavioral Addiction Disorder Classification and EEG Channel Importance Analysis

---

*Developed as part of an academic research project.*

# 💧 WaterWatch AI
### AI-Powered Water-Quality Anomaly Detection & Risk-Screening Prototype

<p align="center">
  <strong>Explore water-quality data. Screen measurements. Identify unusual patterns.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/SDG_6-Clean_Water-26BDE2?style=for-the-badge" alt="SDG 6">
</p>

<p align="center">
  <a href="#-about-the-project">About</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-getting-started">Installation</a> •
  <a href="#-limitations--responsible-use">Limitations</a>
</p>

---

## 🌊 About the Project

**WaterWatch AI** is an educational, AI-powered water-quality anomaly detection and risk-screening prototype developed as an Artificial Intelligence capstone project.

Inspired by **United Nations Sustainable Development Goal 6 (SDG 6): Clean Water and Sanitation**, the project explores how data processing, configurable reference thresholds, and machine-learning techniques can be brought together in an interactive dashboard.

Users can enter water-quality measurements manually or upload a CSV dataset to review screening results, identify unusual patterns, explore visualizations, and maintain a local history of saved manual samples.

> **Important:** WaterWatch AI is an educational prototype, not a certified drinking-water testing system. Its outputs must not be used to determine whether water is safe to drink.

## 🖥️ Screenshots

### Manual sample dashboard

![WaterWatch AI manual sample dashboard](docs/images/manual-dashboard.jpeg)

### Screening result and saved sample

![WaterWatch AI screening result](docs/images/analysis-result.jpeg)

### Hindi interface

![WaterWatch AI Hindi interface](docs/images/hindi-interface.jpeg)

## ✨ Features

| Feature | Description |
|---|---|
| Manual sample entry | Enter pH, turbidity, TDS, conductivity, and hardness measurements. |
| CSV upload | Upload CSV datasets for batch analysis. |
| Rule-based screening | Compare measurements against configurable reference thresholds. |
| Anomaly detection | Identify unusual measurement patterns using Isolation Forest. |
| Random Forest demonstration classifier | Train a demonstration classifier using the bundled synthetic dataset. |
| Sample history | Store and review manually analyzed samples using SQLite. |
| Interactive visualizations | Explore data through Plotly charts. |
| Downloadable results | Export analyzed CSV data. |
| English and Hindi labels | Switch dashboard interface labels between English and Hindi. |
| Next-step guidance | Display cautious guidance for further investigation. |

## 🎯 Project Objectives

- Build an accessible interface for exploring water-quality measurements.
- Demonstrate threshold-based screening alongside machine-learning anomaly detection.
- Apply Python-based data processing and visualization.
- Maintain local records of manually analyzed samples.
- Explore an AI-assisted data application inspired by SDG 6.

## 🧠 How It Works

The application supports two main input methods: manual sample entry and CSV upload.

```mermaid
flowchart TD
    A[Water-quality measurements] --> B{Input method}
    B --> C[Manual sample entry]
    B --> D[CSV upload]
    C --> E[Measurement processing]
    D --> E
    E --> F[Rule-based screening]
    E --> G[Isolation Forest anomaly detection]
    F --> H[Dashboard results]
    G --> H
    H --> I[Interactive visualizations and guidance]
    H --> J[SQLite sample history]
    D --> K[Download analyzed CSV]
```

### 1. Rule-Based Screening

The screening module compares available measurements against configurable thresholds:

| Parameter | Configured range in the current screening module |
|---|---:|
| pH | 6.5–8.5 |
| Turbidity | 0–5 |
| TDS | 0–500 |
| Conductivity | 0–1500 |
| Hardness | 0–200 |

These are illustrative, configurable screening thresholds in the project code. They are not a declaration of regulatory compliance or a drinking-water safety standard.

The module returns:
- `Insufficient data` when no supported measurements are supplied.
- `No configured threshold exceeded` when no available parameter is outside its configured range.
- `Further review recommended` when one parameter is flagged.
- `Priority follow-up recommended` when two or more parameters are flagged.

### 2. Isolation Forest Anomaly Detection

The application uses **Isolation Forest**, an unsupervised machine-learning method, to identify measurements that appear unusual relative to the patterns learned by the model.

The model pipeline:
1. Selects pH, turbidity, TDS, conductivity, and hardness.
2. Replaces infinite values with missing values.
3. Imputes missing values using the median.
4. Scales the features using `StandardScaler`.
5. Fits an `IsolationForest` model.

An anomaly flag is model-relative. It is not a probability that water is unsafe.

### 3. Random Forest Demonstration Classifier

The project also trains a **Random Forest classifier** with 150 estimators using the bundled `demo_reference_label` field.

This is a demonstration component trained on synthetic labels. It is not a validated water-potability prediction model and should not be presented as one.

## 🧰 Technology Stack

| Technology | Role |
|---|---|
| Python | Core application language |
| Streamlit | Interactive dashboard |
| Pandas | Tabular data handling and CSV processing |
| NumPy | Numerical operations |
| Scikit-learn | Isolation Forest and Random Forest models |
| Plotly | Interactive charts and visualizations |
| SQLite | Local storage of saved sample history |

Other packages listed in `requirements.txt` support the project's additional workflows.

## 📁 Project Structure

```text
WaterWatch-AI/
├── app.py
├── requirements.txt
├── data/
│   └── demo_water_quality.csv
├── src/
│   ├── screening.py
│   ├── modeling.py
│   ├── database.py
│   └── translations.py
├── tests/
│   └── test_screening.py
└── docs/
    └── images/
        ├── manual-dashboard.jpeg
        ├── analysis-result.jpeg
        └── hindi-interface.jpeg
```

## ⚙️ Getting Started

### Prerequisites

- Python installed on your system
- pip package installer
- Git

### 1. Clone the repository

```bash
git clone https://github.com/GURPREETSINGHKAINTH12/WaterWatch-AI.git
cd WaterWatch-AI
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit in your browser.

## 📊 Using the Dashboard

### Manual Sample Analysis

1. Open **Manual sample** in the sidebar.
2. Enter a location label.
3. Provide the available measurements: pH, turbidity, TDS, conductivity, and hardness.
4. Select **Analyze sample**.
5. Review the screening result, flagged parameters, and anomaly result.
6. Select **Save result** to store the sample in local history.

### CSV Analysis

1. Open **Upload CSV** in the sidebar.
2. Upload a CSV containing the required measurement columns.
3. Review the dataset and run the analysis.
4. Explore the available screening and anomaly results.
5. Download the analyzed CSV.

Required measurement columns:

```text
ph
turbidity
tds
conductivity
hardness
```

Use numeric values for these columns.

### Sample History

Open **Sample history** to review manually analyzed samples saved in the local SQLite database.

## 🧪 Dataset Information

The bundled file `data/demo_water_quality.csv` contains synthetic demonstration records used for application demonstrations and model training.

Important considerations:

- The records are synthetic, not certified laboratory measurements.
- `demo_reference_label` is a synthetic demonstration label, not verified laboratory ground truth.
- Model outputs are not validated for real-world public-health decisions.
- Real-world performance claims require documented datasets and suitable validation.

## 🧪 Tests

The repository includes screening tests for:
- A sample with no configured threshold exceeded.
- A sample with multiple flagged parameters.
- An empty sample with insufficient data.

Run the tests from the repository root:

```bash
pytest
```

## ⚠️ Limitations & Responsible Use

WaterWatch AI is an educational prototype, not a certified drinking-water testing system.

- The bundled dataset is synthetic and intended for demonstration.
- The demonstration classifier and anomaly detector are not validated for public-health decisions.
- A screening result or anomaly flag does not establish that water is safe or unsafe.
- The included measurements cannot identify every possible contaminant, including pathogens and many chemicals.
- The configured thresholds are illustrative values in the project code, not a substitute for applicable local drinking-water standards.
- Sampling quality, measurement accuracy, and laboratory confirmation matter.

**For drinking-water decisions, use certified laboratory testing and consult applicable local standards and qualified authorities.**

## 🚀 Future Enhancements

Potential directions for further development:

- Integrate documented real-world water-quality datasets.
- Expand measurement coverage where reliable data is available.
- Improve model evaluation using appropriate validation methods.
- Add clearer explanations for flagged measurements.
- Enhance report generation and export options.
- Expand accessibility and multilingual support.

These are possible future improvements, not features currently claimed as implemented.

## 🎓 Project Context

WaterWatch AI was developed as an Artificial Intelligence capstone project, applying concepts from data processing, machine learning, and interactive application development to an SDG 6-inspired use case.

## 👨‍💻 Author

**Gurpreet Singh Kainth**

- GitHub: [@GURPREETSINGHKAINTH12](https://github.com/GURPREETSINGHKAINTH12)
- Project repository: [WaterWatch AI](https://github.com/GURPREETSINGHKAINTH12/WaterWatch-AI)

---

<p align="center">
  <strong>WaterWatch AI 💧</strong><br>
  Exploring data. Understanding patterns. Supporting awareness of clean water.
</p>

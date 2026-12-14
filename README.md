# Heart Health Classification — Learning Prototype

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Educational portfolio prototype** | [Pavan Kumar](https://github.com/pavankumar982)

## Overview

An early Streamlit classification prototype that converts numerical and categorical heart-health features into a pandas DataFrame and calls a saved classifier.

## Repository structure

| File | Purpose |
| --- | --- |
| `app.py` | Streamlit interface and inference logic |
| `rf_model.pkl` | Serialized model artifact |
| `requirements.txt` | Python dependencies |

## Local setup

```bash
git clone https://github.com/pavankumar982/Heart_Health_Prediction.git
cd Heart_Health_Prediction
python -m venv .venv
# Activate the virtual environment for your operating system
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Setup has not been independently run during this documentation update. Serialized pickle files can execute code when loaded; only use trusted artifacts. Dependency versions may need to match the training environment.

## Known limitations and next steps

The current app fits StandardScaler to a single input row, which collapses the scaled features to zero. The original training-fitted preprocessing must be restored before interpreting outputs. The application labels are not clinically validated and cannot predict a future heart attack. Training data and evaluation metrics are not documented. See the newer [CardioAI project](https://github.com/pavankumar982/Cardio-Health-using-ML) for a documented training and evaluation pipeline.

Future improvements: reproducible training script, fitted preprocessing pipeline, held-out evaluation and automated tests.

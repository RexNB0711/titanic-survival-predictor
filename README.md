# Titanic Survival Predictor

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine%20Learning-orange)
![Streamlit](https://img.shields.io/badge/Streamlit-Deployed-red)
![Status](https://img.shields.io/badge/Status-Live-brightgreen)

## Project Overview

The Titanic Survival Predictor is an interactive machine learning
web application that estimates passenger survival probabilities
using historical Titanic passenger data.

The application integrates a pre-trained Scikit-learn pipeline
with a Streamlit interface, allowing users to enter passenger
characteristics and receive real-time classification predictions.

This project demonstrates practical experience in machine learning
integration, data preprocessing, software testing, dependency
management, version control, and cloud deployment.

## Live Application

**[Launch the Titanic Survival Predictor](https://rex-titanic-survival-predictor.streamlit.app)**

The application is publicly accessible through Streamlit Community
Cloud and requires no local installation.

## Key Features

- Interactive passenger input form
- Real-time machine learning predictions
- Estimated survival probabilities
- Automated input transformation
- Integration with a pre-trained ML pipeline
- Model validation metrics displayed in the interface
- Public cloud deployment

## Input Features

| Feature | Description |
|---|---|
| Passenger Class | First, second, or third class |
| Sex | Sex as recorded in the historical dataset |
| Age | Passenger age in years |
| Siblings / Spouses | Number aboard the Titanic |
| Ticket Fare | Historical ticket price |
| Port of Embarkation | Southampton, Cherbourg, or Queenstown |

## Model Performance

The supplied model was evaluated using a held-out validation dataset.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 79.9% |
| F1 Score | 0.714 |
| Validation Samples | 179 |

Accuracy measures the proportion of correct predictions, while
the F1 score balances precision and recall.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.14 | Application development |
| Pandas | Input data transformation |
| Scikit-learn | Machine learning inference |
| Joblib | Loading the serialized model |
| Streamlit | Interactive web interface |
| Conda | Environment management |
| Git | Version control |
| GitHub | Source code hosting |
| Streamlit Community Cloud | Application deployment |

## Application Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Streamlit Interface]
    B --> C[Pandas DataFrame]
    C --> D[Pre-trained ML Pipeline]
    D --> E[Classification Prediction]
    D --> F[Survival Probability]
    E --> G[Display Results]
    F --> G
```

The application collects passenger information, transforms the
inputs into the feature schema expected by the fitted pipeline,
generates a prediction, and displays the estimated survival
probability.

## Repository Structure

```text
titanic-survival-predictor/
├── app.py
├── model_pipeline.joblib
├── requirements.txt
└── README.md
```

- `app.py` - Streamlit interface and prediction logic.
- `model_pipeline.joblib` - Serialized machine learning pipeline
  and validation metrics.
- `requirements.txt` - Required Python dependencies.
- `README.md` - Project documentation.

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/RexNB0711/titanic-survival-predictor.git
cd titanic-survival-predictor
```

### 2. Create a Python environment

```bash
conda create -n titanic-deployment -c conda-forge python=3.14 pip -y
conda activate titanic-deployment
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Launch the application

```bash
python -m streamlit run app.py
```

## Implementation and Deployment

My contributions to this project include:

- Implementing serialized model loading.
- Integrating the fitted machine learning pipeline.
- Transforming user inputs into structured feature data.
- Implementing classification and probability predictions.
- Configuring an isolated Python environment.
- Resolving dependency and environment compatibility issues.
- Testing multiple passenger scenarios.
- Managing source code through Git and GitHub.
- Deploying the application to Streamlit Community Cloud.
- Verifying public accessibility.

## Project Limitations

This application is an educational demonstration based on
historical Titanic passenger data.

Predictions reflect statistical patterns learned by the supplied
model and should not be interpreted as guaranteed outcomes,
causal conclusions, or modern maritime safety assessments.

## Future Improvements

- Add automated application tests.
- Introduce model explainability visualizations.
- Compare alternative classification algorithms.
- Expand model evaluation and performance reporting.
- Improve the user interface and accessibility.

## Acknowledgments

Developed as part of the Introduction to Data Science coursework
at Oakland University.

The original starter application and trained machine learning
pipeline were provided by the course instructor. My work focused
on application implementation, model integration, testing,
environment configuration, and cloud deployment.

## Author

**Rex Bell**

Artificial Intelligence Student | Oakland University

[GitHub Profile](https://github.com/RexNB0711)

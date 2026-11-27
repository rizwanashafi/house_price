# House Price Prediction

A practical machine learning application that estimates house prices from property area using Python, Flask, scikit-learn, Pandas, and NumPy.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

## Why This Project Matters

House prices can feel difficult to estimate, particularly for people exploring the property market. This project is a hands-on example of how a machine learning model can turn property area into a simple price estimate—and how that model can be made available through a small web application.

It brings together model training, model saving, and a Flask interface in one approachable project.

## Features

- Estimate a house price from its area in square feet
- Train a Linear Regression model with scikit-learn
- Save and load the trained model with Pickle
- Submit a prediction through a Flask web interface
- Explore the project through a Jupyter Notebook

## How It Works

1. The training script reads property area and price data.
2. A Linear Regression model learns the relationship between area and price.
3. The trained model is saved as `model.pkl`.
4. The Flask application loads the model and uses the submitted area to return an estimate.

## Tech Stack

| Category | Technology |
|---|---|
| Language | Python |
| Machine learning | scikit-learn |
| Data handling | Pandas, NumPy |
| Web application | Flask |
| Model storage | Pickle |
| Analysis | Jupyter Notebook |

## Repository Structure

```text
house_price/
├── data/                  # House price dataset
├── static/                # Static assets
├── templates/             # Flask HTML templates
├── app.py                 # Flask application
├── model.py               # Model training script
├── model.ipynb            # Notebook for analysis and experimentation
├── model.pkl              # Serialized model used by the app
└── requirements.txt       # Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.9 or newer
- pip

### 1. Clone the repository

```bash
git clone https://github.com/rizwanashafi/house_price.git
cd house_price
```

### 2. Create and activate a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS or Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser and enter a property area to try the prediction form.

> The repository includes a saved model at `model.pkl`. If you want to retrain it, review the data path in `model.py` and ensure it matches the dataset location in your checkout before running `python model.py`.

## Machine Learning Approach

The model uses **Linear Regression** with one input feature:

- **Input:** property area in square feet
- **Target:** house price in Indian Rupees

This is a straightforward baseline model and an educational demonstration. A more reliable real-world estimate would need more relevant property features, broader and representative data, and careful evaluation on data the model has not seen during training.

## Possible Next Steps

- Compare Linear Regression with other regression algorithms
- Evaluate the model with train/test splits and appropriate metrics
- Add features such as location, number of bedrooms, and property age
- Improve validation and error handling for user input
- Add automated tests
- Package and deploy the application

## What This Project Demonstrates

This project is a practical portfolio example of Python development, regression modeling, data handling, model serialization, and connecting a machine learning model to a Flask application.

## Contributing

Suggestions and improvements are welcome. You can open an issue to share an idea or submit a pull request with a focused change.

## Author

**Rizwana Shafi**

- GitHub: [@rizwanashafi](https://github.com/rizwanashafi)
- Project: [House Price Prediction](https://github.com/rizwanashafi/house_price)

## Note

This project is for learning and demonstration purposes. Its predictions are not professional real-estate valuations or financial advice.

# Air Quality Index (AQI) Predictor

A web-based Air Quality Index (AQI) prediction application built with **Python, Flask, and Machine Learning**. Users enter concentrations of common air pollutants along with weather measurements, and the application predicts an AQI value and displays its corresponding air-quality category.

## Features

- Predicts AQI using a trained **Random Forest Regressor**.
- Accepts eight input parameters: PM2.5, PM10, NO2, SO2, CO, O3, temperature, and humidity.
- Displays the predicted AQI and its category with a category-specific colour.
- Includes sample datasets for trying different air-quality conditions.
- Displays pollutant information using a frontend chart.
- Validates API inputs and returns error messages for missing, invalid, or negative values.
- Saves prediction inputs, results, categories, and timestamps to `aqi_prediction_log.csv`.
- Provides API endpoints for predictions, sample data, and application health.

## Technology Stack

### Backend and Machine Learning
- Python
- Flask
- Flask-CORS
- NumPy
- Pandas
- Scikit-learn
- Joblib

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Chart.js
- Font Awesome

## Project Structure

```text
my proje/
├── app.py                    # Flask application and prediction API
├── model_train.py             # Generates training data and trains the model
├── aqi_model.pkl              # Saved trained Random Forest model
├── scaler.pkl                 # Saved StandardScaler
├── index.html                 # Main web page
├── style.css                  # Frontend styles
├── script.js                  # Frontend interactions and API calls
├── sample_training_data.csv   # Sample rows from generated training data
├── feature_importance.csv     # Feature importance values from training
├── model_summary.txt          # Model evaluation summary
└── aqi_prediction_log.csv     # Prediction history (created/updated at runtime)
```

## Requirements

- Python 3.9 or later is recommended.
- pip

Install the required Python packages:

```bash
pip install flask flask-cors numpy pandas scikit-learn joblib
```

## Run the Project

1. Download or extract the project folder.
2. Open a terminal in the project directory (the directory containing `app.py`).
3. Install the dependencies using the command above.
4. Ensure that `aqi_model.pkl` and `scaler.pkl` are present in the same directory as `app.py`.
5. Start the Flask application:

   ```bash
   python app.py
   ```

6. Open the following address in your browser:

   ```text
   http://localhost:5000
   ```

### Retrain the model (optional)

The ZIP includes the trained model and scaler, so retraining is not required to run the application. To generate a new model and scaler using the training script, run:

```bash
python model_train.py
```

This script generates synthetic training data, trains a Random Forest Regressor, evaluates it, and saves `aqi_model.pkl`, `scaler.pkl`, `sample_training_data.csv`, `feature_importance.csv`, and `model_summary.txt`.

## Input Parameters

The prediction API expects the following eight numeric fields. Values must be non-negative.

| Parameter | Description | Unit used by the project |
|---|---|---|
| `pm25` | Fine particulate matter (PM2.5) | µg/m³ |
| `pm10` | Particulate matter (PM10) | µg/m³ |
| `no2` | Nitrogen dioxide | ppb |
| `so2` | Sulfur dioxide | ppb |
| `co` | Carbon monoxide | ppm |
| `o3` | Ozone | ppb |
| `temperature` | Temperature | °C |
| `humidity` | Relative humidity | % |

## API Endpoints

The Flask backend runs on `http://localhost:5000`.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Serves the main application page. |
| `POST` | `/api/predict` | Predicts AQI from the submitted JSON input. |
| `GET` | `/api/sample-data` | Returns predefined sample input datasets. |
| `GET` | `/api/health` | Returns application and model-loading status. |

### Example prediction request

```bash
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{
    "pm25": 25.4,
    "pm10": 45.8,
    "no2": 35.6,
    "so2": 8.2,
    "co": 1.2,
    "o3": 85.3,
    "temperature": 28.1,
    "humidity": 68.5
  }'
```

A successful response contains the predicted `aqi`, its `category`, a display `color`, and the input values used for the prediction. The API returns an error response if a required field is missing or contains a non-numeric or negative value.

## Model Training and Evaluation

The training script:

1. Generates 5,000 synthetic air-quality records.
2. Calculates target AQI values using simplified pollutant breakpoint calculations.
3. Splits the data into training and testing sets (80% training and 20% testing).
4. Scales the input features using `StandardScaler`.
5. Trains a `RandomForestRegressor` with 100 estimators and a maximum depth of 15.
6. Evaluates the model using R², Mean Squared Error (MSE), and Root Mean Squared Error (RMSE).
7. Saves the trained model, scaler, sample data, feature importance, and evaluation summary.

### Reported model results

The included `model_summary.txt` reports the following results for the saved model:

| Metric | Result |
|---|---:|
| R² score | 0.9851 |
| Mean Squared Error (MSE) | 37.50 |
| Root Mean Squared Error (RMSE) | 6.12 |

The feature-importance file ranks CO, O3, PM2.5, and NO2 as the most influential features for this trained model.

## AQI Categories

The application maps predicted AQI values to these categories:

| AQI range | Category |
|---:|---|
| 0–50 | Good |
| 51–100 | Moderate |
| 101–150 | Unhealthy for Sensitive Groups |
| 151–200 | Unhealthy |
| 201–300 | Very Unhealthy |
| Above 300 | Hazardous |

## Important Notes and Limitations

- **Synthetic training data:** The training script generates synthetic records rather than loading a real-world monitoring dataset. The reported evaluation metrics therefore measure performance on a synthetic dataset and should not be interpreted as proof of accuracy against actual environmental measurements.
- **Simplified AQI calculation:** The target AQI values are generated using simplified pollutant calculations. This project is intended for learning and demonstration, not official environmental reporting or health decisions.
- **Model files:** Keep `aqi_model.pkl` and `scaler.pkl` together with `app.py`. If either file is missing, run `python model_train.py` before relying on predictions.
- **Prediction log:** The application appends each successful prediction to `aqi_prediction_log.csv` in its working directory.
- **Local frontend API:** The JavaScript frontend is configured to call `http://localhost:5000/api`; this is suitable for local execution and may need adjustment when deploying elsewhere.
- **Development server:** Flask is started with debug mode enabled in the current code. Do not use this development configuration as-is for public production deployment.

## Future Improvements

- Train and validate the model using reliable real-world air-quality datasets.
- Add location-based or live air-quality data integration.
- Improve pollutant-specific AQI calculations and validation.
- Add automated tests and production deployment configuration.

## License

No license file is included in the supplied project. Add a license if you intend to distribute or reuse the project publicly.

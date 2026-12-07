# 🌾 AgriPredict — Crop Yield Prediction System

AgriPredict is a web-based crop yield forecasting application designed to help users explore agricultural yield predictions using historical crop data and machine learning techniques. The project combines a simple web interface with a FastAPI backend to provide an accessible way to interact with crop yield forecasts.

## 📌 Project Overview

Agricultural yield forecasting can help users understand historical production patterns and estimate potential crop yields. AgriPredict aims to make this process easier through a web-based interface and data-driven forecasting methods.

The project includes a frontend built with HTML, CSS, and JavaScript, together with a Python FastAPI backend that serves the application and its forecasting functionality.

## ✨ Features

- **Crop Yield Forecasting:** Explore crop yield predictions through the website.
- **Web-Based Interface:** Access the application through a browser without installing a local desktop application.
- **FastAPI Backend:** Provides HTTP endpoints for the application.
- **Historical Data Analysis:** Uses agricultural data to support forecasting.
- **Multiple Forecasting Approaches:** Includes baseline forecasting methods and experimental machine learning models.
- **Vercel Deployment:** Supports deployment through a GitHub repository and Vercel configuration.

## 🧠 Machine Learning and Forecasting

The project explores several approaches to crop yield forecasting.

### Baseline Forecasting Methods

- **Last Observed Yield:** Uses the most recent available yield as the forecast.
- **Three-Year Mean:** Calculates the average yield over the three most recent available years.
- **Five-Year Mean:** Calculates the average yield over the five most recent available years.
- **Linear Trend:** Fits a linear regression model to historical year and yield observations to estimate future yield.

### Experimental Machine Learning Models

The research workflow also compares:

- **Multiple Linear Regression:** Learns relationships between multiple input features and crop yield.
- **Decision Tree Regressor:** Learns decision rules from historical data.
- **Random Forest Regressor:** Combines predictions from multiple decision trees.

The experimental models can be evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the coefficient of determination (R²).

**Note:** The experimental model comparison is separate from the main forecasting workflow. The presence of these models in the research code does not necessarily mean all of them are used by the deployed website.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend and forecasting logic |
| FastAPI | Backend web framework and HTTP endpoints |
| Uvicorn | ASGI server for running FastAPI |
| HTML | Webpage structure |
| CSS | Website styling |
| JavaScript | Frontend interactions |
| Pandas and NumPy | Data processing and numerical operations |
| Scikit-learn | Machine learning and evaluation |
| Vercel | Cloud deployment and hosting |
| GitHub | Source code repository and version control |

## 📂 Project Structure

```text
AgriPredict/
├── app.py
├── requirements.txt
├── vercel.json
├── README.md
└── public/
    ├── index.html
    ├── style.css
    └── script.js
```

*The structure above illustrates the expected main files. Your actual repository may contain additional files, datasets, or trained model artifacts.*

## 🚀 Deployment Guide

AgriPredict is designed to be deployed using GitHub and Vercel.

### Step 1: Upload the project to GitHub

1. Create a GitHub repository.
2. Upload the **contents of the project folder**, rather than uploading the project as a ZIP file.
3. Ensure that the backend file, `requirements.txt`, `vercel.json`, and `public` folder are included.

### Step 2: Import the repository into Vercel

1. Sign in to [Vercel](https://vercel.com/).
2. Import your AgriPredict GitHub repository.
3. Select FastAPI as the framework if prompted.
4. Set the repository root as the project root directory.
5. Review the deployment settings and deploy.

### Step 3: Verify the deployment

After deployment, open the generated Vercel URL.

Check the health endpoint:

```text
https://YOUR-DEPLOYMENT-URL/api/health
```

Replace `YOUR-DEPLOYMENT-URL` with your actual deployment domain.

The health endpoint should return a JSON response indicating the application's status and version.

Finally, open the homepage and submit a prediction to verify that the forecasting functionality works correctly.

## 📦 Dependencies

Python dependencies are listed in `requirements.txt`.

Vercel uses this file to install the packages required by the Python application during deployment. The pinned versions help maintain consistency with the intended Python environment.

Cloud compatibility, dependency installation, and trained-model loading should be verified using the Vercel deployment logs.

## 🔌 API Information

The FastAPI backend exposes HTTP endpoints used by the application.

### Health Check

**Endpoint:** `GET /api/health`

This endpoint provides application status information, including the version and operating mode.

Example response:

```json
{
  "status": "ready",
  "version": "3.4",
  "mode": "precomputed district forecasts"
}
```

The health endpoint confirms that the application is responding. It does not, by itself, verify that model inference or every prediction workflow is functioning correctly.

## 📊 Evaluation Metrics

The research workflow uses the following metrics to evaluate forecasting performance:

- **MAE:** Measures the average absolute difference between predicted and actual yields.
- **RMSE:** Measures prediction error while penalizing larger errors more heavily.
- **R²:** Measures how well predictions explain variation in actual yields.

These metrics support comparisons between candidate forecasting methods.

## ⚠️ Deployment Notes

- The frontend uses plain HTML, CSS, and JavaScript.
- FastAPI serves the frontend and provides backend endpoints.
- The project configuration includes the `public` directory in the deployed function bundle.
- The successful cloud build and loading of trained model artifacts must be verified in Vercel logs.
- PBS data is supplementary to the application's forecasting functionality.

## 🎯 Project Objective

The objective of AgriPredict is to make agricultural yield forecasting more accessible through a browser-based application, historical data analysis, and comparisons of forecasting techniques.

The project also provides an opportunity to study how data preprocessing, regression, decision trees, random forests, evaluation metrics, and backend API development contribute to a machine learning application.

---

**Project:** AgriPredict — Crop Yield Prediction System  
**Backend:** FastAPI  
**Frontend:** HTML, CSS, JavaScript  
**Deployment:** Vercel  
**Repository:** GitHub

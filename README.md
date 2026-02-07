🌾 Smart Crop Recommendation System

An intelligent Machine Learning–based Crop Recommendation System that predicts the most suitable crop for cultivation based on soil nutrients and environmental conditions.
The system uses supervised learning and unsupervised learning techniques for prediction, classification, clustering, and data analysis.

📌 Project Overview

This project builds a smart agriculture decision-support system that:

Analyzes soil and climate data

Performs exploratory data analysis (EDA)

Applies feature scaling and encoding

Trains multiple machine learning models

Predicts the optimal crop type

Performs clustering for unsupervised analysis

Visualizes data distributions and relationships

The goal is to help farmers, researchers, and agricultural systems make data-driven crop selection decisions.

🌱 Dataset Features

The dataset contains environmental and soil parameters:

Feature	Description
N	Nitrogen content in soil
P	Phosphorus content in soil
K	Potassium content in soil
temperature	Temperature (°C)
humidity	Humidity (%)
ph	Soil pH value
rainfall	Rainfall (mm)
label	Crop type (target variable)

📦 Total Samples: 2200
🌾 Crop Classes: 22 crops
⚖️ Balanced Dataset: 100 samples per crop

🧠 Machine Learning Pipeline
🔹 Data Processing

Missing value handling

Statistical analysis

Data visualization

Feature scaling using StandardScaler

Label encoding for target variable

🔹 Exploratory Data Analysis (EDA)

Distribution plots

Box plots

Correlation heatmap

Pair plots

Feature relationship analysis

🔹 Supervised Learning Models

Logistic Regression

Random Forest Classifier

🔹 Unsupervised Learning

K-Means Clustering

PCA (Principal Component Analysis) for visualization

Elbow method for optimal cluster selection

🤖 Models Performance
🔵 Logistic Regression

Accuracy: 96%

Strong multi-class classification performance

🟢 Random Forest Classifier

Accuracy: 99%

High precision, recall, and F1-score

Excellent generalization performance

📊 Visual Analytics

The project includes:

Crop distribution visualization

Feature histograms

Box plots

Correlation heatmaps

Pair plots

PCA cluster visualization

Elbow method graph

Confusion matrix

Classification reports

🔍 Prediction Example
new_data = [[120, 42, 43, 20.879744, 82.002744, 6.502985, 202.935536]]
prediction = model.predict(new_data)
predicted_label = label_encoder.inverse_transform(prediction)


Output:

Predicted Label: apple

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

🚀 How to Run
1️⃣ Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

2️⃣ Run the notebook
jupyter notebook


Open crop_prediction.ipynb

📈 System Capabilities

✅ Crop recommendation
✅ Multi-class classification
✅ Feature engineering
✅ Model evaluation
✅ Unsupervised clustering
✅ Data visualization
✅ AI-driven agriculture support
✅ Decision-support system

🌍 Real-World Applications

Smart farming systems

Precision agriculture

Agricultural IoT platforms

Climate-smart agriculture

AI-powered farming solutions

Government agricultural planning

Smart irrigation systems

Crop yield optimization

🔮 Future Improvements

Deep learning integration

Real-time IoT sensor integration

Mobile application deployment

Web platform (Flask/FastAPI)

Satellite data integration

Weather API integration

Soil sensor automation

Explainable AI (XAI)

Cloud deployment (AWS/GCP)

👩‍💻 Author

Shereen Alaa
Machine Learning Engineer

GitHub: https://github.com/shreenalaa

LinkedIn: https://www.linkedin.com/in/shreen-alaa/

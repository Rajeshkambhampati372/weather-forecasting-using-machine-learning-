# weather-forecasting-using-machine-learning
This project implements a complete machine learning pipeline to classify daily weather conditions using the Seattle Weather Dataset (2012–2015).
The system predicts one of five weather categories:

• ☔ Drizzle
• 🌫️ Fog
• 🌧️ Rain
• ❄️ Snow
• ☀️ Sun


The project demonstrates how feature engineering, class balancing, and ensemble learning can significantly improve forecasting accuracy.

---

📂 Dataset

Source: Seattle Weather Dataset
Records: 1,461 daily entries
Features include:

• Precipitation
• Max/Min Temperature
• Wind Speed
• Weather Label (target)


“The dataset includes meteorological features such as precipitation, maximum and minimum temperature, and wind speed…”

Class imbalance:
Rain (641), Sun (640), Fog (101), Drizzle (53), Snow (26)

---

🧠 Models Implemented

The following machine learning models were trained and evaluated:

Model	Accuracy	Weighted F1	ROC-AUC	
Random Forest	85.84%	0.8478	0.9561	
Gradient Boosting	85.84%	0.8420	0.9537	
Extra Trees	79.91%	0.7826	0.9257	
SVM (RBF)	69.86%	0.7330	0.8820	
Random Forest (Tuned)	87.21%	0.8644	0.9554	


Ensemble models performed best, especially Random Forest and Gradient Boosting.

---

🛠️ Feature Engineering

The project includes extensive feature engineering:

Temporal Features

• Month
• Day of Year
• Season


Cyclical Encoding

• sin/cos encoding for month & day


Lag Features

• 1‑day and 3‑day lag for precipitation, temperature, wind


Rolling Statistics

• 7‑day rolling mean
• 7‑day rolling standard deviation


Scaling & Balancing

• StandardScaler (fit only on training data)
• SMOTE applied only to training set


---

🧪 Training & Evaluation

• Train/Validation/Test split: 70/15/15 (stratified)
• Metrics used:• Accuracy
• Precision, Recall
• Weighted F1-score
• ROC-AUC
• Confusion Matrix

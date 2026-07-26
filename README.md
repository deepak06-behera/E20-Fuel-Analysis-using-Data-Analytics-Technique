🚗 E20 Fuel Performance Analytics & Machine Learning Dashboard

Impact Analysis of E20 Petrol on Vehicle Performance using Python, Machine Learning, and Power BI

📌 Project Overview

The E20 Fuel Performance Analytics Dashboard is an end-to-end data analytics and machine learning project designed to analyze the impact of E20 petrol on vehicle performance. The project combines Python for data preprocessing and predictive modeling with Power BI for interactive business intelligence dashboards.

The analysis focuses on vehicle mileage before and after E20 adoption, fuel efficiency, wear & tear, vehicle demographics, and predictive analytics using regression models.

The project is divided into four interactive dashboards:

📊 Executive Dashboard
🚗 Vehicle Analysis Dashboard
⛽ Fuel Performance Dashboard
🤖 Machine Learning Prediction Dashboard
🎯 Project Objectives
Analyze the impact of E20 petrol on vehicle mileage.
Compare mileage before and after E20 adoption.
Identify vehicle categories most affected by E20 fuel.
Study wear & tear patterns across vehicle types.
Build predictive models to estimate post-E20 mileage.
Develop interactive dashboards for business decision-making.
📂 Dataset

The project uses a synthetic dataset containing 1,200 vehicle records with attributes related to vehicle characteristics, fuel performance, and E20 compatibility.

Dataset Features
Feature	Description
Vehicle ID	Unique vehicle identifier
Vehicle Type	Car / Two-Wheeler
Vehicle Age	Vehicle age in years
Manufacture Year	Manufacturing year
Owner Gender	Male / Female
City Tier	Tier-1, Tier-2, Tier-3
Mileage Before E20	Baseline fuel efficiency (km/l)
Mileage After E20	Simulated mileage after E20 adoption
Mileage Loss %	Percentage mileage reduction
Wear & Tear Report	Vehicle wear status
Performance Rating	Excellent / Good / Average
Risk Level	Low / Medium / High
E20 Compatible	Yes / No
🛠 Technologies Used
Programming
Python 3
Jupyter Notebook
Libraries
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Machine Learning
Linear Regression
Decision Tree Regressor
Random Forest Regressor
Business Intelligence
Microsoft Power BI
DAX
Data Processing
CSV
Excel
📊 Dashboard Pages
1️⃣ Executive Dashboard

Provides an overall summary of vehicle performance.

KPIs
Total Vehicles
Average Mileage Before E20
Average Mileage After E20
Average Mileage Loss
Wear & Tear Reports
E20 Compatible Vehicles
Visualizations
Vehicle Type Distribution
Vehicle Age Group Analysis
Key Findings
Business Recommendations
2️⃣ Vehicle Analysis Dashboard

Analyzes vehicle demographics and characteristics.

KPIs
Total Vehicles
Vehicle Types
Cities Covered
Average Vehicle Age
Visualizations
Vehicle Type Distribution
Owner Gender Distribution
City Tier Analysis
Manufacture Year Trend
Vehicle Age vs Average Mileage
3️⃣ Fuel Performance Dashboard

Focuses on the impact of E20 fuel.

KPIs
Average Mileage Before E20
Average Mileage After E20
Average Mileage Loss
Wear & Tear Reports
Visualizations
Mileage Before vs After
Mileage Loss Category
Risk Level Analysis
Performance Rating Distribution
Fuel Efficiency Comparison
4️⃣ Machine Learning Prediction Dashboard

Evaluates predictive models and visualizes prediction performance.

KPIs
Total Predictions
Best R² Score
Lowest RMSE
Lowest MAE
Visualizations
Actual vs Predicted Scatter Plot
R² Score Comparison
RMSE Comparison
MAE Comparison
Model Insights
Recommendations
🤖 Machine Learning Workflow
Data Cleaning
Feature Engineering
Train-Test Split
Model Training
Model Evaluation
Prediction
Dashboard Visualization
Models Evaluated
Linear Regression
Decision Tree
Random Forest
Evaluation Metrics
R² Score
RMSE
MAE
📈 Key Insights
Analysed 1,200 vehicle records to assess the impact of E20 petrol.
Average mileage decreased after E20 adoption.
Two-wheelers represent a significant portion of the dataset.
Vehicles aged 4–10 years were the most common.
Wear & tear reports increased for older vehicles.
Machine learning models successfully predicted post-E20 mileage.
Linear Regression achieved the best evaluation metrics in the final comparison (based on this project's results).
💡 Business Recommendations
Promote E20 fuel for compatible vehicles.
Monitor vehicles older than 10 years more frequently.
Conduct periodic servicing to reduce wear.
Track mileage after E20 adoption.
Use predictive analytics to support maintenance planning.
Retrain the predictive model periodically with updated vehicle data.
📸 Dashboard Screenshots

Create a folder named Screenshots and add images like this:

Screenshots/
│
├── Executive_Dashboard.png
├── Vehicle_Analysis.png
├── Fuel_Performance.png
└── ML_Prediction.png

Then include them in your README:

## Executive Dashboard

![Executive Dashboard](Screenshots/Executive_Dashboard.png)

---

## Vehicle Analysis Dashboard

![Vehicle Analysis](Screenshots/Vehicle_Analysis.png)

---

## Fuel Performance Dashboard

![Fuel Performance](Screenshots/Fuel_Performance.png)

---

## Machine Learning Dashboard

![Machine Learning Dashboard](Screenshots/ML_Prediction.png)
📁 Project Structure
E20-Fuel-Performance-Analytics/
│
├── Dataset/
│   ├── Cleaned_E20_Synthetic_Dataset.csv
│   ├── Model_Results.csv
│   └── Prediction_Results.csv
│
├── Notebook/
│   └── E20_Fuel_Analytics.ipynb
│
├── PowerBI/
│   └── E20_Fuel_Analytics.pbix
│
├── Screenshots/
│   ├── Executive_Dashboard.png
│   ├── Vehicle_Analysis.png
│   ├── Fuel_Performance.png
│   └── ML_Prediction.png
│
├── README.md
└── requirements.txt
⚙️ How to Run the Project
1. Clone the repository
git clone https://github.com/yourusername/E20-Fuel-Performance-Analytics.git
2. Install dependencies
pip install -r requirements.txt
3. Run the Jupyter Notebook
jupyter notebook

Open:

E20_Fuel_Analytics.ipynb

Run all cells to:

Clean the data
Train machine learning models
Generate prediction outputs
Export Model_Results.csv and Prediction_Results.csv
4. Open Power BI

Open:

E20_Fuel_Analytics.pbix

Refresh the data if prompted.

📦 Required Python Packages
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
🚀 Future Enhancements
Integrate real-time vehicle telemetry data.
Add predictive maintenance alerts.
Deploy the machine learning model as a REST API.
Publish dashboards to the Power BI Service.
Extend analysis with additional fuel types and vehicle categories.
👨‍💻 Author

Deepak Behera

B.Tech – Computer Science & Engineering

Skills: Python • Power BI • SQL • Machine Learning • Data Analytics • DAX

⭐ If you find this project useful

If you like this project, consider giving it a ⭐ on GitHub.

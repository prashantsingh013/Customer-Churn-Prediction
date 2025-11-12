This project is a machine learning web application that predicts whether a customer is likely to churn (leave a service) based on various features such as demographics, service usage, and account information.
It provides an easy-to-use interactive dashboard for real-time churn prediction.

🚀 Features

✅ Interactive Web Interface – Built using Streamlit for simplicity and speed.

🧠 Machine Learning Model – Uses Logistic Regression / Random Forest / XGBoost (depending on configuration).

📂 CSV Upload Support – Users can upload customer data to get instant predictions.

📊 Data Visualization – Displays customer insights through plots and statistics.

📈 Prediction Output – Shows churn probabilities for each record.

🧩 Tech Stack
Category	Tools / Libraries
Programming Language	Python 3.x
Web Framework	Streamlit
Machine Learning	Scikit-learn, Pandas, NumPy
Visualization	Matplotlib, Seaborn
Deployment	Streamlit / GitHub / Localhost
📁 Project Structure
churn_prediction_app/
│
├── app.py                     # Main Streamlit app
├── model.pkl                  # Trained ML model
├── churn_data.csv             # Sample dataset
├── requirements.txt           # Python dependencies
├── utils/                     # Helper functions (data preprocessing, model loading)
├── images/                    # Screenshots / visualizations
└── README.md                  # Project documentation

⚙️ Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/your-username/churn_prediction_app.git
cd churn_prediction_app

2️⃣ Install dependencies
pip install -r requirements.txt

3️⃣ Run the Streamlit app
streamlit run app.py

4️⃣ Open in browser

Visit 👉 http://localhost:8501

🧠 Model Details

The model is trained using labeled churn data.
Common algorithms tested:

Logistic Regression

Random Forest

XGBoost

Performance Metrics:

Accuracy: ~85%

Precision, Recall, and F1-score evaluated on test data.

📊 Example Prediction Flow

Launch the app.

Upload a CSV file (customer data).

The model preprocesses input features.

Predictions and churn probabilities are displayed.

View visual analytics of churn patterns.

🧮 Sample Input Format
customer_id	age	tenure	monthly_charges	total_charges	contract_type	internet_service	churn
12345	35	24	70.5	1692	Month-to-month	Fiber optic	No
📸 Screenshots

Add screenshots of your app interface here (optional):

images/
 ├── home_page.png
 ├── prediction_result.png
 └── upload_section.png

👨‍💻 Author

Prashant Singh
🎓 Computer Science and Engineering, Lovely Professional University
🔗 LinkedIn

🏗️ Future Enhancements

Add feature importance visualization

Integrate a database for storing user results

Deploy on Streamlit Cloud / AWS / Render

📜 License

This project is licensed under the MIT License — feel free to use, modify, and distribute.

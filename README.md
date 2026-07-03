<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=FF4B4B&height=220&section=header&text=Fake%20News%20Detection&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Machine%20Learning%20|%20NLP%20|%20TF-IDF%20|%20Logistic%20Regression&descAlignY=58&descColor=ffffff&descSize=18"/>

# 📰 Fake News Detection using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-FF6F00?style=for-the-badge)
![NLP](https://img.shields.io/badge/NLP-00C853?style=for-the-badge)

### 🚀 Detect Fake and Real News Articles using Natural Language Processing

</div>

---

# 📖 Project Overview

Fake News Detection is a Machine Learning application that automatically classifies news articles as **Fake** or **Real** using Natural Language Processing techniques.

The project preprocesses textual news data, converts it into numerical features using **TF-IDF Vectorization**, trains a **Logistic Regression** classifier, and saves the trained model using **Joblib** for future predictions.

---

# 🎯 Objective

Develop a reliable text classification model capable of identifying fake news articles from real news articles.

---

# 📂 Project Structure

```text
Fake_News_Detection/
│
├── FakeRealNews.ipynb      # Model Training Notebook
├── FakeReal_Pred.ipynb     # Prediction Notebook
├── FakeNews.csv            # Dataset
├── fake_news_model.pkl     # Saved Model
├── README.md
└── requirements.txt
```

---

# 📊 Dataset

The dataset contains news articles labeled as:

- ✅ Real News
- ❌ Fake News

Each record consists of textual content used for binary classification.

---

# ⚙️ Machine Learning Workflow

```text
Dataset
   │
   ▼
Data Cleaning
   │
   ▼
Text Preprocessing
   │
   ▼
Train-Test Split
   │
   ▼
TF-IDF Vectorization
   │
   ▼
Logistic Regression
   │
   ▼
Model Evaluation
   │
   ▼
Save Model (.pkl)
   │
   ▼
Predict Fake / Real News
```

---

# 🧠 Technologies Used

- Python
- Pandas
- Scikit-learn
- Joblib
- Jupyter Notebook

---

# 🤖 Machine Learning Model

### Algorithm

- Logistic Regression

### Feature Extraction

- TF-IDF Vectorizer

### Model Pipeline

- Text Vectorization
- Logistic Regression Classifier

---

# 📝 Text Preprocessing

The project includes:

- Text Cleaning
- Feature Extraction
- TF-IDF Vectorization
- Numerical Representation of Text

---

# 📈 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

---

# 📊 Results

## Model Performance

<p align="center">
<img src="classification.png" width="900">
</p>

---

## Prediction Output

<p align="center">
<img src="output.png" width="900">
</p>

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/SachinDevarajan/Fake_News_Detection.git
```

Move into the project

```bash
cd Fake_News_Detection
```

Install dependencies

```bash
pip install pandas scikit-learn joblib notebook
```

---

# ▶️ Run the Project

Train the model

```bash
jupyter notebook FakeRealNews.ipynb
```

Run predictions

```bash
jupyter notebook FakeReal_Pred.ipynb
```

---

# ✨ Features

- ✅ Fake News Detection
- ✅ NLP-based Text Classification
- ✅ TF-IDF Feature Extraction
- ✅ Logistic Regression Model
- ✅ Saved Model using Joblib
- ✅ Predict Custom News Articles
- ✅ Easy to Extend

---

# 🛠 Skills Demonstrated

- Machine Learning
- Natural Language Processing
- Binary Classification
- Text Analytics
- Feature Engineering
- TF-IDF
- Logistic Regression
- Model Evaluation
- Python
- Scikit-learn
- Pandas

---

# 🔮 Future Improvements

- Hyperparameter Tuning
- Compare with Naive Bayes and SVM
- Deep Learning (LSTM/Bi-LSTM)
- BERT-based Fake News Detection
- Streamlit Web App
- Flask API Deployment
- Docker Support

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# 👨‍💻 Author

## Sachin Devarajan

**Data Analyst | Machine Learning Enthusiast**

- 📊 Passionate about Data Analytics, Machine Learning, and NLP
- 🤖 Building practical AI-powered solutions
- 🌱 Continuously learning advanced Machine Learning and Data Engineering

---

<div align="center">

## ⭐ If you found this project useful, please give it a Star!

**"Combating misinformation with Machine Learning and Natural Language Processing."**

<img src="https://capsule-render.vercel.app/api?type=waving&color=FF4B4B&height=120&section=footer"/>

</div>

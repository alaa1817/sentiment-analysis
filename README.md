# sentiment-analysis
# 🎬 Movie Review Sentiment Analyzer

A machine learning web app that analyzes movie reviews and predicts sentiment (positive/negative) with AI-powered explanations.

## 🌐 Live Demo
[sentiment-analysis8.streamlit.app](https://sentiment-analysis8.streamlit.app)

## 📌 Overview
This project combines traditional Machine Learning with Large Language Models to not only predict sentiment but also **explain why** a review is positive or negative.

## ⚙️ How It Works
1. User enters a movie review
2. Text is cleaned and vectorized using **TF-IDF**
3. **Logistic Regression** model predicts sentiment with confidence score
4. **Llama-3.1** (via Groq API) generates a natural language explanation

## 📊 Model Performance
| Model | Accuracy |
|-------|----------|
| Logistic Regression + TF-IDF | 89.42% |
| Bidirectional LSTM | 88.07% |

## 🛠️ Tech Stack
- **Data:** IMDB Dataset (50,000 reviews)
- **NLP:** NLTK, TF-IDF, Text Cleaning
- **ML:** Scikit-learn, Logistic Regression
- **Deep Learning:** TensorFlow, Bidirectional LSTM
- **LLM:** Groq API, Llama-3.1
- **Deployment:** Streamlit Cloud

## 📁 Project Structure
```
├── app.py               # Streamlit web app
├── tfidf.pkl            # Trained TF-IDF vectorizer
├── model.pkl            # Trained ML model
├── requirements.txt     # Dependencies
└── README.md
```
## 🚀 Run Locally
```bash
git clone https://github.com/alaa1817/sentiment-analysis
cd sentiment-analysis
pip install -r requirements.txt
streamlit run app.py
```

## 📬 Contact
**Alaa Ibrahim** — [LinkedIn](https://linkedin.com/in/alaa-jadallah-484a4a2a8) | [GitHub](https://github.com/alaa1817)

# SMS Spam Detection System

A Machine Learning-powered web application that classifies SMS/Email messages as **Spam** or **Not Spam** using Natural Language Processing (NLP) techniques.

## Live Demo
https://spam-detection-system-m2ea2vhqisceh9edfhacef.streamlit.app/

## Features

* 🔍 Text preprocessing (tokenization, stopword removal, stemming)
* 📊 TF-IDF vectorization
* 🤖 Machine Learning model prediction
* 🌐 Interactive UI built with Streamlit
* ⚡ Fast and lightweight inference

## Tech Stack

* Programming Language: Python
* Libraries: Scikit-learn, NLTK, NumPy, Pandas
* Frontend: Streamlit
* Model: Machine Learning (Naive Bayes / classification model)

## Project Structure

sms-spam-detector/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
├── requirements.txt
├── README.md
│
└── training/
    └── sms_spam_prediction.ipynb

## Installation & Setup

### 1️.Clone the repository

```bash
git clone https://github.com/your-username/sms-spam-detector.git
cd sms-spam-detector
```

### 2️.Create virtual environment (recommended)

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```
### 3️.Install dependencies

```bash
pip install -r requirements.txt
```

### 4️.Run the application

```bash
streamlit run app.py
```

## Model Training

The model was trained using NLP techniques including:

* Tokenization
* Stopword Removal
* Stemming
* TF-IDF Vectorization
* Machine Learning Classification

👉 Training notebook available in the `training/` directory.


## 📊 Output

* Spam Detected
* Safe Message

## Future Enhancements

* 📈 Display prediction confidence score
* 🌍 Deploy on Streamlit Cloud / Render
* 📩 Email integration for real-time filtering
* 🎨 Improved UI/UX

## Author

**Prachi Munjewar**

## Acknowledgements

* Scikit-learn Documentation
* NLTK Library
* Streamlit Framework

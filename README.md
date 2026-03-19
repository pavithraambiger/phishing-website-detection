# Phishing Website Detection System

A machine learning project that detects malicious/phishing URLs using Natural Language Processing (NLP) techniques. Built with Python and deployed as a Flask web application.

---

## About the Project

Phishing websites trick users into revealing sensitive information by mimicking legitimate sites. This project builds a text-based classifier that analyzes a URL and predicts whether it is **legitimate** or **phishing** in real time.

---

## Tech Stack

- **Language:** Python
- **NLP:** NLTK, CountVectorizer, Tokenization, Stemming
- **ML Models:** Logistic Regression, Multinomial Naive Bayes
- **Deployment:** Flask
- **Dataset:** phishing_site_urls.csv (550,000+ URLs)

---

## How It Works

1. URLs are preprocessed using tokenization and stemming
2. Text is converted to numerical features using CountVectorizer
3. Two models are trained and compared — Logistic Regression vs Multinomial Naive Bayes
4. The best model is saved and served via a Flask web app
5. User enters a URL → model predicts Phishing or Legitimate instantly

---

## Project Structure

```
Phishing-Website-Detection-System/
│
├── Phishing website detection system.ipynb   ← Model training notebook
├── word2vec.ipynb                            ← Word2Vec exploration
├── app.py                                   ← Flask web application
├── phishing.pkl                             ← Saved LR model
├── phishing_mnb.pkl                         ← Saved Naive Bayes model
├── vectorizer.pkl                           ← Saved CountVectorizer
├── requirements.txt                         ← Dependencies
├── Dataset/
│   └── phishing_site_urls.csv               ← Dataset
└── templates/
    └── index.html                           ← Web UI
```

---

## Steps to Run

**Step 1 — Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 2 — Run the notebook**
Open `Phishing website detection system.ipynb` and run all cells to train and save the models.

**Step 3 — Start Flask app**
```bash
python app.py
```

**Step 4 — Open browser**
Go to: `http://127.0.0.1:5000`

Enter any URL and get an instant prediction.

---

## Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression | ~96% |
| Multinomial Naive Bayes | ~94% |

---

## Skills Demonstrated

- Natural Language Processing (NLP)
- Text preprocessing and feature extraction
- Binary classification
- Model comparison and selection
- Flask web deployment

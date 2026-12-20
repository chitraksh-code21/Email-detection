# 📧 Spam Email Detection
 
A machine learning web application that classifies email messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing and a Multinomial Naive Bayes classifier, deployed with an interactive Streamlit interface.

 
## 📌 Overview
 
This project builds a text classification pipeline that analyzes the content of an email message and predicts whether it is spam or legitimate (ham). It uses **TF-IDF vectorization** to convert raw email text into numerical features, and a **Multinomial Naive Bayes** model to perform the classification. The trained model and vectorizer are serialized with `pickle` and served through a simple, user-friendly Streamlit web app.
 
## ✨ Features
 
- Real-time classification of email text as Spam or Ham
- Confidence score displayed alongside each prediction
- Clean, minimal Streamlit UI
- Pre-trained model included — no training required to run the app
- Jupyter notebook included for exploring the full data preprocessing, training, and evaluation workflow
## 🛠️ Tech Stack
 
| Component            | Technology            |
|-----------------------|------------------------|
| Language              | Python                 |
| ML Algorithm          | Multinomial Naive Bayes |
| Feature Extraction    | TF-IDF Vectorizer      |
| Web Framework         | Streamlit              |
| Libraries             | scikit-learn, pandas, numpy, nltk |
 

 
nts.txt
```
 
 
## 💡 Usage
 
1. Launch the app using the command above.
2. Paste or type an email message into the text box.
3. Click **🔍 Predict**.
4. The app will display whether the message is **Spam** or **Not Spam**, along with a confidence score.
## 🧠 Model Details
 
- **Preprocessing:** Text cleaning and vectorization using TF-IDF
- **Algorithm:** Multinomial Naive Bayes, well-suited for text classification tasks with discrete features such as word counts
- **Training data:** `spam.csv`, a labeled dataset of spam and ham messages
- **Artifacts:** The trained model (`model.pkl`) and vectorizer (`vectorizer.pkl`) are saved and loaded directly by the app for inference
 
 
**Anushka Chand**
[GitHub Profile](https://github.com/Anushkachand)
 
---
 
⭐ If you find this project useful, consider giving it a star on GitHub!

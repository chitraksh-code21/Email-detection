# 📧 Spam Email Detection
 
A machine learning web application that classifies email messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing and a Multinomial Naive Bayes classifier, deployed with an interactive Streamlit interface.
 
🔗 **Live Demo:** (https://anushkachand-spam-email-detection-app-ynidae.streamlit.app)
 
---
 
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
 
## 📂 Project Structure
 
```
Spam_Email_Detection/
├── app.py                          # Streamlit web application
├── Spam_Email_Dectection (1).ipynb # Notebook: data prep, training & evaluation
├── model.pkl                       # Trained Naive Bayes model
├── vectorizer.pkl                  # Fitted TF-IDF vectorizer
├── spam.csv                        # Dataset used for training
├── requirements.txt                # Project dependencies
└── README.md                       # Project documentation
```
 
## 🚀 Getting Started
 
### Prerequisites
 
- Python 3.8 or higher
- pip
### Installation
 
1. **Clone the repository**
```bash
   git clone https://github.com/Anushkachand/Spam_Email_Detection.git
   cd Spam_Email_Detection
```
 
2. **Create a virtual environment (recommended)**
```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
```
 
3. **Install dependencies**
```bash
   pip install -r requirements.txt
```
 
### Running the App
 
```bash
streamlit run app.py
```
 https://anushkachand-spam-email-detection-app-ynidae.streamlit.app
 
The app will open automatically in your browser at `http://localhost:8501`.
 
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
To retrain or experiment with the model, open `Spam_Email_Dectection (1).ipynb` in Jupyter Notebook or JupyterLab.
 
## 🤝 Contributing
 
Contributions are welcome! If you'd like to improve this project:
 
1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request
## 📄 License
 
This project currently has no license specified. Feel free to reach out to the repository owner if you intend to reuse or distribute this code.
 
## 👤 Author
 
**Anushka Chand**
[GitHub Profile](https://github.com/Anushkachand)
 
---
 
⭐ If you find this project useful, consider giving it a star on GitHub!

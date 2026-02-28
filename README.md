# PHISHING-WEBSITE-DETECTION
Email Spam Detection is a Machine Learning-based web application that automatically identifies whether an email message is Spam or Not Spam (Ham).  Spam emails are unwanted messages that may contain advertisements, phishing links, or malicious content. Detecting spam helps protect users from fraud, malware, and data theft.
Email Spam Detection System – Project Description
🔹 Introduction

Email Spam Detection is a Machine Learning-based web application that automatically identifies whether an email message is Spam or Not Spam (Ham).

Spam emails are unwanted messages that may contain advertisements, phishing links, or malicious content. Detecting spam helps protect users from fraud, malware, and data theft.

🔹 Objective

The main objective of this project is:

To build a Machine Learning model that classifies emails as Spam or Not Spam.

To develop a web application using Flask for real-time prediction.

To improve email security using Natural Language Processing (NLP).

🔹 Technologies Used

Programming Language: Python

Machine Learning Library: Scikit-learn

NLP Techniques: TF-IDF Vectorization

Backend Framework: Flask

Frontend: HTML, CSS

Model Storage: Pickle

🔹 How the System Works

The user enters email text into the web application.

The system preprocesses the text (cleaning, removing stopwords, etc.).

The text is converted into numerical form using TF-IDF vectorizer.

The trained Machine Learning model predicts:

Spam 🚨

Not Spam ✅

The result is displayed on the webpage.

🔹 Features

Real-time spam detection

Simple and user-friendly interface

Machine learning-based classification

Fast prediction

Can be extended to detect phishing emails

🔹 Applications

Email service providers

Corporate mail security systems

Educational institutions

Personal email protection systems

🔹 Advantages

Reduces unwanted emails

Protects users from cyber threats

Improves inbox management

Saves time

🔹 Future Enhancements

Add login authentication

Connect to a database

Deploy on cloud platform

Convert into mobile application

Use Deep Learning (LSTM, BERT) 
project/
│
├── app.py
├── model.pkl
├── vectorizer.pkl
streamlit_app.py
requirements.txt
streamlit
scikit-learn
pandas
numpy
git clone https://github.com/kjaikaran143/Email-Spam-Detection.git
cd Email-Spam-Detection
pip install -r requirements.txt
streamlit run streamlit_app.py

 Conclusion

The Email Spam Detection System successfully demonstrates how Machine Learning and Natural Language Processing can be used to automatically classify emails. The system improves email security and provides a practical real-world application of data science.

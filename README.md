# RNN-Based Sentiment Analysis

## 📌 Project Overview

This project implements a Recurrent Neural Network (RNN) using PyTorch to perform sentiment analysis on customer reviews. The model classifies text reviews into two categories: **Positive** and **Negative**.

Natural Language Processing (NLP) techniques are used to clean and preprocess text data before training the RNN model.

## 🎯 Objectives

- Analyze customer reviews using NLP techniques.
- Perform text preprocessing and cleaning.
- Remove punctuation and stopwords.
- Apply stemming using Porter Stemmer.
- Convert text into numerical representations.
- Build and train an RNN model using PyTorch.
- Classify reviews into positive and negative sentiments.

## 🛠️ Technologies Used

- Python
- PyTorch
- NLTK
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 📂 Project Workflow

1. Dataset Loading
2. Data Exploration
3. Text Cleaning
4. Lowercase Conversion
5. Punctuation Removal
6. Stopword Removal
7. Tokenization
8. Stemming
9. Text Vectorization
10. Train-Test Split
11. RNN Model Building
12. Model Training
13. Model Evaluation
14. Sentiment Prediction

## 🧠 Model Architecture

The project uses a Recurrent Neural Network (RNN) implemented with PyTorch.

The model consists of:
- RNN Layer
- Hidden State Representation
- Fully Connected Layer
- Output Layer for Binary Sentiment Classification

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/RNN-Sentiment-Analysis.git
```

Navigate to the project directory:

```bash
cd RNN-Sentiment-Analysis
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the required NLTK resources:

```python
import nltk

nltk.download('punkt')
nltk.download('punkt_tab')
nltk.download('stopwords')
```

## ▶️ How to Run

1. Clone the repository.
2. Install all required dependencies.
3. Open the Jupyter Notebook.
4. Update the dataset path if required.
5. Execute all notebook cells sequentially.
6. Train the RNN model and observe the predictions.

## 📊 Expected Output

The trained model predicts the sentiment of text reviews as:

- Positive
- Negative

## 📁 Repository Structure

```text
RNN-Sentiment-Analysis/
│
├── sentiment_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 Future Improvements

- Experiment with LSTM and GRU architectures.
- Improve model accuracy through hyperparameter tuning.
- Implement real-time sentiment prediction.
- Deploy the model using Streamlit or Flask.

## 👩‍💻 Author

Developed as a Deep Learning project using Python, NLP and PyTorch.

# RNN-Based Sentiment Analysis

## Project Description
This project uses a Recurrent Neural Network (RNN) implemented with PyTorch to classify text reviews into two sentiment categories: Positive and Negative.

## Objectives
- Load and explore a text-review dataset.
- Preprocess text reviews.
- Remove punctuation and stopwords.
- Apply stemming using NLTK's Porter Stemmer.
- Tokenize reviews and prepare data for the RNN.
- Train an RNN model using PyTorch.
- Predict sentiment from text reviews.

## Technologies Used
- Python
- PyTorch
- NLTK
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Project Workflow
1. Dataset loading
2. Text preprocessing
3. Tokenization
4. Stopword removal
5. Stemming
6. Data preparation
7. RNN model building
8. Model training
9. Model evaluation
10. Sentiment prediction

## Requirements
Install the Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Download the required NLTK resources:

```python
import nltk

nltk.download("punkt")
nltk.download("punkt_tab")
nltk.download("stopwords")
```

## How to Run
1. Clone or download this repository.
2. Install the dependencies using the command above.
3. Open the project notebook in Jupyter Notebook or VS Code.
4. Update the dataset path in the notebook to match your local file.
5. Run the notebook cells in order.

## Dataset
Add the dataset source and download instructions here. Do not upload a large or restricted dataset unless its licence permits redistribution.

## Results
The notebook trains an RNN model to predict whether a review expresses Positive or Negative sentiment. Add your actual evaluation metrics (such as accuracy, precision, recall, F1-score, and confusion matrix) after running the model.

## Repository Contents
- `sentiment_analysis.ipynb` — add your completed notebook.
- `requirements.txt` — Python dependencies.
- `.gitignore` — files and folders Git should ignore.
- `README.md` — project overview and instructions.

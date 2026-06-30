# 🛒 Flipkart Reviews Sentiment Analysis using Python

## 📌 Project Overview

Sentiment Analysis is a Natural Language Processing (NLP) task used to determine the sentiment behind textual data. In the context of product reviews, it helps identify whether customer feedback is **Positive**, **Negative**, or **Neutral**.

This project analyzes customer reviews from Flipkart using Python and NLP techniques to classify the sentiment of each review. The analysis helps businesses understand customer satisfaction, product quality, and overall brand perception, enabling data-driven decision-making.

---

## 🎯 Objective

The main objectives of this project are:

- Analyze Flipkart product reviews using NLP techniques.
- Classify customer reviews into Positive, Negative, or Neutral sentiments.
- Perform text preprocessing to improve model performance.
- Visualize sentiment distribution and review insights.
- Understand customer opinions to support business decisions.

---

## 🛠️ Technologies Used

- **Python**
- **Visual Studio Code (VS Code)**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Seaborn**
- **NLTK**
- **Scikit-learn**
- **WordCloud**
- **Regular Expressions (re)**

---

## 📂 Project Structure

```
Flipkart-Reviews-Sentiment-Analysis/
│
├── Dataset/
│   └── flipkart_reviews.csv
│
├── notebooks/
│   └── sentiment_analysis.ipynb
│
├── images/
│   ├── sentiment_distribution.png
│   ├── wordcloud_positive.png
│   └── wordcloud_negative.png
│
├── requirements.txt
├── README.md
└── sentiment_analysis.py
```

---

## 📊 Workflow

1. Import the dataset.
2. Perform data cleaning.
3. Text preprocessing
   - Lowercasing
   - Removing punctuation
   - Removing stopwords
   - Tokenization
   - Lemmatization/Stemming
4. Feature Extraction
5. Train the sentiment classification model.
6. Predict customer sentiment.
7. Visualize results.

---

## 🔍 Text Preprocessing

The following preprocessing techniques were applied:

- Convert text to lowercase
- Remove punctuation
- Remove numbers
- Remove special characters
- Remove stopwords
- Tokenization
- Lemmatization
- Clean whitespace

---

## 📈 Exploratory Data Analysis (EDA)

The project includes:

- Dataset overview
- Missing value analysis
- Sentiment distribution
- Review length analysis
- Word frequency analysis
- Positive and Negative Word Clouds

---

## 🤖 Machine Learning

The sentiment classification process includes:

- Text Vectorization (TF-IDF / CountVectorizer)
- Model Training
- Model Evaluation
- Prediction on new reviews

### Evaluation Metrics

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## 📊 Output

The model predicts whether a Flipkart review is:

- 😊 Positive
- 😐 Neutral
- 😞 Negative

Example:

| Review | Predicted Sentiment |
|---------|---------------------|
| Excellent product and fast delivery. | Positive |
| Average quality, not worth the price. | Neutral |
| Very poor quality and damaged product. | Negative |

---

## 💡 Business Insights

This project helps businesses:

- Understand customer satisfaction.
- Identify product strengths and weaknesses.
- Improve customer experience.
- Monitor brand reputation.
- Support better product and marketing decisions.

---

## 🚀 How to Run the Project

### Clone the repository

```bash
git clone https://github.com/your-username/Flipkart-Reviews-Sentiment-Analysis.git
```

### Navigate to the project folder

```bash
cd Flipkart-Reviews-Sentiment-Analysis
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the project

```bash
python sentiment_analysis.py
```

or

Run the Jupyter Notebook if available.

---

## 📸 Results

The project generates:

- Sentiment Distribution Graph
- Word Clouds
- Classification Report
- Confusion Matrix
- Customer Sentiment Predictions

---

## 📚 Skills Demonstrated

- Natural Language Processing (NLP)
- Text Preprocessing
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Machine Learning
- Sentiment Analysis
- Data Visualization
- Python Programming

---

## 🔮 Future Improvements

- Deep Learning models (LSTM/BERT)
- Real-time sentiment prediction
- Streamlit Web Application
- Deployment using Flask/FastAPI
- Integration with live Flipkart reviews

---

## 👨‍💻 Author

**Harshal Jadhav**

Aspiring Data Analyst | Python | SQL | Machine Learning | NLP

GitHub: https://github.com/sj5563405-cmyk


LinkedIn: https://linkedin.com/in/harshal-jadhav-6b2a73310/

---

## ⭐ If you found this project helpful, don't forget to give it a Star!

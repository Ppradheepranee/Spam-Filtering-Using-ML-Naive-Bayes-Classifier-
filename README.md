# Spam-Filtering-Using-ML-Naive-Bayes-Classifier

Spam Filtering Using Naive Bayes Classifier

Project Overview
This project implements a Naive Bayes Classifier for spam filtering to predict whether an email message should be categorized as spam or ham (legitimate email) based on its content. The project explores multiple Naive Bayes variants and text vectorization techniques to achieve optimal classification performance.

Problem Statement
To build an effective spam filter using Naive Bayes Theorem that can accurately classify email messages as spam or ham based on their textual content, helping users automatically filter unwanted emails from their inbox.

Dataset Description
The dataset is stored in a TSV (Tab-Separated Values) file format with the following characteristics:

Dataset Structure
•	Format: TSV file (spam.tsv)
•	Total Records: 5,567 messages
•	Columns: 2 (class, message)
•	class: Target variable (spam/ham)
•	message: Email content/text

Class Distribution
•	Ham (Legitimate emails): Majority class
•	Spam (Unwanted emails): Minority class
•	Note: The dataset is imbalanced

Technologies Used
•	Python 3.x
•	pandas - Data manipulation
•	numpy - Numerical computing
•	scikit-learn - Machine learning
•	imbalanced-learn - Handling imbalanced datasets
•	string - Text preprocessing


Text Preprocessing Pipeline

Text preprocessing is crucial for NLP tasks. This project implements a comprehensive preprocessing pipeline:
1. Removing Punctuation
•	Uses Python's string.punctuation library
•	Custom function to remove all punctuation marks
•	Ensures consistent text comparison

2. Tokenization
•	Breaking text into individual words or tokens
•	Performed automatically by vectorizers
•	Based on whitespace and tokenization rules

3. Stop Words Removal
•	Removes common English words (and, is, the, are, etc.)
•	Reduces noise in the data
•	Implemented using CountVectorizer's built-in stop words

4. Text Vectorization
Two main approaches implemented:

Bag of Words (CountVectorizer)
•	Tokenization: Breaks text into individual words
•	Counting: Counts frequency of each token
•	Vocabulary: Creates vocabulary of unique tokens
•	Focus: Word frequency/count
TF-IDF Vectorizer
•	TF: Term Frequency - how often a word appears
•	IDF: Inverse Document Frequency - word importance
•	Advantage: Reduces weight of common words
•	Best for: Distinguishing important features


Model Development
Naive Bayes Variants Explored

1. Multinomial Naive Bayes
•	Use Case: Discrete counts/frequencies
•	Best For: Text classification with word counts
•	Focus: Frequency of word occurrences
•	Performance: Excellent for spam filtering

2. Bernoulli Naive Bayes
•	Use Case: Binary features (0 and 1)
•	Best For: Bag of words with presence/absence
•	Focus: Whether word occurs (not frequency)
•	Application: Binary text classification

3. Complement Naive Bayes
•	Use Case: Imbalanced datasets
•	Advantage: Better for skewed class distributions
•	Implementation: Tested with CountVectorizer and TF-IDF
•	Purpose: Address class imbalance

Training Strategy
1.	Data Split: 80-20 train-test split (random_state=42)
2.	Encoding: Ham → 1, Spam → 0
3.	Vectorization: fit_transform on training data
4.	Test Transform: transform using fitted vectorizer

Model Performance Comparison
Model	Vectorizer	Key Characteristics
Multinomial NB	CountVectorizer	Best for word frequency
Multinomial NB	TF-IDF	Weighted word importance
Bernoulli NB	CountVectorizer	Binary word presence
Complement NB	Both	For imbalanced data


Key Observations

Multinomial NB with TF-IDF
•	46 spam emails misclassified as ham
•	0 ham emails misclassified as spam ✓
•	Critical: Prevents legitimate emails from being blocked

Bernoulli NB with CountVectorizer
•	28 spam mails misclassified as ham
•	Only 1 ham mail misclassified as spam (good trade-off)

Pros of Naive Bayes
5.	Fast and scalable - handles large datasets efficiently
6.	Versatile - works for binary and multiclass classification
7.	Simple implementation - easy to understand
8.	Multiple variants for different use cases
9.	Particularly effective for text classification

Cons of Naive Bayes
10.	Independence assumption - features rarely truly independent
11.	Cannot learn relationships between features
12.	Focuses on individual feature importance only
13.	Zero frequency problem for unseen features


Real-World Applications

Primary Applications
14.	Spam Filtering: Email spam detection (this project)
15.	News Classification: Categorizing articles by topic
16.	Sentiment Analysis: Positive/negative opinion detection
17.	Document Categorization: Organizing documents by topic


Advanced Applications
18.	Recommendation systems with collaborative filtering
19.	Medical diagnosis from symptoms
20.	Credit risk assessment
21.	Social media brand sentiment monitoring


Key Takeaways
22.	Vectorization Matters: CountVectorizer vs TF-IDF significantly affects performance
23.	Model Selection: Different variants suit different scenarios
24.	False Positives: Minimizing ham→spam is critical for UX
25.	Preprocessing: Text cleaning significantly improves accuracy
26.	Class Imbalance: Complement NB offers SMOTE alternative


Future Improvements

Model Enhancements
•	Experiment with ensemble methods (Random Forest, XGBoost)
•	Deep learning approaches (LSTM, BERT)
•	Feature engineering with n-grams and word embeddings
•	Hyperparameter tuning with GridSearchCV


Feature Additions
•	Email metadata (sender domain, subject, attachments)
•	Time-based features (sending patterns)
•	Network features (sender reputation)


Deployment
•	REST API for real-time classification
•	Web interface for testing
•	Email client plugin integration
•	Automated retraining pipeline


Conclusion
This project demonstrates a complete text classification pipeline for spam filtering using Naive Bayes algorithms. By comparing multiple Naive Bayes variants (Multinomial, Bernoulli, and Complement) with different vectorization techniques (CountVectorizer and TF-IDF), the project provides comprehensive insights into effective spam detection. The emphasis on minimizing false positives ensures legitimate emails are not incorrectly filtered, maintaining a positive user experience while effectively blocking spam messages.

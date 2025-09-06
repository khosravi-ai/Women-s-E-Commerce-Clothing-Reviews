Women’s E-Commerce Clothing Reviews – Recommendation Prediction
📌 Project Overview

This project is based on the Women’s Clothing E-Commerce Reviews dataset from Kaggle.
The main objective is to predict whether a customer recommends a product (Recommended IND) based on their review and other available features.

📂 Dataset

Total records: 23,486

Features:

Clothing ID: Identifier of the clothing item

Age: Reviewer’s age

Title & Review Text: Customer’s written feedback

Rating: Product rating (1 = worst, 5 = best)

Recommended IND: Target variable (1 = recommended, 0 = not recommended)

Positive Feedback Count: Number of positive upvotes from other customers

Division Name, Department Name, Class Name: Product categories

🛠️ Data Preprocessing

Merged Title and Review Text into a single text column

Removed stopwords, punctuation, and irrelevant numbers

Applied lemmatization for text normalization

Transformed text into numerical features using TF-IDF Vectorizer

🎯 Models

Two models were trained on the processed dataset:

Logistic Regression

Accuracy: 0.88

Balanced performance across both classes (especially better recall for class 0).

XGBoost Classifier

Accuracy: 0.88

Stronger bias toward the majority class (1 = recommended).

Performed well on positive class but weaker on detecting negative class.

📊 Results

Both models achieved similar overall accuracy.

Logistic Regression outperformed XGBoost in handling the minority class (0).

Future improvements could include:

Class balancing techniques (SMOTE, reweighting)

More advanced NLP embeddings (Word2Vec, BERT)

Deep Learning models (RNNs, Transformers)

🚀 Conclusion

Customer review text plays a key role in recommendation prediction.

Even simple models like Logistic Regression can achieve competitive performance in NLP tasks.

This project highlights the importance of preprocessing and model selection in text classification problems.
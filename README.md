# SMS Spam Detection Using Naive Bayes and Zero-Shot LLM

## 1. Project Overview

This project develops an SMS Spam Detection system that classifies text messages into two categories:

- **Ham:** Normal and legitimate messages.
- **Spam:** Unwanted, fraudulent, promotional, or suspicious messages.

The project compares three classification approaches: a manually implemented Naive Bayes algorithm, Scikit-learn's Multinomial Naive Bayes, and zero-shot classification using ChatGPT.

## 2. Objectives

- Understand and explore an SMS spam dataset.
- Clean and preprocess text messages.
- Implement Naive Bayes from scratch.
- Compare the manual implementation with Scikit-learn.
- Evaluate a zero-shot LLM classifier.
- Compare model performance using accuracy and other evaluation metrics.
- Calculate 95% confidence intervals.

## 3. Dataset

**Dataset:** SMS Spam Collection

**Source:** UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/228/sms+spam+collection

The dataset loaded for this project contains 5,572 SMS messages with two labels: ham and spam.

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- ChatGPT

## 5. Project Workflow

1. Load the SMS dataset.
2. Explore the dataset and understand its distribution.
3. Clean and preprocess SMS messages.
4. Convert text into numerical features using Bag of Words.
5. Split the dataset into training and testing sets.
6. Implement Naive Bayes manually.
7. Train a Scikit-learn Multinomial Naive Bayes model.
8. Evaluate both models.
9. Classify 100 selected test messages using zero-shot ChatGPT.
10. Compare the classification results and calculate confidence intervals.

## 6. Model Results

### Accuracy on the original test set / LLM sample

| Model | Accuracy |
|---|---:|
| Manual Naive Bayes | 97.31% |
| Scikit-learn Naive Bayes | 97.31% |
| Zero-Shot LLM (ChatGPT) | 98.00% |

### Fair comparison on the same 100 messages

| Model | Accuracy |
|---|---:|
| Manual Naive Bayes | 94.00% |
| Scikit-learn Naive Bayes | 94.00% |
| Zero-Shot LLM (ChatGPT) | 98.00% |

The zero-shot LLM achieved the highest observed accuracy on the 100-message comparison sample.

**Note:** The original CountVectorizer was fitted before the train/test split. This may introduce vocabulary leakage, so the reported results should be interpreted with this limitation in mind.

## 7. Confidence Interval

The 95% Wilson confidence interval for the zero-shot LLM was:

- Accuracy: 98.00%
- Lower limit: 93.00%
- Upper limit: 99.45%
- Sample size: 100 messages

## 8. How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells in order.
5. Review the model evaluation and comparison results.

## 9. Conclusion

This project demonstrates how Naive Bayes can be implemented manually and compared with a machine learning library and a large language model.

Both Naive Bayes implementations achieved the same accuracy in the initial test evaluation. The zero-shot LLM achieved 98% accuracy on the selected 100-message sample.

The project provides practical experience in text preprocessing, machine learning, classification, model evaluation, and the use of large language models.

## 10. Dataset Reference

Almeida, T. A., & Hidalgo, J. M. (2011). SMS Spam Collection [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84
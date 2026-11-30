# Unit 6 – SMS Spam Classification

## Project Overview
This project implements and evaluates a machine learning model for SMS spam detection as part of Unit 6 – Launch into Computing.

The model uses Python, Scikit-learn, CountVectorizer and Multinomial Naive Bayes to classify messages as spam or legitimate.

## Dataset
Source: UCI Machine Learning Repository – SMS Spam Collection

- Total messages: 5,572
- Legitimate messages: 4,825
- Spam messages: 747
- Training messages: 4,457
- Testing messages: 1,115

Dataset: https://archive.ics.uci.edu/dataset/228/sms+spam+collection

## Model Evaluation

| Metric | Result |
|---|---|
| Accuracy | 98.74% |
| Precision | 98.56% |
| Recall | 91.95% |

The model performed well on the test dataset. However, some spam messages were incorrectly classified as legitimate, highlighting the importance of recall.

## Technologies Used
- Python
- Google Colab
- Scikit-learn
- Pandas
- Multinomial Naive Bayes

## Project Notebook
[View the Python Notebook](Unit6_Spam_Classification.ipynb)

The notebook contains the Python implementation, dataset loading, model training, evaluation results and approximately 300-word academic analysis.

## How to Run
1. Open the project notebook in Google Colab.
2. Run the code cells in order.
3. The dataset is downloaded from UCI.
4. Review the training and evaluation results.

## Limitations and Ethical Considerations
The model may perform differently on newer messages, unfamiliar languages or evolving spam techniques. Potential concerns include privacy, dataset bias, false classifications and responsible AI use.


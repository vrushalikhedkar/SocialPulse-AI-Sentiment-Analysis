# SocialPulse AI -- Social Media Sentiment Analysis

## Project Overview

SocialPulse AI is a sentiment analysis project that uses Machine
Learning, Deep Learning, and Natural Language Processing (NLP) to
understand opinions expressed in social media text.

The application classifies comments into three sentiment categories:
- Positive -- expresses satisfaction, appreciation, or a
  favourable opinion.
- Negative -- expresses dissatisfaction, criticism, or an
  unfavourable opinion.
- Neutral -- expresses information or an opinion without a clearly
  positive or negative tone.
The project includes data exploration, text preprocessing, model
experimentation, and an interactive Streamlit dashboard.
Project Objectives
- Understand sentiment patterns in social media posts.
- Prepare and clean text data for analysis.
- Explore and compare Machine Learning and Deep Learning approaches.
- Predict the sentiment of an individual comment.
- Analyze multiple comments from an uploaded CSV file.
- Present sentiment results through dashboard metrics and
  visualizations.
Dataset
The project uses the Twitter US Airline Sentiment dataset from
Kaggle.

## Dataset source: Twitter US Airline Sentiment -- Kaggle

The dataset contains tweets about US airlines and sentiment labels. The
project uses tweet text and sentiment information for analysis and model
development.
Data Preparation and NLP
The project workflow includes:
- Exploratory Data Analysis (EDA)
- Sentiment distribution analysis
- Text cleaning and normalization
- Tokenization
- Stopword removal
- Stemming and lemmatization
- TF-IDF feature extraction for applicable Machine Learning
  experiments
Models Evaluated
The project experiments with the following models:

## Machine Learning - Logistic Regression - Multinomial Naive Bayes - Linear Support Vector Classifier (Linear SVC) - Random Forest

Deep Learning - Artificial Neural Network (ANN) - Convolutional
Neural Network (CNN) - Long Short-Term Memory (LSTM) - Bidirectional
LSTM (BiLSTM)


### Recorded Model Results
  Model                       Recorded Accuracy
- CNN                                    75.27%
- Logistic Regression                    75.20%
- Linear SVC                             74.92%
- BiLSTM                                 74.65%
- ANN                                    73.75%
- Random Forest                          73.33%
- LSTM                                   72.16%
- Multinomial Naive Bayes                71.57%

These are the recorded results from the project experiments. The Machine
Learning and Deep Learning experiments may use different feature
representations or training runs, so the figures should not be treated
as a strict like-for-like benchmark.


## Dashboard Features
The Streamlit application provides:
- Overview: sentiment totals, sentiment percentages, charts,
  frequent keywords, dataset insights, and recent analyzed posts.
- Individual Sentiment Analysis: enter a comment and view its
  predicted sentiment.
- Bulk Sentiment Analysis: upload a CSV containing a text column
  and analyze multiple comments.
- Filtering: view results by Positive, Negative, or Neutral
  sentiment.
- Downloadable Results: export analyzed comments and their
  predicted sentiment as a CSV report.
The dashboard currently uses the Logistic Regression model for
predictions.
Technology Stack
- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- TensorFlow / Keras
- Streamlit
- Plotly
- Joblib
Project Structure
- datasets/ -- original, cleaned, and processed datasets, along
  with model result files.
- models/ -- saved Logistic Regression and CNN models.
- notebooks/ -- notebooks for data collection, preprocessing,
  Machine Learning, and Deep Learning experiments.
- main.py -- Streamlit dashboard application.
Running the Project
Install the project dependencies listed in the requirements file, then
launch the Streamlit application from the project environment.

The saved Logistic Regression model must be available in the models
folder. For bulk analysis, upload a CSV file that contains a column
named text.
Current Scope and Limitations
- Predictions are based on the trained Logistic Regression model.
- The dashboard supports individual text input and CSV-based bulk
  analysis.
- Live social media API monitoring is not currently connected.
- Prediction quality depends on the training data and on using
  preprocessing consistent with model training.
- The recorded model results are experimental results and may vary
  with data splits and training settings.
Future Enhancements
- Connect authorized social media APIs for live data collection.
- Add date-based sentiment trend analysis when timestamp data is
  available.
- Provide model selection within the dashboard.
- Evaluate all models using the same data split and evaluation
  procedure.
- Expand testing on social media text from additional domains.
Author
Vrushali Vijay Khedkar

A Machine Learning, Deep Learning, and NLP project focused on social
media sentiment analysis.

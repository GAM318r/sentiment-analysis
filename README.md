# NLP Sentiment Analysis

**Student:** Gregory Meeks  
**Course:** COP4023 – Programming Languages
Google Colab Link: https://colab.research.google.com/drive/1aV271rJX5t8xVMc9p7UPMLQNWHQVA_Bv?usp=sharing

GitHub Repository: https://github.com/GAM318r/sentiment-analysis
## Project Description

This project uses Natural Language Processing (NLP) and a Long Short-Term Memory (LSTM) neural network to classify customer reviews as positive or negative.

## Features

- Customer review data cleaning
- Stop word removal
- WordCloud visualization
- Label encoding
- Tokenization and vectorization
- LSTM neural network
- Model training and testing
- Classification report
- Interactive sentiment prediction

## Model Configuration

- Embedding: 500 vocabulary size, 120 dimensions
- SpatialDropout1D: 0.4
- LSTM: 176 units
- Dropout: 0.2
- Recurrent dropout: 0.2
- Dense: 2 units with softmax activation
- Total parameters: 269,442
- Optimizer: Adam
- Epochs: 5
- Batch size: 32
- Training data: 80%
- Testing data: 20%

## Technologies Used

Python, Google Colab, Pandas, NumPy, NLTK, TensorFlow, Keras, Scikit-learn, Matplotlib, and WordCloud.

## How to Run

1. Open the notebook in Google Colab.
2. Upload the customer_reviewers.tsv dataset.
3. Run the code cells in order.
4. Allow the model to complete training.
5. Enter a customer review into the client program.
6. View the predicted sentiment.

## Conclusion

This project demonstrates the application of natural language processing and machine learning to customer review sentiment classification.

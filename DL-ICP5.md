# Python

## DL-ICP5

## DEEP LEARNING

### ANN and Recurrent Neural Network.

### Objective

Sentiment Analysis on the Twitter data


## Softwares Used

•	Python 3 

•	Pandas

•	Keras

•	TensorFlow

## Tasks:

### 1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

Reading the data Set Sentiment.CSV and later cleaning the data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/1.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/2.PNG)

Tokenizing the data and building the model LSTM

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/3.PNG)

The Sentiment column is converted to numeric data and the model is trained.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/4.PNG)

In this we are storing the model in JSON file and weights in HDF5 and later reading those files to predict the given text

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/5.PNG)

In this we are predicting the given text and implementing the sentiment analysis

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/6.PNG)

Note: The conclusion of the sentiment analysis is the tweet is positive with 0.85 and negative with 0.09 and neutral with 0.05.Which indicates that the analysis of the text is positive

### 2.Apply GridSearchCV on the Sentiment dataset

Reading the data Set Sentiment.CSV and later cleaning the data.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/7.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/8.PNG)

We converting the Sentiment column to numeric data and training the model

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/9.PNG)

Here we are doing hyper parameter optimization using a grid search and displaying the results

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/14.PNG)

### 3. Apply the code on spam data set

Reading the data Set spam.CSV and later cleaning and tokenizing the data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/10.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/11.PNG)

Building the LSTM model and printing the summary

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/12.PNG)

Printing the results

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/13.PNG)

**Note**:

Here the accuracy of the model is about 98 percent and loss is about 1 percent

### Bonus Question

### Plotting loss and accuracy

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/15.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP5/outputs/16.PNG)


**YouTube Link:**

https://youtu.be/r2l31r0V9oM

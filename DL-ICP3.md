# Python

## DL-ICP3

## DEEP LEARNING

### Word Embedding

### Objective

The objective of this ICP is to learn about embedding layer in keras.Performing sentimental analysis on IMDB and fetch_20newsgroups datasets.

## Softwares Used

•	Python 3 

•	Pandas

•	Keras

•	TensorFlow

## Tasks:

### 1.	In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

The three mistakes that are given in the code are:

1.Input dimensions or input_dim is not given the input dimension should be equal to the number of columns of the train dataset after performing train test split, which is 2000.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/1.PNG)

2.The neurons in the output layer should be 3 as there are three classes [pos, neg, unsup] in the column(label) of dataset which is the target.

3.The activation function in the output layer should be softmax as it works best for the multi class classification since there are different classifications in the target column.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/2.PNG)

4.Calculated the data loss and accuracy 

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/3.PNG)

5.Plotted the loss and accuracy

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/4.PNG)


### 2.	Add embedding layer to the model, did you experience any improvement?

1.Preparing the data for embedding layer by tokenizing it and performing the padding after the tokenization.Encode the data in the target column using label encoder and then split the data using train test split.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/5.PNG)

2.Next step is adding the embedding layer. After embedding layer flatten is used to get a compatible dense layer as the output of an embedding layer is a two dimensional output

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/6.PNG)

3.Plotted the loss and accuracy

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/7.PNG)

**Inference:**

From the above two graphs it can be inferred that the accuracy decreased comparitively.

### 3.	Apply the code on 20_newsgroup data set we worked in the previous classes

1.We follow the same procedure as we did for the previous program, except that here we are using 20newsgroup data and the change the output neurons to 20.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/8.PNG)

### Bonus Question1 : Plotting loss and accuracy

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/9.PNG)

### Bonus Question2 : Predicting the fourth sample

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP3/Outputs/10.PNG)

### Video Link

https://youtu.be/BdlvwsUK2kU






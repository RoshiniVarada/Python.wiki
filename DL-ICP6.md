# Python

## DL-ICP6

## DEEP LEARNING

### Autoencoders

### Objective

The goal of this ICP is to analyze simple and stacked autoencoders.


## Softwares Used

•	Python 3 

•	Pandas

•	Keras

•	TensorFlow

## Tasks:

### 1. Add one more hidden layer to autoencoder

1. Create the autoencoder model.

2. Add a hidden layer with "relu" activation and 512 neurons on the encoding side.

3. Add this layer to the decoding side also.

4. Then compile the model with x_test with the number of epochs set to 5 and batch size 256

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/1.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/2.PNG)

### 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

1. The autoencoder model that is created after adding the hidden layer is used for prediction on the test data.

2. Then plotted the reconstructed data as well as the original data.

### Original Image

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/3.PNG)

### Reconstructed Image

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/4.PNG)

### 3.Repeat the question 2 on the denoisening autoencoder

1.Here we are introducing noise in the x_test data and fitting it to the autoencoder and creating a history object with 10 epochs and batch size 256.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/5.PNG)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/6.PNG)

2. Original Image in the x_test data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/7.PNG)

3. Original Image with noise in the x_test data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/8.PNG)

4. Reconstructed Image  with noise in the x_test data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/9.PNG)


### 4.Plot the loss and accuracy using history object.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/10.PNG)

## BONUS QUESTION

### Visualize the compressed version of the input data in the middle layer

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP6/outputs/11.PNG)


**Youtube Link**

https://youtu.be/XCfBPPBW7NY

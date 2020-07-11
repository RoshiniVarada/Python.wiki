# Python

## DL-ICP2

## DEEP LEARNING

### Basics of Keras

### Objective
The objective of this ICP is to learn about neural Network, Backpropagation, Activation Function,  Activation Functions, Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate and to work on the given Mnist dataset imported from Keras.

## Softwares Used
•	Python 3 
•	Pandas
•	Keras
•	TensorFlow
## Tasks:
1.	Using the history object in the source code, plot the loss and accuracy for both training data and validation data.

1.Train the data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/1.PNG)
 
2.Process the data
 
![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/2.PNG)


3.Convert the data to zero and one

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/3.PNG)
 
4.scale the data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/4.PNG)
 
5.encoding data

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/5.PNG)
 
6.Creating the network

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/6.PNG)
 
7.Calculation of metrics (accuracy and loss)

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/7.PNG)
 
8.Training the model

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/8.PNG)
 
Output:
 
![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/9.PNG)

9.Accuracy

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/10.PNG)
 
10.Loss
 
![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/11.PNG)

2.plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/12.PNG)

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/13.PNG)

 
The loss is calculated as 0.14412 and accuracy is 0.955599


3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens




Creating the network by adding the layers

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/14.PNG)
 

Training the model
 
 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/15.PNG)

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/16.PNG)
 

Accuracy:

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/17.PNG)
 
Loss
 
 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/18.PNG)

Loss and accuracy are calculated as
 
 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/19.PNG)


Predicted digit is

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/20.PNG)
 
4. Run the same code without scaling the images, how the accuracy changes?
Removing scaling:


 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/21.PNG)
 

Training model:

 ![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/22.PNG)
 
Accuracy:

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/23.PNG)
 
Loss:


![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/24.PNG)
 
Loss and accuracy calculation:

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/25.PNG)
 
Digit prediction:
 
![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP2/outputs/26.PNG)

Inference:
After removal of scaling the accuracy decreases and the loss increases and after increasing the hidden layers the accuracy increases







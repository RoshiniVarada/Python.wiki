# Python

## DL-ICP1

## DEEP LEARNING

### Basics of Keras

### Objective

To learn the basics of keras.

## Tasks



1.a.Add more Dense layers to the existing code and check how the accuracy changes.

2.Change the data source to Breast Cancerdataset * available in the source folder and make required changes

3.TNormalize the data before feeding the data to the model and check how the normalization change your accuracy.



### Softwares Required:

1.Python 3 or Python 2

2.Pandas

3.scikit-learn libraries.

4.matplotlib

5.keras

6.Tensor flow



### Tasks performed:

### QUESTION -1

**1.a.Add more Dense layers to the existing code and check how the accuracy changes.**

1.Load the diabetes dataset add an input layer and output layer.

2.Addition of more dense layers to the already existing layers and observing the change in accuracy and loss.

a.Addition of two dense layers

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/1.PNG)

After adding the two dense layers the loss and accuracy are as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/2.PNG)


a.Addition of three dense layers

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/3.PNG)

After adding the two dense layers the loss and accuracy are as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/4.PNG)


**Inference:**

As the number of dense layers increases the accuracy increases and the loss decreases.


### QUESTION -2

**2.Change the data source to Breast Cancerdataset and calculate the accuracy and loss.**


1.Here the diagnosis is the target and it is taken on y and all the features will be taken on x axis.

2.Here the labelencoder is used in order to convert the diagnosis values to integer.


![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/5.PNG)

And the accuracy and loss can be calculated as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/6.PNG)


### QUESTION -3

**3.TNormalize the data before feeding the data to the model and check how the normalization change your accuracy.**

1.To the same dataset after encoding the data is scaled using StandardScaler.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/7.PNG)

And the accuracy and loss can be calculated as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/DL-ICP1/outputs/8.PNG)


**Inference:**

As the scaling is performed the accuracy increases and the loss decreases.

It is because if any of the features have larger values than the other features then it would dominate the results as the others will have lesser preference.

By scaling the features to the same range, all the features would be equally sensitive without any bias for the features with large magnitude.



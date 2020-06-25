# Python

## ICP-4

## Machine Learning

### Correlation and classification algorithms.

### Objective

Correlation and classification algorithms.

## Tasks

1.Loading csv data and finding correlation between the datasets.

2.To find the accuracy score and classification report of guassian algorithm.

3.To find the accuracy score and classification report of linear SVM algorithm.

### Softwares Required:

1.Python 3 or Python 2

2.Pandas

3.scikit-learn libraries.


### Tasks performed:

**1.Loading csv data and finding correlation between the datasets.**

1.Read the given csv data.

2.Map the values of gender to 0 and 1 in order to make comparison between the survived data and gender data.

3.Use the "corr" function to map the correlation between the two data sets.

Analysis of Results:

1.If the correlation is positive it indicates that data set 1 is correlated to data 2 and the correlation is necessary.

2.If it is neutral then there is no correlation otherwise it is negative then it is not related.

The output is visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP4/Outputs/1-correlation.PNG).


**2.To find the accuracy score and classification report of guassian algorithm.**

1.import pandas and all the libraries.

2.load the predictors in to the x train and the target into the y train.

3.Now use the train_test_split two split the data randomly with a test size varies between 0 and 1 and with a random state of 0.(Default random state).

4.Now create an instance of the Gaussian distribution and calculate the accuracy score using the test data.

5.Now the predicted y data set can be calculated using the guassian.predict function.

6.Now plot the classification report with the target test data and target predicted data.

7.The output represents the targets and the attributes(precision,recall,f1_score and support) that determines the efficiency of the model.

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP4/Outputs/output-2-guassian.PNG).


**3.To find the accuracy score and classification report of linear SVM algorithm.**


The same method done in the question 2 can be followed but instead of creating guassian instance create SVC instance.

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP4/Outputs/3-svc-score.PNG).


![](https://github.com/RoshiniVarada/Python/blob/master/ICP4/Outputs/3-svc.PNG).


**Inference**


Comparing the accuracy score, the naïve bayes classifier has a much higher score as compared to SVM hence in this scenario naïve bayes classifier is a better algorithm for this data set.








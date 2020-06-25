# Python

## ICP-5

## Machine Learning

### Linear and Multiple Regression

### Objective

To perform an analysis on Linear and Multiple Regression

## Tasks

1.Delete all the outlier data for the GarageArea field. 

2.Create Multiple Regression for the “wine quality” dataset.


### Softwares Required:

1.Python 3 or Python 2

2.Pandas

3.scikit-learn libraries.


### Tasks performed:

**1.To plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.**


1.Use the ggplot and read the given csv data.

2.Identify the mean and average values using describe function.(This is used to identify the outliers ,the outliers are identified as the 25 percent and 75 percent values).

![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/analysis.PNG).

3.The graph with outliers is as given below.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/plot-with-outliers.PNG).

4.The graph without outliers is as given below.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/plot%20without%20outliers.PNG).


* Here the outliers are removed by filtering the unncessary outliers.


filter_data = train[(train.GarageArea > 365) & (train.GarageArea < 1095) & (train.SalePrice < 214000)]


**2.To create multiple regression with the wine quality dataset.**


1.Initially read the given data set.

2.Here the target is the quality.

3.The top 3 features that are postively co-related to the target can be identified using

print(corr['quality'].sort_values(ascending=False)[:3], '\n')

![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/correlated-3.PNG).


**Note:**

Here the top negative co-related features to the target can be identified using

print(corr['quality'].sort_values(ascending=False)[-3:], '\n')

![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/neg-correlated.PNG).


4.Printing null values.

nulls = pd.DataFrame(train.isnull().sum().sort_values(ascending=False))

nulls.columns = ['Null Count']

nulls.index.name = 'Feature'

print(nulls)


![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/null-count.PNG)



**Inference:**

There are no null values observed in this case.



5.The missing values can be handled using

data = train.select_dtypes(include=[np.number]).interpolate().dropna()



6.Building the multiple regression model.

Here the multiple regression model is created by taking target on y axis and all the other features on x axis.

y = np.log(train.quality)

X = data.drop(['quality'], axis=1)



7.using train_test_split the data sets can be seperated as train and test data sets.

Now the r^2 score can be calculated on the test data using model.score

print("R^2 is: ", model.score(X_test, y_test))



**Inference:**

The r^2 score is an indication to identify how the dataset fits the model.

The more the r^2 value the more it fits the model.




8.The RMSE value is calculated by using

print('RMSE is: ', mean_squared_error(y_test, predictions))

RMSE value is the determination of the difference between the actual and the predicted values.



The output of the multiple regression is as follows.


![](https://github.com/RoshiniVarada/Python/blob/master/ICP5/Outputs/multiple-regression.PNG)



















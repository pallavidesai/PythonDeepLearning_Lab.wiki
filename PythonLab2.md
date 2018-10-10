# PYTHON LAB ASSIGNMENT -1 

**Submitted On 09/19/2018**

**Submitted by:**

**Pallavi Desai	        6**

**Harshini Medikonda    18**

**Mihir Manoj Pitale	25**

## Contents Of this wiki

1.	Introduction
2.	Objective
3.	Approaches
5.	Input/Output Screenshot
6.	Conclusion
7.	References

## Introduction

This document is a part of Lab Assignment #2 submitted by Pallavi Desai (Class Id 6) ,Harshini Medikonda (Class ID 18) and Mihir Manoj Pitale(Class Id 25) graduate students at University of Missouri Kansas City. The lab assignment carried out under Python and Deep Learning course(CS5590) taught by Dr. Yungyug Lee along with Bharghavi, Saira and Shravanthi.

## Objective

The main aim of the lab work is to create an exposure to some basic concepts of machine learning.
The assignment is divided into four tasks which focuses to make one familiar with basic machine learning concepts.

# Problem 1:

## To Plot how many of each category is available in loaddigits dataset

Step1: We will import libraries necessary like load_digits for dataset and matplotlib.pyplot for plotting

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1lib.PNG)

Step2: Target data which we got from load_digits dataset will be plotted as show below.After that plt.show() function will be called which will display chart.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1Plot.PNG)

### Output

This chart will show category is available in loaddigits dataset

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1output.PNG)

## And then to create one prediction model based on Naïve Bayes Classification and evaluate the model

We will have to divide given data set into test data and train data. Train data will be used to train our model and test data will be used for testing purpose.We will divide it using using train_test_split() function.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1init.PNG)

We will then use Naive Bayes to create a model and the will will fit the model using train data. The we compare using test data and will provide accuracy of ye model.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1acc.PNG)

### Output

This is output of accuracy of model.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/1Out2.PNG)

# Problem Number 2:

## Apply SVC with kernel “poly” degree =4

Step1: We will import libraries and we will divide data into test data and train data which we got from irish dataset.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbcinital.PNG)

Step2: Initialize the model degree 4 as show below.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbcdegree.PNG)

Step3:  Fit te model and calculate accuracy.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/accuracyRbf.PNG)

### OutPut

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/rbfOutput.PNG)

## Apply SVC with “rbf” kernel

Step1: We will import libraries and we will divide data into test data and train data which we got from irish dataset.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2inital.PNG)

Step2: Initialize the model degree 4 as show below.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2model.PNG)

Step3:  Fit te model and calculate accuracy.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2accu.PNG)

### OutPut

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/2output.PNG)


## What is C parameter:

C Parameter will give suggestion on how to make selection of data points it means will control the tradeoff of data given to us for training.

Larger value of C will have overfitting. Larger the C more values of data will be choosen and hence we will have overfitting.As shown in below picture.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/CValue1.PNG)

If we keep small then we will have under fitting as we will be choosing small set of data points.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Cvalue2.PNG)

## What is gamma Parameter.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Formula.PNG)

The gamma constant here tell us how much will be the influence of data point.

If its low points which are far away carry more weight and hence our analysis will be more like a straight line.

If its high then we will be concentrating only on central points and hence our algorithm become move vague.

## Accuracy of the model on both models separately.

Scenario 1:

When Gamma and C factors are high.

Gamma:2

C:3

Accuracy score came out to be around 0.933333

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooHigh.PNG)

Scenario 2:

When Gamma and C factors were low.

Gamma:0.1

C:0.02

Accuracy score came out to be around 0.8666

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooLow.PNG)

Scenario 3:

When appropriate value is given:

Gamma:0.1

C:1

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)

Final Conclusion :

We can conclude that 0.1 for gamma and 1 for C is best values.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)

# Problem 4:

## k nearest neighbor algorithm Implementation 

Step 1:
Firstly, we import neighbours, datasets and metrics required and finally we import train_test_split to train and split our data

Step 2:
Secondly, we load the dataset and select the test size to 20%

Step3:
Thirdly, we use KNeighborsClassifier where we input value of neighbours = 1 and then 50

Step4
Then we fit the data to train via x and y
Finally, we predict the accuracy based on the metrics of the data.

### Output:

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

## k nearest neighbor algorithm accuracy when we change the amount of K.

### Situation 1: When K=1

•First situation when is low as k=1, then the model will be overfit which gives us High Variance.

•K-Value will affect test data, variations in the accuracy accurs.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

### Situation 2: When K=50

•Now, we see that 'K' which are the (nearest_neighbours) starts to increase, the model will fit better which  will give Low Variance.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/4Out.PNG)

# References:

https://www.quora.com/What-is-the-intuition-behind-the-Cost-and-Gamma-parameters-in-SVM/answer/Vibhu-Singh-20

 


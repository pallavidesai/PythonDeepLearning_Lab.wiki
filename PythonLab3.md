# PYTHON LAB ASSIGNMENT -3

**Submitted On 11/07/2018**

**Submitted by:**

**Pallavi Desai	      -  6**

**Harshini Medikonda   - 18**

**Mihir Manoj Pitale	- 25**

## Contents Of this wiki

1.	Introduction
2.	Objective
3.	Approaches
5.	Input/Output Screenshot
6.	Conclusion
7.	References

## Introduction

* This document here is done as part of LAB 3 Assignment.
* This document contains implementation of Linear and Logistic Regression
* It clearly explains difference between  Linear and Logistic Regression
* It explains about tuning of hyperparameter to improve efficiency of model
* Explains how to plot graph of tensor flow and also plot the loss

## Objective

* To Implement the Linear Regression
* To Show the graph in TensorBoard
* To learn how learning rate effects the result
* To learn how batch size effects the result
* To learn how optimizer  effects the result
* To learn how activation function effects the result
* To Implement Logistic Regression
* To Show the graph in TensorBoard
* To Show the Loss in TensorBoard
* To learn how hyperparameter effects the result

# Approaches

# Problem 1:

## What is Linear Regression 

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/linear.PNG)

* There is a linear relationship between X and Y here.
* Here X is the input variable and Y is output variable.
* Dependent variable (Y) here in linear regression is continuous 
* As shown in below picture , we can have outcome as any infinite number.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/linear1.PNG)

* As show in below picture linear regression's equation is in degree one.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/linear.PNG)

## Implementing Linear Regression

* We import all libraries we that are necessary

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/import.PNG)

* We import data from CSV file and then split it into train data and test data accordingly.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/splitData.PNG)

* We the do model.fit function. Before that we create neural network with specified number of dense layers as shown in below code snippet.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/fit.PNG)

We then plot graph using history object as shown below in the code snippet 

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/last.PNG)

## Tensor Flow Graph 

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/tensorFlowGraph.PNG)

## What is learning rate

* Learning rate is parameter which decides how much should be weight of our network  
* This parameter adjusts how much should be weight be adjusted according to loss

* If we pick learning rate too low then the model takes too long time to adjust

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning1.PNG) 

* If we choose learning rate too high we will have model that will have large step size

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning2.PNG)

## Output

* Learning rate is low 
* Learning rate is 0.1

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning%20low.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning%20low%20graph.PNG)

* Learning rate is high
* Learning rate is 10

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning%20high.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/learning%20high%20graph.PNG)


## What batch size

* Batch size defines how much of training data to be used in one iteration
* Larger Batch size does higher CPU utilization
* Smaller the batch size less efficient the estimate of gradient will come
* We can clearly see that in below picture

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchsize.PNG)

## Output 

### When Batch size is high 

* Batch Size = 1024
* Loss is less compared to previous value 
* Val MAE:  557.056 , Val Loss:  405941.0625

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Batch_Sizehigh.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

### When batch size is low 

* Batch Size = 256
* Loss is more compared to previous value 
* Val MAE:  557.1213 , Val Loss:  406028.0625

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Batch_Sizelow.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

## What is optimizer

## Output

For Adam Optimizer 

Val Loss:  406028.0625

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Batch_Sizelow.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

For RMSprop() Optimizer

Val Loss:  720139.375

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/sgd.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

## What is activation function

* Activation function defines whether the neuron must be active or not
* There are 2 types of activation function
– Linear activation function : Exists between -1 to 1
– Non-Linear Activation Function: Exists between 0 to 1

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/acti.PNG)



## Output

* Activation Function = Sigmoid 
* Val Loss:  406028.0625

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Batch_Sizelow.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

* Activation Function = Tanh
* Val Loss:  686793.625

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/tanh.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/batchgraph.PNG)

## Problem 2:

## Logistic Regression:

### What is Logistic Regression:

* As in linear regression,there is a linear relationship between X and Y here.
* Here X is the input variable and Y is output variable as in the linear regression.
* Dependent variable (Y) here in logistic regression is not continuous value.
* As shown in below picture , we can have outcome will have definite set as outcome.

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/logistic.PNG)

## Implementing Logistic Regression:

## Tensor Flow Loss Graph for Logistic Regression

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/tensor2.PNG)

## The below are the loss graphs and loss values

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Logistic_loss_graph.PNG)

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab3/docs/Logistic_loss_values.PNG)














 
















 







# Conclusion

We got to know the difference between between linear and logistic regression.
and how the hyper parameters affect the model .

# References:

https://towardsdatascience.com/understanding-learning-rates-and-how-it-improves-performance-in-deep-learning-d0d4059c1c10

https://developers.google.com/machine-learning/crash-course/reducing-loss/learning-rate

https://stats.stackexchange.com/questions/153531/what-is-batch-size-in-neural-network


 


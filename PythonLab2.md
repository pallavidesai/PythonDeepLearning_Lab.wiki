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

Accuracy score came out to be around 0.933333
Gamma:2
C:3

https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooHigh.PNG

Scenario 2:

When Gamma and C factors were low.
Gamma:0.1
C:0.02

Accuracy score came out to be around 0.933333

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/TooLow.PNG)

Scenario 3:

When appropriate value is given:
Gamma:0.1
C:1

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)

Final Conclusion :+1: 

The best parameters are {'C': 1.0, 'gamma': 0.1} with a score of 0.97

![](https://github.com/pallavidesai/PythonDeepLearning_Lab/blob/master/Lab2/documnets/Best.PNG)


# References:

https://www.quora.com/What-is-the-intuition-behind-the-Cost-and-Gamma-parameters-in-SVM/answer/Vibhu-Singh-20

 

